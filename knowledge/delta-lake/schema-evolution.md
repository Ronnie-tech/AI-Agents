# Delta Lake Schema Evolution

- Make schema evolution explicit and scoped. Broad automatic evolution can silently add unexpected fields or obscure upstream contract breaks.
- Check field names, types, nullability, nested structures, and case behavior against readers and downstream consumers.
- Type widening or incompatible changes can break older readers and historical data assumptions; verify compatibility policy and runtime support.
- Adding a nullable field is not automatically safe if downstream code assumes positional schemas or strict contracts.
- Coordinate schema and data backfills: metadata evolution alone does not populate or validate historical values.
- Test writes and reads across old/new schema versions, including rollback and mixed-version consumers where supported.
