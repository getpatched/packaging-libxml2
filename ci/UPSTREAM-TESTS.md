# libxml2 upstream tests

Each target pins the official GNOME libxml2 source archive matching the
packaged upstream version: 2.9.10 for Focal and 2.9.14 for Bookworm and
Trixie. Trixie's distro version contains `really2.9.14`. CI restores only
the archive's `test`, `result` and `xstc` data directories; it preserves
the patched runtime source and existing build configuration.

CI also pins the official W3C XML conformance archive referenced by
upstream, `xmlts20080827.tar.gz`. Its `xmlconf` directory is extracted into
the build directory where `runxmlconf` expects it. Without that corpus,
the upstream program can report zero tests while returning success.

Every archive has an exact byte count and SHA-256 in `test-assets.json`.
Shared tooling verifies downloads before mounting them read-only in the
offline build container. Extraction happens inside that container.

After native package construction, CI runs the complete upstream `make
check` target in `builddir/main`, retaining the distro's enabled features.
This includes the core regression, recursion, API, character, dictionary
and XML conformance programs, plus Python and fuzz checks where the
packaged version and build configuration enable them. Any command error
or timeout fails the suite. CI requires the W3C manifest, rejects reported
zero-test runner totals, and reruns the regression, recursion and XML
conformance executables with separate nonzero-total assertions.

The separate `runsuite` executable is also required. CI restores the
NIST 2004 and Sun/Microsoft 2002 corpora using the two official W3C
archives referenced in upstream's `xstc/Makefile.am`. Their original
metadata and test files are retained, with the directory layout expected
by upstream. The runner exercises the bundled XSD and two RelaxNG suites
as well as all three external schema corpora. All six suite counts must
be nonzero, and the runner must return success. No failing tests are
excluded or assigned replacement expected results.

Native test counts remain in the job log. The shared JUnit entry records
the suite command, rather than claiming one entry per upstream assertion.
Hosted validation on all three declared targets is still required.
