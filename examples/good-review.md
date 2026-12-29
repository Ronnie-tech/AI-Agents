# Good Review Example

This synthetic example demonstrates a concise, evidence-based finding. The sample path and behavior are illustrative.

## Summary

Reviewed the changed merge predicate in `src/customer_merge.py` and its unit test. The predicate matches updates by customer ID but does not constrain the target by tenant, allowing a source row to update a different tenant's record when IDs are tenant-local.

## Blockers

None.

## Major

### Merge can update another tenant's customer
- **Severity:** Major
- **File:** `src/customer_merge.py`
- **Line:** `38`
- **Problem:** The Delta merge condition matches only `target.customer_id = source.customer_id`; the same function receives tenant-local customer IDs from multiple tenants.
- **Why it matters:** When two tenants have the same customer ID, the source row matches both target records because the predicate omits the tenant key.
- **Production impact:** A batch can overwrite customer attributes across tenant boundaries, causing cross-tenant data corruption and possible privacy exposure.
- **Suggested fix:** Include `tenant_id` in the merge predicate and add a test with the same customer ID in two tenants that proves only the matching tenant row changes.

## Minor

None.

## Production Checklist

| Category | Status | Evidence / limitation |
|---|---|---|
| Correctness | Finding reported | Merge predicate and tenant-local key contract |
| Security | Finding reported | Cross-tenant isolation impact; no credential review in this example |
| Performance | Not assessed | No runtime plan or representative scale supplied |
| Reliability | Assessed | Merge path reviewed; retry behavior not in scope |
| Maintainability | Assessed | Predicate is direct and localized |
| Architecture | Not assessed | Limited to one merge function |
| Scalability | Not assessed | No workload profile supplied |
| Data Engineering Best Practices | Finding reported | Composite business key is not used in merge |
| Observability | Not assessed | No monitoring code in scope |
| Testing | Finding reported | Existing test does not cover tenant-local ID collision |

## Overall Recommendation

Request changes
