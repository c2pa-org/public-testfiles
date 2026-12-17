# Test vectors

Test vectors from the C2PA conformance program, copied from [`asset-rubrics/test`](https://github.com/c2pa-org/conformance/tree/main/asset-rubrics/test) in the conformance repository. Their names gain the `good-` or `bad-` prefix used across this repository; otherwise they are unchanged.

| Folder | Contents |
| ------ | -------- |
| [2.4/text](2.4/text/README.md) | Signed HTML, unstructured text and structured text assets for Spec 2.4 (§A.7, §A.8, §A.9), broken variants, their crJSON and `cases.json` |
| `rubrics/` | crJSON with the expected conformance (`.conformance.json`) and signals (`.signals.json`) rubric results. These come from real products and have no asset beside them. |
| [rubrics/zip](rubrics/zip/README.md) | crJSON for ZIP-based documents (DOCX, PPSX, ODT) |
| `rubrics/unit/` | Positive (`-pos`) and negative (`-neg`) fixtures for single rubric checks, unchanged |

Good and bad follow each crJSON: a file is bad when its active manifest has a failure other than a trust failure, or when no manifest could be located.

The crJSON here is the conformance repository's own, as its tools produced it; it is not regenerated in this repository, so its `jsonGenerator` versions differ from the crJSON in `General/`. Report problems with these files to the [conformance repository](https://github.com/c2pa-org/conformance), and copy the corrected files here once they are fixed there.
