# PDF test files

See the [2.5 README](../README.md) for the naming codes, the signing certificate, and how these files were made and checked.

## CogProof files (`cogproof-20261029-*`)

Each format has the same six files:

* **C**: a one-page PDF reading "C2PA test document.", signed with a `c2pa.created` action (`algorithmicMedia`).
* **CA**: the page with edited text. C is its parent ingredient, with `c2pa.opened` and `c2pa.edited` actions.
* **CAI**: as CA, plus a paragraph from an unsigned component PDF (`c2pa.placed`).
* **E-dat-CA**, **E-sig-CA**, **E-uri-CA**: copies of CA, each damaged in one way (see Bad, below).

| Format | Folder | Embedding (2.5) | Hard binding |
| ------ | ------ | --------------- | ------------ |
| PDF | `pdf` | Embedded file stream with `Subtype application/c2pa`, `AFRelationship` `C2PA_Manifest`, in the catalog `AF` and `EmbeddedFiles` | `c2pa.hash.data` |

### Good

| File | Expected result |
| ---- | --------------- |
| [good-cogproof-20261029-C.pdf](pdf/good-cogproof-20261029-C.pdf) | Valid, no ingredients |
| [good-cogproof-20261029-CA.pdf](pdf/good-cogproof-20261029-CA.pdf) | Valid, one parent ingredient |
| [good-cogproof-20261029-CAI.pdf](pdf/good-cogproof-20261029-CAI.pdf) | Valid, one parent and one component ingredient |

### Bad

| File | Change to CA | Expected failure |
| ---- | ------------ | ---------------- |
| [bad-cogproof-20261029-E-dat-CA.pdf](pdf/bad-cogproof-20261029-E-dat-CA.pdf) | CA's manifest store on a copy of CA with one letter of the text changed | `assertion.dataHash.mismatch` |
| [bad-cogproof-20261029-E-sig-CA.pdf](pdf/bad-cogproof-20261029-E-sig-CA.pdf) | Last byte of the claim signature flipped | `claimSignature.mismatch` |
| [bad-cogproof-20261029-E-uri-CA.pdf](pdf/bad-cogproof-20261029-E-uri-CA.pdf) | One letter of the `c2pa.edited` description changed | `assertion.hashedURI.mismatch` |

Each bad file fails for one reason only.

2.5 moves `Subtype application/c2pa` from the file specification dictionary to the embedded file stream dictionary. These files have it on both, so they also meet 2.4. c2pa-rs writes them with contentauth/c2pa-rs#2960.

Each file has a C2PA Tool style report in `manifests/<name>/manifest_store.json` and `manifests/<name>/detailed.json`, next to the file.
