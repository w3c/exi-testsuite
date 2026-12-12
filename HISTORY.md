# History

This repository consolidates test suites developed by the W3C
[EXI Working Group](https://www.w3.org/XML/EXI/): the measurement framework,
the interoperability framework, and the EXI Profile framework, together with
Canonical EXI tests. Canonical EXI material was already present at import and
has been extended since. This file records where the repository came from and
how its contents relate to those sources. It is not a changelog; see `git log`
for changes made after the import.

## Names and groups

The material here comes from a single W3C Working Group whose name changed
during the period the suites cover. It was chartered in 2005 as the Efficient
XML Interchange (EXI) Working Group. In November 2016 the group's name changed
to the Efficient Extensible Interchange (EXI) Working Group. These are the
earlier and later expansions of the same acronym, not two formats or two
working groups: the acronym stayed EXI, while its expansion changed to reflect
that EXI is useful beyond XML, for example for JSON, CSS, and JavaScript. The
shortname `exi` and the group's charter history are continuous. The measurement
(2009), interoperability (2013), and Profile (2014) suites predate the change;
the Canonical EXI work (Recommendation, 2018) was done under the later name. The
June 2015 charter, written before the change, still carries the earlier name.

"Efficient Extensible Interchange" was also the name of a separate W3C group,
the [Efficient Extensible Interchange Community
Group](https://www.w3.org/community/exi-next/) (shortname `exi-next`). A
Community Group differs from a Working Group: it is proposed and run by the
community under the W3C Community and Business Group process rather than
chartered by W3C, W3C membership is not required to join, and its reports are
not W3C Recommendations. This Community Group was launched in July 2018 to
complete the Working Group's EXI4JSON work, and it closed in 2023. It is not a
later name for the Working Group, and nothing in this repository is attributed
to it.

## Source material

The repository combines material from several W3C EXI testing efforts. The
suites share the `framework/` code (package `org.w3c.exi.ttf`), which provides
the measurement, encoding, and decoding drivers they use.

### Naming: `ttfms` and `ttf`

`ttfms` stands for **Testing Task Force Measurement Suite**, the name of the
original W3C EXI Testing Task Force harness. It survives throughout the
repository: `exi-ttfms.zip`, `ttfms-interop-18122013.zip`,
`ttfms-profile-09062014.zip`, the `ttfms` and `ttfms-framework` Ant project
names, and the `japex.exi.ttfms.*` build properties. Source headers under
`framework/src/org/w3c/exi/ttf/` still read "EXI Testing Task Force Measurement
Suite". The `ttf` in the package name `org.w3c.exi.ttf` is the same Testing Task
Force abbreviation.

The interoperability and Profile distributions reuse the `ttfms` prefix even
though they are not measurement suites, so the name marks the shared harness
lineage rather than the contents of each ZIP.

The suites also share the Japex micro-benchmark harness. The measurement
framework came first and was built on Japex; the interoperability and Profile
frameworks inherit it along with the `ttfms` naming, even though Japex was
designed for benchmarking rather than interoperability testing.

### Measurement framework

The property-measurement framework measures compactness and processing
efficiency. An earlier snapshot was published as `exi-ttfms.zip` (16 November
2009); the repository's measurement material has been updated since. In this
repository, its documentation is `README.txt` and `RELEASE_NOTES.txt`; its
configuration is under `config/property/compaction/`,
`config/property/processing/`, `config/testCases/`, and `config/drivers/`, with
application corpora under `data/` and measurement targets in `build.xml`
(`run-compaction*`, `run-processing-*`, and related encoding/decoding targets).

Download:
https://www.w3.org/XML/EXI/framework/exi-ttfms.zip

### Interoperability framework

The interoperability framework was published as
`ttfms-interop-18122013.zip` (18 December 2013). Its documentation is preserved
as `interop-README.txt`; its tests are under `config/testCases-interop/`,
`config/property/interoperability/`, `data/interop/`, and `encodings/`, with
`run-iot-*` targets in `build.xml`.

Download:
https://www.w3.org/XML/EXI/interop-framework/ttfms-interop-18122013.zip

### EXI Profile framework

The Profile framework tests the EXI Profile for limiting usage of dynamic
memory. It was published as `ttfms-profile-09062014.zip` (9 June 2014). Its
documentation is `profile-README.txt` (whose heading still reads "EXI
Interoperability Framework"); its tests are under `config/testCases-profile/`
and `data/interop-profile/`, with `build-profile.xml` as its build entry point.

Download:
https://www.w3.org/XML/EXI/interop-framework/ttfms-profile-09062014.zip

### Canonical EXI

Canonical EXI test data and configuration were present at the import, under
`data/interop-canonical/` and `config/testCases-canonical/`, with
`run-iot-c14n-*` targets in `build.xml`. Additional test cases under
`config/testCases-canonical/` and encoding results under `encodings/canonical/`
were added afterward. Unlike the other suites, Canonical EXI has no separately
published distribution ZIP; its test material lives in this repository.

## Import into git

The repository was initialized in 2017 from a CVS repository that already
contained the measurement, interoperability, Profile, and Canonical EXI
material. The import was selective, and the pre-2017 CVS history is not part of
the git history.

- `496a9c2` - Initial commit (2017-05-02)
- `fa50f13` - selective import from cvs (2017-05-18)
- `3f8d4a0` - importing files (2017-05-18)

## Relationship to the measurement distribution

The 2009 measurement distribution is an earlier snapshot of the measurement
lineage, so the measurement tree here has moved on since. The test case
configuration (`config/testCases/`) and the shared driver configuration were
identical where they overlapped at import; the differences are mostly later
revisions:

- **Framework.** The shared `framework/` code is a later revision than the 2009
  one: it adds `DecodingValidator` and `Result`, drops the
  `org.w3c.exi.ttf.property` package, and updates driver and parameter classes
  for later suites. It matches the 2014 Profile distribution far more closely
  than this snapshot.
- **Candidates.** The 2009 candidate set was reduced: `c`, `efficientxml`,
  `esxml`, `fastinfoset`, `fxdi`, `x694per`, `xals`, and `xebu` were not
  carried over, while the `xml` (JAXP) and `canonicalxml` drivers remained.
- **Configuration.** The compaction and processing driver groups were updated
  to the candidates that remain. The non-Java processing configurations, the
  `roundtrip` configuration, and `config/ttfms/` were not carried over, and the
  restricted FixML case gained `useSchemas=true`.
- **Corpora.** Every corpus file present in both trees was identical at import.
  A few corpora shipped uncompressed by the distribution are stored compressed
  here, and the repository adds corpora from later testing.

## Relationship to the interoperability distribution

The 2013 interoperability distribution is the baseline for comparing the
interoperability portion of this repository. The measurement, Profile, and
Canonical EXI suites are not part of that archive.

Within the interoperability portion, source, test data, configuration, and
framework code are present under the same relative paths. Differences fall into
a few categories:

- **CVS keyword formatting.** Some imported files differ only in `$Id`/`$Date`
  keyword text; for example, dates appear as `YYYY/MM/DD` rather than
  `YYYY-MM-DD`. There is no behavioural change.
- **Substantive updates.** A small number of shared files were updated,
  including the build file, the EXIficient and OpenEXI/Nagasena drivers and
  their libraries, framework support for Canonical EXI (`iot_c14n_encode`,
  `utcTime`), some test configuration, and the top-level README.
- **Repackaging.** The distribution's generated EXI streams are stored as ZIP
  archives (see below). The distribution bundles Japex as `japex/japex.zip`,
  while the repository keeps Japex unpacked under `japex/`; the version may
  differ.

Because the repository continues to evolve, this file does not enumerate every
differing file or give counts. To compare the current interoperability tree with
the 2013 distribution, match files by relative path and compare checksums,
normalizing line endings and CVS keyword text.

## Relationship to the EXI Profile distribution

The 2014 Profile distribution is the source of the Profile material here. The
test case configuration (`config/testCases-profile/`), the test data
(`data/interop-profile/`), `NOTE.txt`, and `build-profile.xml` (identical to
the distribution's `build.xml`) were byte-identical at import.
`profile-README.txt` differed only in the wrapping of its EXIP contact
paragraph, and `w3c-license.html` only in CVS keyword date formatting.

The shared `framework/` code follows the distribution closely: apart from CVS
keyword formatting, the substantive differences are a handful of later updates,
mainly Canonical EXI support (`iot_c14n_encode`, `utcTime`). At import, the
repository added material around the suite rather than changing it, such as the
other suites' driver and property configurations, the `openexi` candidate, and
`encodings/profile/` reports. The distribution's unpacked Profile result trees
under `encodings/Canon/` and `encodings/EXIficient/` were not carried over.

## Generated EXI results

`encodings/` contains EXI streams produced by running candidate implementations
against the test data. These are generated fixtures, not hand-written source:
encoding tests write the bytes, and decoding tests read them back.

The 2013 interoperability distribution published its results as unpacked
directory trees under `encodings/{Canon,EXIficient,OpenEXI}/data/`. The same
runs are preserved in this repository as ZIP archives:

- `encodings/EXIficient/2013-12-05_EXIficient.zip`
- `encodings/OpenEXI/2013-12-04_OpenEXI.zip`
- `encodings/Canon/Canon_10122013.zip`

Unpacked result trees may also be present; they do not necessarily correspond to
these archives.

A few naming inconsistencies are worth knowing about:

- The 2013 archives use `builtInGrammar`; some unpacked trees use
  `builtinGrammar`.
- Result filenames encode test options as `%`-separated fields. The 2013
  archives use seven fields; some unpacked trees use six. The encoded content is
  otherwise the same.
- `encodings/Canon/MANIFEST` does not fully match the unpacked data directory
  beside it.

## Documentation

The interoperability distribution's `README.txt` is preserved as
`interop-README.txt`. `profile-README.txt` documents the Profile framework, and
the root `README.txt` and `RELEASE_NOTES.txt` describe the measurement
framework. The root `README.md` contains current build and run instructions.

The interoperability and Profile READMEs also state that their frameworks are
not meant to validate conformance of EXI implementations; they are intended to
evaluate the clarity of the specifications, though they can also help with
implementation development.

Some of these bundled documents describe earlier requirements. In particular,
statements about Java-only implementations or JDK 1.5 in these READMEs describe
those distributions, not necessarily the current requirements.

## Other material in the repository

In addition to the suites described above, the repository includes, among other
things:

- Real-world XML corpora under `data/`, used as benchmark inputs and grouped by
  source domain; the drivers classify them by application class (`neither`,
  `document`, `schema`, `both`)
- Candidate drivers inherited from the measurement distribution, such as the
  `xml` (JAXP) and `canonicalxml` (Canonical XML) drivers
- Additional build entry points (`build-interop.xml`, `build-package.xml`,
  `build-profile.xml`) and tooling: `runtests.sh`, `bin/net_host.*`,
  `tools/bin/` summary-table scripts, and the corpus scripts under `data/`

The build also contains optional hooks for native (C/C++) candidates. Those
implementations are supplied externally and are not part of the repository's
source.

## Licensing

See `NOTE.txt`. Material under `data/`, `encodings/`, `framework/lib/`, and
`japex/` carries its own license terms.
