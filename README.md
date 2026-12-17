# C2PA public test files

This repository holds test files for C2PA validator and generator implementations. Wherever possible it includes both good files (positive test cases) and bad files (negative test cases), each with the crJSON a validator produced for it, so that every file is a test with a known expected result.

## Layout

Files are organised as `/GROUP/VERSION/TYPE/`, where TYPE is the media type folder, such as `image/jpeg`.

| Group | What goes in it | crJSON |
| ----- | --------------- | ------ |
| [TestVectors](TestVectors/README.md) | Test vectors from the C2PA conformance program | Required |
| [General](General/) | Files for specification versions up to 2.5, from products on the conformant list | Required |
| Experimental | New formats being added, for example a MIDI 2.0 file. Any new format added to the specification should have an example here within 30 days. | Required |
| [Signals](Signals/README.md) | Test files for the Signal Rubrics | Required, plus `.signals.json` and `.conformance.json` |
| [Examples](Examples/README.md) | Files from companies that have passed conformance, to show examples in the wild, under `Examples/<Company>/` | Not required |

Experimental has no files yet.

## Naming

Every test file name starts with `good-` or `bad-`, followed by `[supplier]-[YYYYMMDD]-[description].[extension]`. Its crJSON has the same name with `.crjson.json` in place of the extension:

```
good-acme-20260101-man_walking.jpg
good-acme-20260101-man_walking.crjson.json
```

- A **good** file passes the well-formed and valid checks. Trust checks may fail, because good files can be signed with a test certificate (`signingCredential.untrusted`).
- A **bad** file is expected to fail at least one well-formed or valid check, and its crJSON records which.

Some older files keep their original description in place of the supplier and date, after the `good-` or `bad-` prefix. A `manifests/` folder beside some files holds earlier manifest dumps, named the same way. An external manifest (`.c2pa`) has the same name as its asset.

## crJSON

Each `.crjson.json` file follows the [crJSON format](https://spec.c2pa.org/specifications/specifications/2.4/crJSON/crjson-format.html). `jsonGenerator` names the tool and version that produced it, and `validationTime` changes on every run, so compare results without it. Where a validator could not read a manifest store at all, the crJSON has an empty `manifests` array, and `extras:readerError` (or `extras:validationResults`) records why.

Test sets that come with expected rubric results use the layout of the [conformance repository](https://github.com/c2pa-org/conformance): `X.<ext>`, `X.crjson.json`, `X.conformance.json` and `X.signals.json`.

## Contributing

Changes are approved by the C2PA Technical Working Group with two approvals. Add a README to each new folder saying how its files were made and anything unusual about them. Files are byte-exact: `.gitattributes` stops git from converting line endings, so do not re-save them in an editor.

## Compatibility

All good test files are believed to be produced in accordance with requirements in the indicated version of the C2PA specification, and to be compatible with validators compliant with that version. In most cases, validators compliant with later versions of the specification should also accept these files; any exceptions are described in the associated README.

## License

[This repository is licensed](LICENSE) under the terms of the [Creative Commons CC BY-SA license](https://creativecommons.org/licenses/by-sa/4.0/), which enables you to distribute, remix, adapt, and build upon the material in any medium or format, so long as attribution is given to the creator.
