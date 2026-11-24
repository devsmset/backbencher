# Delete links from the graph's details panel — design

Short design (small change). Builds on the session graph modal and the Links filter
(`2026-09-27-graph-link-key-filter-design.md`).

## Intent

The analyst cuts a session down to the minimal set of API calls that makes a feature work. Some links
are wrong (derivation matched a value that only looked the same); some are real but irrelevant to the
feature. Either kind keeps a call alive that should go. Deleting the link lets the call become
isolated and removable.

## Goals

- Each row under **Connected values** in the right-hand details panel has a delete (trash) button for
  that one link (one producer → consumer pair).
- Everything is staged: a deleted link disappears from the graph and the panel at once, but nothing
  is persisted until **Save changes**. **Discard** drops staged link deletions along with staged call
  deletions. One Save can delete a link and the call it was keeping alive.
- Saved link deletions survive re-derivation.
- Every reader of a session's links sees the pruned set: the graph, the delete check, script
  generation (`generateFromSession`), the agent's `pack` and `embed`, and Compose's
  propose-from-session.
- A deleted link can be restored from the panel ("1 link deleted · restore" under the call it touched);
  the restore is staged until Save like everything else.

## Non-goals

- No warnings or guardrails about deleting a real link. The analyst is responsible. A consumer value
  with no link is sent as its recorded literal by generated scripts — that's accepted.
- No delete from the canvas (clicking an edge on the graph); the panel only.
- No change to the catalog-level dataflow or to derivation itself; this curates one session's links.
- No change to the Links filter (key-wide hiding stays separate) or to the existing rule that blocks
  removing a call whose value another call still consumes.

## Approaches

- **A. Record deleted links in session curation; filter on read (chosen).** A new `deleted_links`
  column on `session_curation` holds each deleted link's identity. `sessionGraphs.listBySession`
  drops them, so all readers get the pruned set with no per-reader change, and re-derivation's full
  rebuild is filtered the same way. Nothing is thrown away, so restore is trivial. Same pattern as
  `excludedLinkKeys`.
- **B. Physically remove rows on Save, re-apply after each re-derivation.** Keeps
  `session_call_edges` meaning "current links", but `saveDerivation` wipes and rebuilds that table,
  so the deletion list must be re-applied there too, and restore needs a re-derivation or a side copy
  of each deleted link. Two places to keep in sync. Rejected.

Picked: **A**, because it's one rule in one place and keeps restore cheap.

Within A, two ways to protect deleted links from `deleteCalls`' existing rewrite of the stored links:
guard it with a second, unfiltered read (the trap stays for the next writer), or stop rewriting the
table entirely and filter deleted calls on read too. Picked: **stop rewriting**.

## Design

- **Link identity:** `producerCorrelationId`, `producerJsonPath`, `consumerCorrelationId`,
  `consumerLocation`, `consumerJsonPath`. Correlation ids come from the raw capture, so the identity
  is stable across re-derivation.
- **Only derivation writes `session_call_edges`.** The table always means "what derivation found";
  every analyst edit lives in `session_curation`. Today `sessions.deleteCalls` rewrites the session's
  links via `sessionGraphs.replaceForSession` (its only caller) to drop links touching deleted calls.
  That rewrite goes away, and `replaceForSession` with it. This removes a trap: under a filtered read,
  any rewrite that started from the pruned list would permanently destroy previously deleted links
  and make them unrestorable. With no rewrite, nothing ever overwrites the full list.
- **Store:** migration `0007` adds `deleted_links TEXT NOT NULL DEFAULT '[]'` to `session_curation`;
  `SessionCurationRow` gains `deletedLinks`. `sessionGraphs.listBySession` returns the stored links
  minus (a) any link touching one of the session's `deletedCorrelationIds` and (b) the session's
  deleted links. Derivation already skips deleted calls (`derivationJob.ts`, `deletionMap()`), so
  after a re-derivation (a) is a no-op; between derivations it replaces the old rewrite. Every
  reader (graph, delete check, `generateFromSession`, `pack`, `embed`) gets the pruned set unchanged.
- **Save:** `sessions.deleteCalls` input gains optional `deleteLinks` and `restoreLinks`;
  `correlationIds` becomes optional, with at least one of the three non-empty. The orphan check runs
  over the links as they will be *after* the save: stored links minus deleted calls (saved and
  requested), minus the next deleted-links list (saved ∪ `deleteLinks` ∖ `restoreLinks`), minus the
  Links filter's excluded keys. Restores count, so restoring a link while deleting its producer in
  the same save is blocked. Computing that set is a read, not a rewrite. Calls and links are saved
  together and audited as one `curate.delete` entry. The flow rewrite (`flows.replaceForSession`)
  stays as it is.
- **`sessions.graph`:** also returns `deletedLinks`: the session's saved deleted links between visible
  calls, read from curation. Curation stores each deleted link whole except its captured `value`
  (matching uses only the identity fields), so a staged restore can be drawn back on the graph before
  Save, and the graph endpoint never needs the unfiltered table. *(Builder's-call note: a
  deleted link that a later re-derivation no longer finds still shows as restorable; restoring it is
  harmless and simply removes it from the list.)*
- **Regression test:** delete a link and save; delete a call and save; the link is still in
  `deletedLinks` and restoring it brings it back.
- **UI (`SessionGraph.tsx`):** staged link deletions and restores live next to `pendingDeletes`;
  `shownEdges` and the blocker checks (`blockersFor`, `findIsolatedCalls`) account for them, so a call
  freed by a staged link delete becomes removable at once. The toolbar's "N staged" count, Save
  confirm text, Discard, the close-with-unsaved prompt, and the Compose button's "save first" rule
  cover staged link changes as well as calls.

## Left to the builder

- Exact button styling and placement within a Connected values row, and the restore row's wording.
- Whether the "N staged" count shows calls and links separately or as one total.
- Test shape, following the existing curation/router tests.
