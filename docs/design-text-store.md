# Text-Based Link Store

Status: **proposal** (design only — no implementation yet). Target: v0.4.

This document designs the replacement for `.drift/drift.db`, the SQLite
file Drift currently commits as its source of truth. It follows the
conventions of `docs/design.md`: each section states a decision and the
reasoning behind it. Sections that survive into the implementation will be
folded into `docs/design.md` and linked to code with `@spec:` annotations.

## Problem

Drift commits `.drift/drift.db` because the links and their approval pins
*are* the state CI checks. A binary SQLite file is the wrong container for
that state:

- **Running `drift check` dirties the tree.** `check` runs index → sync →
  status (`packages/cli/src/main.ts`, `case "check"`), and indexing calls
  `DriftStore.replaceAnchorsForFile`, which deletes and re-inserts every
  anchor row with a fresh `updated_at`. The database bytes change even when
  no link or spec changed.
- **Approvals on two branches cannot merge.** Any two branches that touch
  the store — even different links — produce a binary conflict that git can
  only resolve by picking one whole file, silently discarding the other
  branch's approvals.
- **Approval history is unreadable in review.** A PR that approves three
  links shows `Binary files differ`. Reviewers cannot see what was
  re-pinned, by whom, or against which hash.
- **Approvers are not recorded.** `approved_by` comes from
  `process.env.USER` on the CLI, is omitted entirely on the sync path
  (`syncDeclarations` calls `engine.link` without an actor), and is the
  literal `"mcp"` or `"verify"` elsewhere. In this repository all 11 links
  have `approved_by = NULL`.

## What the Database Holds Today

The store mixes committed truth with data that can be rebuilt from the
working tree at any time. The redesign starts by separating the two.

| Table / column | Content | Classification |
| --- | --- | --- |
| `links` (symbol, anchor, origin) | the correspondence edge | **truth** — a human or annotation declared it |
| `links.approved_*_hash` | hash pins at last approval | **truth** — cannot be recomputed; it records a past judgment |
| `links.approved_at / approved_by / created_at` | attribution | **truth** |
| `links.id` (AUTOINCREMENT) | handle used by CLI, MCP, editors | identity — must be redesigned (see Link Identity) |
| `links.symbol_id` | backend-specific symbol id | **cache** — CodeGraph ids and builtin ids (`sym:<file>#<name>`) differ; only file + qualified name is portable |
| `approvals` | append-only audit log | **truth**, but git history can carry it |
| `spec_anchors` (incl. `body`, `body_hash`) | parsed heading sections | **cache** — derived from `docs/` markdown |
| symbol index | — | not in drift.db: CodeGraph's db or built in memory by tree-sitter per process |

Only the `links` rows and their attribution need to be committed. The
anchor table is pure cache, and it is also what makes `check` dirty the
tree.

## Alternatives Considered

Four containers for the committed truth were evaluated. The cache side is
the same in all of them: a gitignored, rebuildable store.

