# Unstructured text (A.8) test material

Test material for [C2PA Appendix A.8 unstructured-text embedding](https://spec.c2pa.org/specifications/specifications/2.4/specs/C2PA_Specification.html#_embedding_manifests_into_unstructured_text),
which embeds a `C2PATextManifestWrapper` into text as a run of non-rendering
Unicode variation selectors.

These files exercise the **wrapper encoding and detection** — the interop-critical
part of A.8 that a text validator must implement — independent of manifest signing.
A.8 is defined in version 2.4 of the specification, which is why this material sits
under `2.4/` rather than `2.2/`.

## Files

- `writerslogic-20260714-a8-vectors.json` — byte-level conformance vectors: the
  `byteToVariationSelector` mapping, the `C2PATXT\0` magic code-point sequence,
  complete wrapper vectors in both unpadded and deterministically padded form, the
  `c2pa.hash.data` exclusion range for the example asset, and the expected outcome
  for each negative file.

Good:

- `good-writerslogic-20260714-a8-wrapper.txt` — visible sentence followed by an unpadded
  wrapper. A validator should locate it, decode it, and recover the payload.
- `good-writerslogic-20260714-a8-wrapper-padded.txt` — the same manifest with
  deterministic padding applied, so the wrapper is exactly `E_target` bytes.

Bad:

- `bad-writerslogic-20260714-a8-bad-magic.txt` — final magic byte is `0x01`.
- `bad-writerslogic-20260714-a8-bad-version.txt` — version field is `2`.
- `bad-writerslogic-20260714-a8-bad-length.txt` — declares 24 payload bytes, carries 16.
- `bad-writerslogic-20260714-a8-two-wrappers.txt` — two valid wrappers.
- `bad-writerslogic-20260714-a8-no-wrapper.txt` — the visible sentence alone.

In every negative case the asset is to be treated as if no manifests were located.

## Deterministic padding

The specification fixes the target wrapper length and the padding byte values, so
that compliant generators produce byte-identical wrappers for the same manifest.
For the 16-byte payload used here, `E_target = 3 + (13 + 16) * 4 + 6` = 125, the
unpadded wrapper is 114 bytes, and the 11-byte gap decomposes as one `0x00` followed
by two `0x10`. This is the part of A.8 where implementations most easily diverge,
which is why both forms are included.

## Notes

- The wrapper payload is a fixed placeholder (`c2pa-manifest-01`), not a signed
  Manifest Store; these test the transport and detection layer. Signed
  positive/negative manifest files await a text-capable Conforming Generator.
- The `.txt` files deliberately have no trailing newline, so that the byte offsets
  in the vectors file are unambiguous.
- These characters are invisible by design — inspect with a hex or code-point viewer.
- Vector values are derived from the specification and independently verified by
  decoding each file back to its payload.

Contributed by [WritersLogic](https://writerslogic.com).

---

# Structured text test files

See the [2.4 README](../README.md) for the naming codes, the signing certificate, and how these files were made and checked.

## CogProof files (`cogproof-20261029-*`)

Each format has the same six files:

* **C**: a Markdown file with YAML front matter, reading "C2PA test document.", signed with a `c2pa.created` action (`algorithmicMedia`).
* **CA**: the file with edited text. C is its parent ingredient, with `c2pa.opened` and `c2pa.edited` actions.
* **CAI**: as CA, plus a paragraph from an unsigned component file (`c2pa.placed`).
* **E-dat-CA**, **E-sig-CA**, **E-uri-CA**: copies of CA, each damaged in one way (see Bad, below).

| Format | Folder | Embedding (2.4) | Hard binding |
| ------ | ------ | --------------- | ------------ |
| Markdown | `md` | `BEGIN`/`END C2PA MANIFEST` block as a `#` comment line, first in the front matter, `data:` URI | `c2pa.hash.data` |

The Markdown files follow c2pa-org/specs-core#2664 rather than the published 2.4 text. The block is a `#` comment line, so the YAML front matter stays parseable, and the exclusion range covers only the `BEGIN` delimiter through the `END` delimiter. The comment prefix and line terminators are hashed. They are signed by c2pa-rs `mrappard/c2pa-rs-text-support:integration/plugfest-formats` (0.93.0-dev).

### Good

| File | Expected result |
| ---- | --------------- |
| [good-cogproof-20261029-C.md](md/good-cogproof-20261029-C.md) | Valid, no ingredients |
| [good-cogproof-20261029-CA.md](md/good-cogproof-20261029-CA.md) | Valid, one parent ingredient |
| [good-cogproof-20261029-CAI.md](md/good-cogproof-20261029-CAI.md) | Valid, one parent and one component ingredient |

### Bad

| File | Change to CA | Expected failure |
| ---- | ------------ | ---------------- |
| [bad-cogproof-20261029-E-dat-CA.md](md/bad-cogproof-20261029-E-dat-CA.md) | CA's manifest store on a copy of CA with one letter of the text changed | `assertion.dataHash.mismatch` |
| [bad-cogproof-20261029-E-sig-CA.md](md/bad-cogproof-20261029-E-sig-CA.md) | Last byte of the claim signature flipped | `claimSignature.mismatch` |
| [bad-cogproof-20261029-E-uri-CA.md](md/bad-cogproof-20261029-E-uri-CA.md) | One letter of the `c2pa.edited` description changed | `assertion.hashedURI.mismatch` |

Each bad file fails for one reason only.

c2pa-rs writes structured text behind its `unstable_structured_text` feature. Plain text (`.txt`) and comment-line structured text (such as `.xml`) are not included; see [the 2.4 README](../README.md#not-included).

Each file has a C2PA Tool style report in `manifests/<name>/manifest_store.json` and `manifests/<name>/detailed.json`, next to the file.
