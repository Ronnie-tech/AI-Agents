# Unity Catalog

- Check that identities use least privilege and required catalog, schema, table, volume, and external-location grants are explicit.
- Prefer governed storage access through Unity Catalog objects and approved storage credentials; avoid embedded keys or bypass paths.
- Validate catalog/schema qualification where multiple environments or catalogs are possible; implicit current context can route writes incorrectly.
- Review ownership, service-principal identity, and deployment permissions separately; interactive user access does not prove job access.
- Do not claim a permission failure without showing the principal and required operation from code/configuration evidence.
- Keep secrets and sensitive identifiers out of notebooks, SQL text, and logs; report the location without repeating values.
