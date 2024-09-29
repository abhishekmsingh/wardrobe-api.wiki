[[__toc__]]

## Format
### Reason
### Consequences

## Separate Image API for Items
### Reason
1. The image field in the `Item` object is of type `string` (for storing the reference URL) whereas the uploaded image will be of type `binary`, causing incompatibility. 
2. FE uses codegen + typescript. The API request will only accept data of type `Item`. It also (possibly) rejects carrying multi-part data since it is not part of the contract.
3. Encoding to base64 and sending as a `string` is also not possible as the value can get very very huge for big/high quality images.

### Consequences
1. Extra work to maintain atomicity while creating/deleting items and their images.
2. Extra APIs to maintain in the backend and FE logic to call them.