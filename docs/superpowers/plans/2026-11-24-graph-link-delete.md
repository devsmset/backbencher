# Graph Link Delete Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Let the analyst delete (and restore) one link at a time from the session graph's details panel, staged until Save, persisted across re-derivation, and seen by every reader of a session's links.

**Architecture:** Deleted links are recorded in `session_curation.deleted_links`; `session_call_edges` is written only by derivation. `sessionGraphs.listBySession` prunes links touching deleted calls and deleted links on read, so every reader gets the pruned set. `sessions.deleteCalls` (the Save) takes calls plus link deletes/restores together and no longer rewrites stored links. The web graph stages link edits next to `pendingDeletes` through a small pure module.

**Tech Stack:** TypeScript strict, pnpm workspaces, zod, drizzle + better-sqlite3, tRPC, React + reactflow, vitest.

**Spec:** `docs/superpowers/specs/2026-11-24-graph-link-delete-design.md`

## Global Constraints

- Packages resolve through compiled `dist/`: rebuild a package before its dependents see a change. Order: schemas → shared → llm → derive → store → agent → testkit → recorder → portal-api → portal-web.
- `portal-web` is built by Vite without type checks: run `pnpm --filter @backbencher/portal-web typecheck` too.
- Link identity is exactly `producerCorrelationId`, `producerJsonPath`, `consumerCorrelationId`, `consumerLocation`, `consumerJsonPath`.
- Stored deleted links omit `value`.
- Only derivation writes `session_call_edges`. Nothing else may rewrite it.
- No warnings for deleting a real link; the existing "would orphan a call" rule is unchanged.
- No browser/Playwright UI checks: the user does visual testing.
- After code changes, run `graphify update .`.

## Review Focus

1. A deleted link survives a later call-deletion Save and stays restorable (the trap the design removes) — Task 2 regression test.
2. Restoring a link while deleting its producer in the same Save is blocked server-side — Task 2.
3. A deleted link stays deleted after a full re-derivation — Task 1 (store) and Task 2 (router).
4. A Save with only link edits (no calls) works, and an entirely empty Save is rejected — Task 2.
5. Toggling the same link delete → restore before Save leaves no staged edit (count back to 0, Save hidden) — Task 3.

---

### Task 1: Store deleted links and prune links on read

**Files:**
- Modify: `packages/schemas/src/apimodel.ts` (next to `SessionCallEdgeSchema`, ~L79)
- Modify: `packages/store/src/migrate.ts` (append after `0006_session_link_key_filter`)
- Modify: `packages/store/src/schema.ts:93-100`
- Modify: `packages/store/src/repos/curation.ts`
- Modify: `packages/agent/test/pack.test.ts:66` (delete the `sessionGraphs.replaceForSession("s1", [])` line; the table is already empty)
- Test: `packages/store/test/curation.test.ts`