**(a) JSONL event log** (`.drift/links.jsonl`, one approve/relink/unlink
event per line; current state = fold over the log). Readable, and history
is in the file itself. But two branches that each append an event both
insert lines at the end of the same file. Git's default three-way merge
treats that as a conflict *every time*, so the most common case — two
unrelated approvals — conflicts. The built-in `merge=union` attribute
fixes this locally, but it concatenates blindly (it can also duplicate or
interleave lines incorrectly after any non-append edit), and we cannot
assume every merge path (GitHub's merge button, other hosting) honors it.
Folding concurrent events also needs an ordering rule (timestamps with tie
breaks) and compaction rewrites the whole file, which conflicts with every
open branch.

**(b) Single JSON state file, deterministically sorted.** Diffs are
readable and there is no fold. But git merges by line proximity: edits to
two *different* links conflict whenever their lines are adjacent, and an
insertion next to a modified entry conflicts too (in a JSON array, adding
an element also edits the previous line's trailing comma). Merge safety
depends on how far apart two links happen to sort.

**(c) One file per link** (`.drift/links/<id>.json`). Changes to
different links touch different files and never conflict. Creating
different links never conflicts. Two branches changing the *same* link
conflict — which is exactly the case where a human or `drift resolve`
should decide. Diffs are per-link and readable. History is `git log` on
the file. Nothing grows without bound, so no compaction.

**(d) Keep SQLite plus a custom merge driver.** A merge driver must be
registered in every clone's local git config (it cannot be committed), and
hosted merges such as GitHub's merge button never run custom drivers. The
diff would still be binary unless a `textconv` driver is also configured
in every clone. It treats the symptom and keeps all four problems for
anyone without the local setup.

| | (a) JSONL log | (b) single JSON | (c) file per link | (d) SQLite + driver |
| --- | --- | --- | --- | --- |
| Different links on two branches | conflict (append at EOF) unless `merge=union` | conflict when adjacent | **clean** | clean only with local driver |
| Same link on two branches | silent fold (order rule decides) | conflict | conflict (correct) | driver decides |
| PR diff readability | good (events) | good | **good (one file per change)** | binary |
| History | in file | git log | git log per file | `approvals` table |
| Growth / compaction | unbounded; compaction conflicts with open branches | bounded | **bounded** | bounded |
| Load cost at 1,000 links | 1 read + fold | 1 read | ~1,000 small reads (tens of ms) | 1 open |
| Implementation size | medium-large (fold, ordering, compaction) | small | **medium** | medium, plus per-clone setup |

## Decision: One File per Link

The committed truth is a directory of small JSON files, one per link:
`.drift/links/<id>.json`. All derived data lives in `.drift/cache/`,
which is gitignored and rebuilt on demand. The deciding property is
structural: two changes conflict only when they touch the same link, and
that is the only case where a conflict carries meaning.

The name is close to the existing `.drift/links.json`, which is the
*input* file for the `mapping` strategy. Both keep their names: one is a
file of declarations, the other a directory of approved state. The README
and `drift init` output will spell out the difference.

## Link Identity

Integer AUTOINCREMENT ids cannot survive a text store: two branches would
both allocate `12` for different links. Random ids fix that but introduce
a worse problem — two branches that create the *same* pair (both apply the
same `drift suggest` candidate, or both sync an annotation present on
their common base) would produce two files and a duplicate link after the
merge.

Ids are therefore derived from content at creation time:

```
id = hex(sha256(anchorId + "\0" + symbolFilePath + "\0" + symbolQualifiedName))[0:12]
```

- The same pair created on two branches gets the same filename, so git
  sees an add/add of one file. It merges cleanly if the content is
  identical, or conflicts on that one file if it isn't — never a silent
  duplicate.
- The id is assigned once and **does not change on relink**. After a
  relink the id no longer matches a hash of the current pair; that is
  intended, because the id names the link, not the pair.
- If a new id collides with an existing file that holds a different pair
  (48 bits make this negligible, but it must be handled), the id is
  recomputed with a `"\0" + n` suffix until it is free.
- CLI, MCP, and the editors accept any unique prefix of at least 4
  characters, the way git accepts short commit hashes. Output shows the
  shortest unique prefix, minimum 6.

This is a breaking change for anything that treats `linkId` as a number:
the MCP schemas (`z.number()`), the Obsidian and VS Code `linkId: number`
fields, and `drift approve 3` habits. Number-shaped arguments get a clear
error that names the new id format.

## File Format

```json
{
  "id": "3f9a2c1e7b04",
  "symbol": {
    "file": "packages/core/src/engine.ts",
    "name": "DriftEngine::evaluateLink"
  },
  "anchor": "docs/design.md#hash-based-staleness-detection",
  "origin": "annotation",
  "pins": {
    "symbol": "9c1d…e2",
    "anchor": "47ab…0f",
    "norm": "ast"
  },
  "approved": { "by": "sho <sho@example.com>", "via": "cli", "at": "2026-07-05T13:13:39.828Z" },
  "created": { "by": "sho <sho@example.com>", "via": "sync", "at": "2026-07-05T13:13:39.828Z" },
  "v": 1
}
```

- **Fixed key order, 2-space indent, LF, trailing newline.** Writers emit
  canonical bytes so a no-op rewrite is byte-identical and never dirties
  the tree.
- **Each concern on its own lines.** An approval changes only the `pins`
  and `approved` lines; a relink changes `symbol`, `pins.symbol`, and
  `approved`. When the same link does conflict, the conflict hunk is small
  and readable.
- **`symbol` is backend-neutral** (file + qualified name). The
  backend-specific `symbol_id` is no longer persisted. Resolution looks up
  the qualified name in the index, preferring a match in `symbol.file`.
  This is the same fallback `evaluateLink` already uses when the id
  misses.
- **`pins.norm`** records which normalization produced the symbol hash
  (`ast` for builtin tree-sitter, `regex` for the fallback). Evaluation
  keeps today's rule (match either normalization), but the field makes a
  future normalization change detectable instead of mass-staling links.
- **Timestamps are ISO-8601 UTC strings**, readable in diffs.
- **`v`** is the per-file format version. Readers reject versions newer
  than they understand, naming the file.

Unlinking deletes the file. The link's past lives in git history.

## Actor Attribution

Every write records a non-null `by` and a `via`. `by` is resolved in
this order:

1. explicit actor: the `--actor` flag, or the MCP `actor` argument
2. `DRIFT_ACTOR` environment variable
3. `git config user.name` + `user.email` → `"Name <email>"`
4. CI identity: `GITHUB_ACTOR` → `"github:<login>"`

`via` names the channel: `cli`, `mcp`, `obsidian`, `vscode`, `sync`,
`verify`, `migrate`, or `resolve`. The editors pass `--via` when they
shell out to the CLI. If no identity can be resolved, approve, relink, and
unlink **refuse** with a hint to set `git config user.email`. Sync is
allowed to create links with `by: "unknown"` only when it is not writing
to disk (see Frozen Check). `$USER` is no longer used: it is a machine
login, not an identity a reviewer can recognize.

## Loading and Indexing

There is no event fold. State is the set of files:

1. On engine open, read every `*.json` under `.drift/links/`. Each valid
   file is one `Link`.
2. Build in-memory maps: id → link, anchor id → links, spec file → links,
   code file → links, qualified name → links. Every current `DriftStore`
   query (`linksForSymbol`, `linksForAnchor`, `linksForSpecFile`,
   `linksForCodeFile`, `getLinkBySymbolAnchor`, `allLinks`) becomes a map
   lookup. Lookup stays O(edge degree).
3. Files that fail to parse — usually because they contain merge-conflict
   markers — are not loaded as links. They are reported as **unreadable**
   in a separate list. `status` prints them, and `--check` fails while any
   exist. `LinkStatus` keeps its three values; an unreadable file is not a
   link until it is resolved.
4. Two valid files describing the same current pair (possible after a
   relink on one branch and a create on another) are reported as
   duplicates. `drift resolve` merges them, keeping the older id.

Loading reads N small files. At 1,000 links this costs tens of
milliseconds on a local disk, below the cost of building the tree-sitter
index the same command already pays. If profiling ever shows otherwise,
`.drift/cache/` can memoize the maps keyed by directory mtime. That is an
optimization, not a source of truth.

The MCP server is long-lived: before each tool call it checks the
directory's mtime and reloads only when it changed, so approvals made from
the CLI or the editors are visible without a restart.

## Writes and Concurrency

- Every write goes through a temp file in `.drift/links/` and a `rename`
  (atomic replace on POSIX; Node's rename uses replace-existing semantics on Windows). Readers never see a half-written link.
- Different links are different files, so concurrent writers (the CLI, the
  VS Code extension, and the Obsidian plugin all shell out to the same CLI)
  do not contend.
- Two simultaneous writes to the *same* link: the last rename wins. Both
  writers computed pins from the same working tree, so the loser's write is
  equivalent apart from timestamp and actor. No lock file is introduced.
- Leftover temp files (`.*.tmp`) from a crashed writer are ignored by the
  loader and swept by the next write.

## Merge Conflicts and drift resolve

Because the only conflicts left are same-link conflicts, they can be
resolved mechanically against the merged working tree:

- **Both sides edited the link** (two approvals, or approve vs relink).
  `drift resolve` reads the two versions from git's index stages (`:2:`
  ours, `:3:` theirs), so the conflict-marker style does not matter, and
  evaluates each against the merged code and spec:
  - exactly one side is fresh → take it
  - both fresh (typically identical pins) → take the later `approved.at`
  - neither fresh → take the later `approved.at`; the link stays stale and
    goes through `drift verify` / `drift approve` as usual
- **Add/add with differing content** (the same pair created on both
  sides). Resolved by the same rule.
- **Modify/delete** (approved on one side, unlinked on the other). This is
  not decided automatically: the two sides express opposite intents.
  `drift resolve` lists it and needs `--keep` or `--delete`.

`resolve` writes the chosen file and stages it with `via: "resolve"`
under the resolving user's identity. A custom merge driver that runs the
same logic during `git merge` can be added later as a local convenience.
It is never required, because hosted merges would not run it.

## History and Compaction

The `approvals` table is replaced by git history: `git log -p --
.drift/links/<id>.json` shows every approval, relink, and the final
removal, with the actor inside the diff and the committer in the commit.
`drift log <id>` wraps that command with formatted output. Files never
grow, and deleted links leave no residue, so there is nothing to compact.

This gives up recording approvals that were never committed. That is
intended: an approval that never reached a commit was never part of the
shared state.

## Anchor Cache

Anchors move to `.drift/cache/anchors.db` (SQLite, gitignored), keyed by
spec file with a content stamp (size + mtime, falling back to a content
hash). A lookup of anchor `docs/x.md#y` re-parses `docs/x.md` only when
its stamp changed. This fixes two existing bugs:

- `status` no longer reports against anchors from the last `drift index`
  run when the docs have changed since
- anchors from deleted spec files no longer linger; `replaceAnchorsForFile`
  never removed files that vanished

`drift index` becomes a cache warm-up rather than a required step. The
cache can be deleted at any time; the next command rebuilds it.

SQLite is kept for the cache because `better-sqlite3` is already a
dependency (the CodeGraph backend reads its index through it), so nothing
new enters the install. Moving the cache to JSON later is a local change
behind the same interface.

## Frozen Check

Today CI runs `drift check`, and the sync step inside it creates links
for any new `@spec:` annotation, pinning whatever code is in the PR. A
link the author never committed therefore shows up green in CI. With a
text store, this becomes visible and fixable:

- `drift check --frozen` (used in CI and the PR bot) loads links
  read-only. An annotation without a committed link file is an error:
  `uncommitted link: run drift sync and commit .drift/links/`.
- Local `drift check` keeps today's behavior and writes new link files,
  which then show up in `git status` as real, reviewable changes.

After the migration, running `check` on an unchanged tree writes nothing:
anchors go to the ignored cache, sync is idempotent, and canonical
serialization makes rewrites byte-identical.

## Migration (drift migrate)

`drift migrate` converts a v0.3 repository in one explicit step. It
creates commit-worthy files, so it never runs implicitly.

1. Open `.drift/drift.db` read-only. Refuse if `.drift/links/` already
   holds files, unless `--force`.
2. For each `links` row:
   - compute the content-derived id
   - copy the pins; set `norm` from the configured backend
   - `approved.by` = `approved_by` ?? the latest `approvals.actor` for the
     row ?? `"unknown"`, with `via: "migrate"`
   - `created.at` = `created_at`
   - write the file canonically
3. Print the old-id → new-id table, so references in open issues or notes
   can be translated.
4. Write the remaining `approvals` rows to the commit message body that
   the command suggests (the table holds 11 `create` rows in this
   repository). They are not kept as a file.
5. Replace `.drift/drift.db` with a tombstone (see Backward Compatibility),
   add `.drift/cache/` to `.gitignore`, and set `"store": "files"` in
   `.drift/config.json`.
6. Run `check --frozen`. The migration succeeds only if every link that
   was fresh before is fresh after. It then prints the `git add` / `git
   commit` to run. It never commits on its own.

The new CLI on a repository that still has a real `drift.db` and no
`.drift/links/` stops with `this repository uses the v0.3 store — run
drift migrate`. It does not fall back silently.

## Backward Compatibility

The dangerous case is an old CLI (≤ 0.3) on a migrated repository.
`npx driftdocs` in the shipped PR-bot template and git hook resolves to
whatever version is installed. If `.drift/drift.db` simply disappeared,
the old `DriftStore` would create a fresh empty database, find zero links,
and pass `--check`: a silent false green.

To prevent that, migration commits a **tombstone**: a small text file at
`.drift/drift.db` that says the store moved and names the minimum
version. better-sqlite3 is expected to reject it on the first pragma with
"file is not a database" (to be confirmed by the compatibility test
below), so the old CLI fails loudly instead of reporting green. The new
CLI ignores the tombstone, recognized by its first line.

Other compatibility points:

- `.drift/config.json` gains `"store": "files"`. Older CLIs ignore
  unknown keys. `validateConfig` warns when it is missing on a repository
  that has `.drift/links/`.
- JSON output of `status`, `code`, `file-links`, and the MCP tools changes
  `linkId` from number to string. That is breaking for consumers, so the
  CLI moves to 0.4.0 and the Obsidian/VS Code builds that understand
  string ids declare the CLI version they need.

## Impact

**packages/core**
- Split `DriftStore` into two parts:
  - a `LinkStore` interface (implemented by `FileLinkStore`, plus
    `SqliteLinkStore` kept only for `migrate` and tests)
  - an `AnchorCache`
- `Link.id: string`; `Link.symbolId` replaced by `{ file, name }`;
  `approvedBy` non-null; add `approvedVia`.
- `DriftEngine` takes the actor as `{ by, via }` everywhere; add
  `resolveActor()`.
- `syncDeclarations` passes an actor.
- `evaluateLink` resolves symbols by `{ file, name }`.
- New: `loadLinks` (with unreadable/duplicate reporting), `resolveConflicts`,
  `migrateFromSqlite`.
- `verify.ts` sorts by string id.

**packages/cli**
- `approve`, `relink`, and `unlink` take id prefixes, plus `--actor` and
  `--via`.
- New commands: `migrate`, `resolve`, `log`, and `check --frozen`.
- `status` lists unreadable and duplicate files.

**packages/mcp**
- `linkId` becomes a string in every schema; `drift_approve` resolves the
  actor through `resolveActor()` and falls back to `"mcp"` only for `via`.
- Reload on directory change.

**obsidian-plugin / vscode-extension**
- `linkId: string`.
- Pass `--via obsidian` / `--via vscode`.
- Show a "resolve conflict" notice when the CLI reports unreadable link
  files.

**templates / CI**
- `drift-pr-bot.yml`, `post-commit`, and `.github/workflows/drift.yml`
  switch to `check --frozen`.

**docs**
- README data-model and usage sections.
- Fold the decisions above into `docs/design.md` as linked sections:
  Link Identity, Text Link Store, Merge Resolution, Frozen Check.

## Test Plan

Unit (node:test, no git):
- canonical serialization round-trips byte-identically; key order is
  stable
- the content-derived id is stable, rehashes on collision, and does not
  change after relink
- prefix resolution: unique, ambiguous, too short, and number-shaped input
- loader: skips files with conflict markers, temp files, and unknown `v`;
  reports duplicates
- actor resolution order; approve refuses without identity
- anchor cache: stamp invalidation; deleted spec files drop out

Merge simulations (real `git` in a temp repository, the same fixture
style as `makeFixtureRepo`; each starts from a common base with fresh
links):
1. Branches approve **different** links → `git merge` is clean; both
   links fresh.
2. Branches create **different** links → clean.
3. Branches create the **same** pair with identical content → clean, one
   file. With different `approved.at` → add/add conflict → `drift
   resolve` produces one file.
4. Branches approve the **same** link after different code edits → content
   conflict → `resolve` picks the side fresh against the merged tree.
5. Approve on one side, unlink on the other → modify/delete →
   `resolve` refuses without `--keep`/`--delete`.
6. A conflicted file left unresolved → `status --check` fails and lists it
   as unreadable.

Regression and compatibility:
- `drift check` on an unchanged tree leaves `git status --porcelain`
  empty.
- `check --frozen` fails on an annotation without a committed link.
- `migrate` on a copy of this repository's `.drift/drift.db`: 11 links,
  all fresh before and after, every `approved.by` non-null.
- The tombstone makes driftdocs 0.3.0 exit non-zero (run the published
  0.3.0 package against a migrated fixture).
- The MCP server sees an approval written by the CLI without a restart.

## Implementation Phases

| Phase | Scope | Estimate |
| --- | --- | --- |
| 0 | `resolveActor`, `{ file, name }` symbol keys, `approvedBy` non-null — still on SQLite; fixes attribution immediately | 0.5 day |
| 1 | `LinkStore` / `AnchorCache` split; `FileLinkStore`; loader; string ids and prefix resolution in core | 2 days |
| 2 | CLI, MCP, and editor id migration; `--actor`/`--via`; `check --frozen`; templates and CI | 1.5 days |
| 3 | `drift migrate`, tombstone, `resolve`, `log`; migrate this repository (dogfood) | 1.5 days |
| 4 | merge-simulation and compatibility test suites; README and `docs/design.md` updates with `@spec:` links | 1.5 days |

About 7 days of solo work. Phase 0 is independent and can ship as 0.3.x.
Phases 1–3 ship together as 0.4.0, because string ids are a breaking
change.

## Open Questions

- **Breaking `linkId` to a string.** The alternative — keep a local
  integer alias alongside the content id — was rejected because the alias
  would differ between clones and branches. Is a 0.4.0 breaking release
  acceptable for MCP and editor consumers?
- **Tombstone at `.drift/drift.db`.** It is effective against silent false
  greens, but it is an unusual trick (a text file with a `.db` name). The
  alternative is documentation only, accepting the risk for users of the
  PR-bot template who don't pin the version.
- **Attribution format.** `"Name <email>"` from git config puts email
  addresses into committed files. That is already true of commits, but
  some teams may prefer `user.name` only, or a `DRIFT_ACTOR` convention.
- **`check --frozen` as the CI default.** It turns "annotation added but
  link not committed" from silently green into red. That is stricter, but
  the shipped PR bot is deliberately non-blocking (`|| true`), so the
  change only affects repositories that gate on `--check`.
- **Legacy approval history.** The proposal drops the `approvals` table
  (here: 11 `create` rows with null actors) instead of carrying it as a
  file. Keep it as `.drift/legacy-approvals.jsonl` if long-lived
  repositories need it.
