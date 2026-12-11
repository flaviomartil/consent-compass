# Worked Examples — Consent Compass (`/consent`)

## Example 1: Primary synthetic workflow (`disclosure_missing_scope.json`)

```bash
python skills/consent/scripts/consent.py inspect --fixture fixtures/disclosure_missing_scope.json --verbose
```

- Verifies tenant isolation and SHA-256 source record provenance.
- Builds typed KG nodes and role-labelled `QualifiedRelation` hyperedges.
- Returns explicit gate status (`draft` or `review`) with owner accountability.

## Example 2: JSON-LD dry-run export

```bash
python skills/consent/scripts/consent.py explain --fixture fixtures/disclosure_revoked.json --format jsonld --dry-run
```

- Emits local-context JSON-LD 1.1 (`@context` + `@graph`) validated against `ontology/shapes.ttl`.
