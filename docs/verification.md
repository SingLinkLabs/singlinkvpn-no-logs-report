# Verify the signed no-logs manifest

```sh
npm test
```

The verifier checks the expected public-key fingerprint, validates the Ed25519 signature over `artifacts/no-logs-v1.0/upstream.sha256`, and confirms that the manifest contains all six catalogued language files and SHA-256 digests.

To fetch every official language file and compare its bytes with the signed digest:

```sh
npm run verify:remote
```

A valid signature establishes integrity since signing. It does not independently reproduce the verification procedure or prove every statement in the report.
