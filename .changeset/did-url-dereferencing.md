---
'@credo-ts/cheqd': patch
'@credo-ts/indy-vdr': patch
---

Support the DID URL dereferencing API of `@credo-ts/core`, which needs a `@credo-ts/core` 0.8.0 alpha from 11 December 2026 or later. Verification methods are looked up with `DidDocument.getVerificationMethod`. The did:cheqd registrar binds each signing key to its KMS key by absolute id, so a `didDocumentRelativeKeyId` must name the method exactly, such as `#key-1`, rather than a suffix of its id.