**Interfaces:**
- Produces (schemas): `SessionLinkSchema = SessionCallEdgeSchema.omit({ value: true })`, `type SessionLink`; `type SessionLinkRef = Pick<SessionCallEdge, "producerCorrelationId" | "producerJsonPath" | "consumerCorrelationId" | "consumerLocation" | "consumerJsonPath">`; `sessionLinkId(link: SessionLinkRef): string` (JSON of the five identity fields in that fixed order).
- Produces (store): `SessionCurationRow.deletedLinks: SessionLink[]`; `sessionCuration.setDeletedLinks(sessionId: string, links: SessionLink[], actor: string): void` (replaces the list, deduplicated by `sessionLinkId`, sorted by it); `sessionGraphs.listBySession(sessionId: string, deletedLinks?: SessionLinkRef[]): SessionCallEdge[]` (prunes links touching the session's `deletedCorrelationIds`, and links matching `deletedLinks ?? curation.deletedLinks`). `sessionGraphs.replaceForSession` is removed.

- [ ] **Step 1: Write the failing tests** in `packages/store/test/curation.test.ts`, using a local fixture `link(p, c, path = "Authorization")` shaped like `edge()` in `packages/portal-api/test/curation.test.ts:13`:
  - `describe("migration 0007_session_deleted_links")` → `it("gives curation rows that existed before it an empty list")`: same rewind pattern as the 0006 test (drop `deleted_links`, delete the `_migrations` row, insert a row, rerun); `expect(row.links).toBe("[]")`.
  - `describe("sessionCuration deleted links")`:
    - `it("defaults to an empty list")` → `get("s1")?.deletedLinks` `toEqual([])` after `setUseAsReference`.
    - `it("round-trips without value, deduplicated, replacing the previous list")` → `setDeletedLinks("s1", [noValue(a), noValue(a), noValue(b)])` gives 2 entries, none with a `value` key; a second call with `[noValue(b)]` gives exactly `[noValue(b)]`.
    - `it("is preserved when deletions, exclusions or the reference flag change")` → mirror the existing preservation test.
  - `describe("sessionGraphs.listBySession pruning")` (seed links with `store.saveDerivation({ operations: [], dataflow: [], flows: [], sessionGraphs: { s1: [link("p1","c1"), link("p2","c2","x-other")] } })`, other required `DerivationInput` fields empty):
    - `it("drops links touching a deleted call")` → after `setDeleted("s1", ["c2"])`, ids are `["p1->c1"]`.
    - `it("drops deleted links")` → after `setDeletedLinks("s1", [noValue(link("p1","c1"))])`, ids are `["p2->c2"]`.
    - `it("uses the given deleted-links list instead of the saved one")` → with the same saved list, `listBySession("s1", [])` has both links.
    - `it("still drops deleted links after re-derivation")` → call `saveDerivation` again with both links; ids are still `["p2->c2"]`.

- [ ] **Step 2: Run to verify they fail**

Run: `pnpm --filter @backbencher/schemas build && pnpm --filter @backbencher/store test -- curation`
Expected: FAIL (`setDeletedLinks` is not a function / column missing).

- [ ] **Step 3: Implement.** Add the schemas exports above. Migration `0007_session_deleted_links`: `ALTER TABLE session_curation ADD COLUMN deleted_links TEXT NOT NULL DEFAULT '[]';`. Add the `deletedLinks` column to `sessionCuration` in `schema.ts` (JSON `SessionLink[]`), mirroring `excludedLinkKeys`. In `curation.ts`, extend `toRow`, `upsert`'s patch and `values`, add `setDeletedLinks`, rewrite `listBySession` as specified, and remove `replaceForSession`. Parse stored links with `SessionLinkSchema`. Delete `pack.test.ts:66`.

- [ ] **Step 4: Run to verify they pass**

Run: `pnpm --filter @backbencher/schemas build && pnpm --filter @backbencher/store build && pnpm --filter @backbencher/store test && pnpm --filter @backbencher/store typecheck`
Expected: PASS. Then: `pnpm --filter @backbencher/agent test` → PASS. (`portal-api` fails to typecheck until Task 2 because `replaceForSession` is gone; that's expected.)

- [ ] **Step 5: Commit**

```bash
git add packages/schemas/src/apimodel.ts packages/store packages/agent/test/pack.test.ts
git commit -m "feat(store): record deleted session links and prune links on read"
```

### Task 2: Save link deletes and restores through sessions.deleteCalls

**Files:**
- Modify: `packages/portal-api/src/routers.ts:70-113` (`graph`), `:145-205` (`deleteCalls`)
- Test: `packages/portal-api/test/curation.test.ts`

**Interfaces:**
- Consumes: Task 1's `SessionLinkSchema`, `sessionLinkId`, `setDeletedLinks`, `listBySession(sessionId, deletedLinks?)`.
- Produces: `sessions.graph` returns `deletedLinks: SessionLink[]` (saved deleted links whose two calls are both in `nodes`; `[]` when not derived). `sessions.deleteCalls` input `{ sessionId: string; correlationIds?: string[]; deleteLinks?: SessionLink[]; restoreLinks?: SessionLink[] }`, at least one of the three non-empty (zod `.refine`, so an empty Save is `BAD_REQUEST`); returns `{ deleted: number }` (calls newly deleted, as today).

- [ ] **Step 1: Write the failing tests** in the `sessions router` describe, using `tokenSession` and the two-pair session from `"drops only edges touching the deleted call"` (L312). Take links from `(await caller().sessions.graph({ sessionId })).edges`:
  - `it("deletes a link without deleting any call")` → `deleteCalls({ sessionId, deleteLinks: [link] })` resolves `{ deleted: 0 }`; graph `edges` is `[]`, graph `deletedLinks` `toEqual([link])`; `store.sessionGraphs.listBySession(sessionId)` is `[]`; an audit entry with `action: "curate.delete"` has `diff.deleteLinks` `toEqual([link])`.
  - `it("lets one save delete a link and the call it kept alive")` → `deleteCalls({ sessionId, correlationIds: ["p1"], deleteLinks: [link] })` resolves `{ deleted: 1 }`.
  - `it("keeps a deleted link restorable after a later call deletion")` (two-pair session) → delete link `p1->c1`, save; then `deleteCalls({ correlationIds: ["c2"] })`; graph `deletedLinks` still has `p1->c1`; `deleteCalls({ restoreLinks: [thatLink] })`; `listBySession` ids `toEqual(["p1->c1"])` and graph `deletedLinks` is `[]`.
  - `it("blocks restoring a link while deleting its producer in the same save")` → after deleting the link, `deleteCalls({ correlationIds: ["p1"], restoreLinks: [link] })` rejects `PRECONDITION_FAILED`.
  - `it("keeps deleted links deleted across re-derivation")` → after deleting the link, `store.saveDerivation(runDerivation([session]))`; graph `edges` is `[]`.
  - `it("rejects a save with nothing in it")` → `deleteCalls({ sessionId })` rejects `BAD_REQUEST`.
  - `it("returns no deleted links for a session that has not been derived")` → extend the existing L180 assertion with `deletedLinks: []`.

- [ ] **Step 2: Run to verify they fail**

Run: `pnpm --filter @backbencher/portal-api test -- curation`
Expected: FAIL (unknown input keys stripped / `deletedLinks` undefined).

- [ ] **Step 3: Implement.** In `deleteCalls`: default the three arrays to `[]`; compute `nextDeletedLinks` = saved `deletedLinks` ∪ `deleteLinks` minus any whose `sessionLinkId` is in `restoreLinks`; `linksChanged` = the id sets differ. Return `{ deleted: 0 }` early only when there are no newly deleted calls **and** `!linksChanged`. Run the unknown-id check over `correlationIds` only. Build the orphan check from `withoutExcludedLinks(ctx.store.sessionGraphs.listBySession(sessionId, nextDeletedLinks), excludedLinkKeys)` passed to `assertDeletable(…, newlyDeleted)`. Do the curated-events write, flow filter and `setDeleted` only when calls were newly deleted. Remove the `sessionGraphs.replaceForSession` call and the `edges` filter that fed it. Call `setDeletedLinks` when `linksChanged`. Audit one `curate.delete` with `diff: { correlationIds: newlyDeleted, deleteLinks, restoreLinks }`. In `graph`, read `deletedLinks` from curation alongside `excludedLinkKeys` and filter it by `visibleNodeIds`.

- [ ] **Step 4: Run to verify they pass**

Run: `pnpm --filter @backbencher/portal-api test && pnpm --filter @backbencher/portal-api typecheck && pnpm --filter @backbencher/portal-api build`
Expected: PASS, including every pre-existing deleteCalls test (L118-347).

- [ ] **Step 5: Commit**

```bash
git add packages/portal-api
git commit -m "feat(portal-api): save link deletions and restores with the graph's Save"
```

### Task 3: Staged link edits (pure module)

**Files:**
- Create: `packages/portal-web/src/linkEdits.ts`
- Test: `packages/portal-web/test/linkEdits.test.ts`

**Interfaces:**
- Consumes: `sessionLinkId`, `SessionLinkRef` from `@backbencher/schemas`.
- Produces (all pure, generic over `E extends SessionLinkRef`):
  - `interface LinkEdits<E> { deletes: ReadonlyMap<string, E>; restores: ReadonlyMap<string, E> }` keyed by `sessionLinkId`; `emptyLinkEdits<E>(): LinkEdits<E>`.
  - `stageLinkDelete(edits, link): LinkEdits<E>`: if the link is in `restores`, removes it from there; otherwise adds it to `deletes`.
  - `stageLinkRestore(edits, link): LinkEdits<E>`: if the link is in `deletes`, removes it from there; otherwise adds it to `restores`.
  - `linksAfterEdits(edges: E[], savedDeleted: E[], edits): E[]`: `edges` minus `deletes`, plus the `savedDeleted` links in `restores`.
  - `deletedAfterEdits(savedDeleted: E[], edits): E[]`: `savedDeleted` minus `restores`, plus `deletes`.
  - `linkEditCount(edits): number`: `deletes.size + restores.size`.

- [ ] **Step 1: Write the failing tests** (`describe("linkEdits")`, fixtures `a`, `b` as `SessionLinkRef`-shaped objects):
  - `it("stages a delete and shows it among the deleted")` → `linksAfterEdits([a, b], [], e)` `toEqual([b])`; `deletedAfterEdits([], e)` `toEqual([a])`; count `1`.
  - `it("stages a restore of a saved deletion")` → with `savedDeleted = [a]`, `linksAfterEdits([b], [a], e)` contains `a` and `b`; `deletedAfterEdits([a], e)` `toEqual([])`.
  - `it("cancels a staged delete when the link is restored")` → delete then restore `a` → count `0`, `linksAfterEdits([a], [], e)` `toEqual([a])`.
  - `it("cancels a staged restore when the link is deleted again")` → restore then delete a saved `a` → count `0`, `deletedAfterEdits([a], e)` `toEqual([a])`.
  - `it("matches links by identity, not object reference")` → staging a delete with a structurally equal copy of `a` (different `confidence` too) removes `a`.

- [ ] **Step 2: Run to verify they fail**

Run: `pnpm --filter @backbencher/portal-web test -- linkEdits`
Expected: FAIL (module not found).

- [ ] **Step 3: Implement `packages/portal-web/src/linkEdits.ts`** with the signatures above. Return new `Map`s; never mutate the input edits.

- [ ] **Step 4: Run to verify they pass**

Run: `pnpm --filter @backbencher/portal-web test -- linkEdits`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add packages/portal-web/src/linkEdits.ts packages/portal-web/test/linkEdits.test.ts
git commit -m "feat(portal-web): model staged link deletions and restores"
```

### Task 4: Delete and restore links in the details panel

**Files:**
- Modify: `packages/portal-web/src/screens/SessionGraph.tsx` (`ConnectedEdges` L276-325, `NodeDetails` L397-462, `SessionGraphModal` state L471-500, `requestClose` L535, reset effect L674-681, toolbar Save/Discard/Compose L900-940)

**Interfaces:**
- Consumes: Task 2's `graph.data.deletedLinks`, `deleteCalls` input; Task 3's `LinkEdits` functions.

- [ ] **Step 1: Stage link edits in `SessionGraphModal`.** Add `const [linkEdits, setLinkEdits] = useState(emptyLinkEdits<GraphEdge>())`. Feed `linksAfterEdits(graph.data?.edges ?? [], graph.data?.deletedLinks ?? [], linkEdits)` everywhere `graph.data.edges` is read today: both `allEdges` and the `shownEdges` memo (add `linkEdits` to its deps). That way the graph, `findIsolatedCalls`, `blockersFor` and the hidden-link count all see staged edits. Let `stagedCount = pendingDeletes.size + linkEditCount(linkEdits)` replace `pendingDeletes.size` in the toolbar's "N staged", the Save/Discard visibility, the Compose button's disable rule and title, and `requestClose`'s prompt (wording: `Discard ${stagedCount} unsaved change(s)?`). Discard and the graph-content reset effect also reset `linkEdits` to `emptyLinkEdits()`.

- [ ] **Step 2: Save both.** The Save button calls `deleteCalls.mutate({ sessionId, correlationIds: [...pendingDeletes], deleteLinks: [...linkEdits.deletes.values()], restoreLinks: [...linkEdits.restores.values()] })`. Confirm text: `Save ${stagedCount} change(s) to this session? Deleted calls can't be undone.`

- [ ] **Step 3: Panel actions.** `NodeDetails` passes through `onDeleteLink(link: GraphEdge)` → `setLinkEdits((e) => stageLinkDelete(e, link))`, `onRestoreLink` likewise with `stageLinkRestore`, and `deletedLinks = deletedAfterEdits(graph.data?.deletedLinks ?? [], linkEdits)` filtered to links touching the call. In `ConnectedEdges`, each row ends with an icon button (`Trash2Icon`, `aria-label="Delete link"`, `title="Delete this link. Nothing is permanent until Save changes."`) calling `onDeleteLink(e)`. Below the rows, when the call has deleted links, show a muted line `{n} {n === 1 ? "link" : "links"} deleted`, then one row per deleted link (same produces/consumes layout, muted, struck through) ending with an `Undo2Icon` button (`aria-label="Restore link"`) calling `onRestoreLink`. Show "No connected values." only when there are neither live nor deleted links.

- [ ] **Step 4: Verify**

Run: `pnpm --filter @backbencher/portal-web typecheck && pnpm --filter @backbencher/portal-web test && pnpm --filter @backbencher/portal-web build`
Expected: PASS. No browser check: the user does visual testing.

- [ ] **Step 5: Full verification, graph update, commit**

Run: `pnpm -r build && pnpm -r typecheck && pnpm -r --filter '!@backbencher/recorder' test && graphify update .`
Expected: all PASS.

```bash
git add packages/portal-web/src/screens/SessionGraph.tsx
git commit -m "feat(portal-web): delete and restore links from the graph's details panel"
```
