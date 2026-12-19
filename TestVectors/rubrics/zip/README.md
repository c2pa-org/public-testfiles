# ZIP-based document crJSON

crJSON for three ZIP-based documents, each signed with a manifest embedded as `META-INF/content_credential.c2pa` and bound with a collection data hash (Spec 2.2 and 2.4 §A.6.2.1):

- `good-docx-signed.crjson.json`: Word document (`application/vnd.openxmlformats-officedocument.wordprocessingml.document`)
- `good-ppsx-signed.crjson.json`: PowerPoint slideshow (`application/vnd.openxmlformats-officedocument.presentationml.slideshow`)
- `good-odt-signed.crjson.json`: OpenDocument text (`application/vnd.oasis.opendocument.text`)

`TestZipCollectionHash` evaluates them against the Spec 2.2 and 2.4 rubrics with `--media-type`, as signed and with the collection data hash replaced by a data hash.

## How they were made

The documents are the c2pa-rs test fixtures `sample1.docx`, `sample1.ppsx` and `sample1.odt`, signed and read with the [`integration/all-prs` branch of c2pa-rs-text-support](https://github.com/mrappard/c2pa-rs-text-support/tree/integration/all-prs). Upstream c2pa-rs `main` cannot sign them yet: these documents store their entries deflated (contentauth/c2pa-rs#2765), and `.ppsx` is not a recognized format (contentauth/c2pa-rs#2766). The signer is the SDK's test certificate, trusted through the test settings.
