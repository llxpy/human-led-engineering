# Project ownership map

Start from what a person actually does. Inspect entry points, wiring, storage and tests; follow callers and consumers across boundaries. Prefer a few representative paths over a directory dump. State the scope first. If sources are unavailable, label supplied facts and gaps; request only the missing artifact that would change the answer.

## Full view — adapt these six headings to the project

- **Responsibilities:** group by capability. Name each component’s job, boundary, dependency and a real relative path or symbol.
- **Business paths:** action → entry → decision → side effect → visible outcome. Mark async handoffs and failure branches. Cover the primary journeys, not just the last diff.
- **Data:** trace identity, writer → authoritative state → readers, including persistence lifetime and stale copies. Identify where an invariant is enforced.
- **Decisions:** constraint → choice → alternative and cost → revisit condition. Cite a decision record or explicit statement. Code shows what exists, not why. Label suggestions separately.
- **Change impact:** connect a changed contract to downstream behavior, plausible breakage and a boundary check. Include migrations or mixed versions when relevant.
- **Triage:** symptom → first safe observation → what each result rules in or out → next location. Prefer a read-only check over replaying a side effect.

Anchor claims close to their evidence. Distinguish code inspection, executed checks, reports and unknowns. Do not equate a passing local test with deployed behavior. If docs conflict with code, flag the conflict and check the active wiring before replacing a claim.

## Incremental maintenance

1. When invoked, check the current request and visible project instructions for authorization. A one-time save ends after that write. Only maintain on future tasks with visible ongoing permission for this project. Read-only requests override it. No background monitoring.
2. Use the designated document or existing canonical map; otherwise use `docs/project-map.md` for authorized writes. If targets conflict, clarify before writing. Keep decision notes separate. Never store credentials, personal data, raw payloads or learner history.
3. After meaningful changes, compare the diff with the map. Recheck changed edges plus their callers, consumers and checks. For a new map establish the baseline first. If coverage is partial, say which paths were inspected. Do not imply untouched sections were revalidated.
4. Update affected entries in place, remove obsolete generated links and preserve human notes. Flag conflicting manual claims alongside the evidence. Skip unchanged content, including cosmetic-only changes. Re-read the diff for duplicates and broken references. No commit or publication without permission.

## Example: pending order after payment (fictional)

`receivePayment` records an event; `applyPayment` consumes it and writes the order; `showOrder` reads that order. The event is not proof the order changed. For one synthetic ID compare event and order: missing event → inspect receipt; event present but order pending → inspect consumer outcome; order paid → inspect the read path. Delivery guarantees and the reason for async processing remain unknown. Do not charge again to diagnose.
