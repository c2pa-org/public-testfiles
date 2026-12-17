# Text test files

See the [2.5 README](../README.md) for the naming codes, the signing certificate, and how these files were made and checked.

## CogProof files (`cogproof-20261029-*`)

Each format has the same six files:

* **C**: a text file reading "C2PA test document.", signed with a `c2pa.created` action (`algorithmicMedia`). The WebVTT and TTML files hold the same text as cues and paragraphs.
* **CA**: the file with edited text. C is its parent ingredient, with `c2pa.opened` and `c2pa.edited` actions.
* **CAI**: as CA, plus a paragraph from an unsigned component file (`c2pa.placed`).
* **E-dat-CA**, **E-sig-CA**, **E-uri-CA**: copies of CA, each damaged in one way (see Bad, below).

| Format | Folder | Embedding (2.5) | Hard binding |
| ------ | ------ | --------------- | ------------ |
| Plain text | `txt` | `C2PATextManifestWrapper` (variation selectors) at the end, with deterministic padding | `c2pa.hash.data` |
| WebVTT | `vtt` | `NOTE` comment with the `BEGIN`/`END C2PA MANIFEST` block, right after the `WEBVTT` header (exclusion per c2pa-org/specs-core#2664) | `c2pa.hash.data` |
| TTML | `ttml` | Base64 in `/tt:tt/tt:head/tt:metadata/c2pa:manifest`, `xmlns:c2pa` on the root | `c2pa.hash.data` |

### Good

| File | Expected result |
| ---- | --------------- |
| [good-cogproof-20261029-C.txt](txt/good-cogproof-20261029-C.txt) | Valid, no ingredients |
| [good-cogproof-20261029-CA.txt](txt/good-cogproof-20261029-CA.txt) | Valid, one parent ingredient |
| [good-cogproof-20261029-CAI.txt](txt/good-cogproof-20261029-CAI.txt) | Valid, one parent and one component ingredient |
| [good-cogproof-20261029-C.vtt](vtt/good-cogproof-20261029-C.vtt) | Valid, no ingredients |
| [good-cogproof-20261029-CA.vtt](vtt/good-cogproof-20261029-CA.vtt) | Valid, one parent ingredient |
| [good-cogproof-20261029-CAI.vtt](vtt/good-cogproof-20261029-CAI.vtt) | Valid, one parent and one component ingredient |
| [good-cogproof-20261029-C.ttml](ttml/good-cogproof-20261029-C.ttml) | Valid, no ingredients |
| [good-cogproof-20261029-CA.ttml](ttml/good-cogproof-20261029-CA.ttml) | Valid, one parent ingredient |
| [good-cogproof-20261029-CAI.ttml](ttml/good-cogproof-20261029-CAI.ttml) | Valid, one parent and one component ingredient |

### Bad

| File | Change to CA | Expected failure |
| ---- | ------------ | ---------------- |
| [bad-cogproof-20261029-E-dat-CA.txt](txt/bad-cogproof-20261029-E-dat-CA.txt) | CA's manifest store on a copy of CA with one letter of the text changed | `assertion.dataHash.mismatch` |
| [bad-cogproof-20261029-E-sig-CA.txt](txt/bad-cogproof-20261029-E-sig-CA.txt) | Last byte of the claim signature flipped | `claimSignature.mismatch` |
| [bad-cogproof-20261029-E-uri-CA.txt](txt/bad-cogproof-20261029-E-uri-CA.txt) | One letter of the `c2pa.edited` description changed | `assertion.hashedURI.mismatch` |
| [bad-cogproof-20261029-E-dat-CA.vtt](vtt/bad-cogproof-20261029-E-dat-CA.vtt) | CA's manifest store on a copy of CA with one letter of the text changed | `assertion.dataHash.mismatch` |
| [bad-cogproof-20261029-E-sig-CA.vtt](vtt/bad-cogproof-20261029-E-sig-CA.vtt) | Last byte of the claim signature flipped | `claimSignature.mismatch` |
| [bad-cogproof-20261029-E-uri-CA.vtt](vtt/bad-cogproof-20261029-E-uri-CA.vtt) | One letter of the `c2pa.edited` description changed | `assertion.hashedURI.mismatch` |
| [bad-cogproof-20261029-E-dat-CA.ttml](ttml/bad-cogproof-20261029-E-dat-CA.ttml) | CA's manifest store on a copy of CA with one letter of the text changed | `assertion.dataHash.mismatch` |
| [bad-cogproof-20261029-E-sig-CA.ttml](ttml/bad-cogproof-20261029-E-sig-CA.ttml) | Last byte of the claim signature flipped | `claimSignature.mismatch` |
| [bad-cogproof-20261029-E-uri-CA.ttml](ttml/bad-cogproof-20261029-E-uri-CA.ttml) | One letter of the `c2pa.edited` description changed | `assertion.hashedURI.mismatch` |

Each bad file fails for one reason only.

c2pa-rs writes plain text, structured text and TTML behind its `unstable_plain_text`, `unstable_structured_text` and `unstable_ttml` features; TTML with contentauth/c2pa-rs#2963.

The WebVTT files follow c2pa-org/specs-core#2664 rather than the published 2.5 text: the exclusion range covers only the `BEGIN` delimiter through the `END` delimiter, and the `NOTE ` prefix and line terminators are hashed. They are signed by c2pa-rs `mrappard/c2pa-rs-text-support:integration/plugfest-formats` (0.93.0-dev).

XML is not included: the structured-text delimiters contain `--`, which XML 1.0 forbids in a comment (c2pa-org/specs-core#2590).

Each file has a C2PA Tool style report in `manifests/<name>/manifest_store.json` and `manifests/<name>/detailed.json`, next to the file.
