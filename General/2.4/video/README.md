# Video test files

See the [2.4 README](../README.md) for the naming codes, the signing certificate, and how these files were made and checked.

## CogProof files (`cogproof-20261029-*`)

Each format has the same six files:

* **C**: a 2-second 320×240 ffmpeg `testsrc2` clip, signed with a `c2pa.created` action (`algorithmicMedia`).
* **CA**: the clip with its brightness reduced. C is its parent ingredient, with `c2pa.opened` and `c2pa.edited` actions.
* **CAI**: as CA, with an unsigned blue square overlaid as a component ingredient (`c2pa.placed`).
* **E-dat-CA**, **E-sig-CA**, **E-uri-CA**: copies of CA, each damaged in one way (see Bad, below).

| Format | Folder | Embedding (2.4) | Hard binding |
| ------ | ------ | --------------- | ------------ |
| MP4 (H.264) | `mp4` | BMFF `uuid` box, before `moov` and `mdat` | `c2pa.hash.bmff.v3` |
| MOV (H.264) | `mov` | BMFF `uuid` box, before `moov` and `mdat` | `c2pa.hash.bmff.v3` |
| AVI (Motion JPEG) | `avi` | RIFF `C2PA` chunk, last | `c2pa.hash.data` |

### Good

| File | Expected result |
| ---- | --------------- |
| [good-cogproof-20261029-C.mp4](mp4/good-cogproof-20261029-C.mp4) | Valid, no ingredients |
| [good-cogproof-20261029-CA.mp4](mp4/good-cogproof-20261029-CA.mp4) | Valid, one parent ingredient |
| [good-cogproof-20261029-CAI.mp4](mp4/good-cogproof-20261029-CAI.mp4) | Valid, one parent and one component ingredient |
| [good-cogproof-20261029-C.mov](mov/good-cogproof-20261029-C.mov) | Valid, no ingredients |
| [good-cogproof-20261029-CA.mov](mov/good-cogproof-20261029-CA.mov) | Valid, one parent ingredient |
| [good-cogproof-20261029-CAI.mov](mov/good-cogproof-20261029-CAI.mov) | Valid, one parent and one component ingredient |
| [good-cogproof-20261029-C.avi](avi/good-cogproof-20261029-C.avi) | Valid, no ingredients |
| [good-cogproof-20261029-CA.avi](avi/good-cogproof-20261029-CA.avi) | Valid, one parent ingredient |
| [good-cogproof-20261029-CAI.avi](avi/good-cogproof-20261029-CAI.avi) | Valid, one parent and one component ingredient |

### Bad

| File | Change to CA | Expected failure |
| ---- | ------------ | ---------------- |
| [bad-cogproof-20261029-E-dat-CA.mp4](mp4/bad-cogproof-20261029-E-dat-CA.mp4) | CA's manifest store on a copy of CA with an 8×8 black box drawn on every frame | `assertion.bmffHash.mismatch` |
| [bad-cogproof-20261029-E-sig-CA.mp4](mp4/bad-cogproof-20261029-E-sig-CA.mp4) | Last byte of the claim signature flipped | `claimSignature.mismatch` |
| [bad-cogproof-20261029-E-uri-CA.mp4](mp4/bad-cogproof-20261029-E-uri-CA.mp4) | One letter of the `c2pa.edited` description changed | `assertion.hashedURI.mismatch` |
| [bad-cogproof-20261029-E-dat-CA.mov](mov/bad-cogproof-20261029-E-dat-CA.mov) | CA's manifest store on a copy of CA with an 8×8 black box drawn on every frame | `assertion.bmffHash.mismatch` |
| [bad-cogproof-20261029-E-sig-CA.mov](mov/bad-cogproof-20261029-E-sig-CA.mov) | Last byte of the claim signature flipped | `claimSignature.mismatch` |
| [bad-cogproof-20261029-E-uri-CA.mov](mov/bad-cogproof-20261029-E-uri-CA.mov) | One letter of the `c2pa.edited` description changed | `assertion.hashedURI.mismatch` |
| [bad-cogproof-20261029-E-dat-CA.avi](avi/bad-cogproof-20261029-E-dat-CA.avi) | CA's manifest store on a copy of CA with an 8×8 black box drawn on every frame | `assertion.dataHash.mismatch` |
| [bad-cogproof-20261029-E-sig-CA.avi](avi/bad-cogproof-20261029-E-sig-CA.avi) | Last byte of the claim signature flipped | `claimSignature.mismatch` |
| [bad-cogproof-20261029-E-uri-CA.avi](avi/bad-cogproof-20261029-E-uri-CA.avi) | One letter of the `c2pa.edited` description changed | `assertion.hashedURI.mismatch` |

Each bad file fails for one reason only.

Each file has a C2PA Tool style report in `manifests/<name>/manifest_store.json` and `manifests/<name>/detailed.json`, next to the file.
