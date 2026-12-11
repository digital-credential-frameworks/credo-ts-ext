---
'@credo-ts/hedera': patch
---

After a did:hedera update, the registrar keeps a record key only when its `didDocumentRelativeKeyId` names a verification method of the updated DID document, compared by absolute id as `@credo-ts/core` binds keys. Before, it kept a key whose id was a suffix of a method id, such as `keys/1` for `subkeys/1` or `key-1` for `#key-1`, and dropped keys of methods embedded in a verification relationship.
