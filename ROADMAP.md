# docker-openssl-fips-builder roadmap

> **Status: REFERENCE** · Last verified: 2026-12-27
> Changes are proposed by docs-only PR.

## Mission

Build the FIPS OpenSSL provider image: the validated OpenSSL 3.1.2 `fips.so`.
Ship only the provider module, checksummed, for any OpenSSL 3.x host to install.

## Current milestone

None open; target kind RC.

## Now

- [#7](../../issues/7) deterministic trivy-image gate on a vulnerable image — blocked: labelled task:blocked
- [#24](../../issues/24) handbook conformance: CI, review and scan workflows, `docs/SPEC.md` — open
- [#29](../../issues/29) CI template files at the handbook's current version — open

## Next

Nothing queued.

## Later

- readiness: release artifacts signed before the first RC ([#13](../../issues/13), closed as deferred) — open

New work arrives as issues.

## Dependencies

- Up: none; no go.mod, no in-house module pins.
- Down: hosts and images that install the `fips.so` provider module, from the first release; nothing is released yet.

## Non-goals

- A complete OpenSSL build or replacement of system OpenSSL libraries; see [ownership and SDK boundary](../handbook/software/docs/00-ownership-and-sdk-boundary.md).
- Any OpenSSL release other than a FIPS 140-3 validated one.
