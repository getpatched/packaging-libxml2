# GetPatched recipe: libxml2

GetPatched maintains selected, tested security backports for package versions whose normal public support has ended. This repository contains the recipe and evidence inputs; it does not vendor a duplicate upstream source tree.

## Candidate targets

| Target ID | Pinned source | GetPatched version | CVE | State |
|---|---|---|---|---|
| `ubuntu-focal-amd64` | `2.9.10+dfsg-5ubuntu0.20.04.10` | `2.9.10+dfsg-5ubuntu0.20.04.10+getpatched1` | CVE-2025-49794, CVE-2025-49796 | Sponsor-first binary. [Matching source is public](https://github.com/getpatched/packaging-libxml2/releases/tag/getpatched-source/ubuntu-focal-amd64/2.9.10%2Bdfsg-5ubuntu0.20.04.10%2Bgetpatched1). |
| `debian-bookworm-amd64` | `2.9.14+dfsg-1.3~deb12u6` | `2.9.14+dfsg-1.3~deb12u6+getpatched1` | CVE-2026-6653 | Policy-matched hosted verification passed in [run 41575270372](https://github.com/getpatched/platform/actions/runs/41575270372) |
| `debian-trixie-amd64` | `2.12.7+dfsg+really2.9.14-2.1+deb13u3` | `2.12.7+dfsg+really2.9.14-2.1+deb13u3+getpatched1` | CVE-2026-6653 | Policy-matched hosted verification passed in [run 41575930432](https://github.com/getpatched/platform/actions/runs/41575930432) |

The Debian targets are free and public-after-checks; no sponsor delay applies. Both hosted runs built the exact pinned source, reproduced the use-after-free on the installed baseline, passed the patched installed regression and `xmllint` consumer check, cleared CVE-2026-6653 in the candidate-only package-aware scan, and passed isolated signed APT-client verification. Raw Trivy 0.70 still reports CVE-2026-6653 on the candidate packages because its Debian records do not contain a GetPatched fixed version; that result is retained and is not called clean. Recipe changes are tracked in source PR [#10](https://github.com/getpatched/packaging-libxml2/pull/10). The Debian candidates in this table remain unpublished. The current Platform release matrix excludes both Debian targets.

## Recipe structure and target support

package-manifest.json is the package index. Each target file holds its exact base, source publication, pinned .dsc and source archives, supported source versions, package version, binary names, patch IDs, and changelog entry. The platform repository's packages.json separately pins the target's build image, snapshot repositories, runner, scan ecosystem, release policy, and whether repository publication is supported.

A target ID names a distribution, release codename, and architecture, such as ubuntu-focal-amd64 or debian-bookworm-arm64. Add another target as a separate file under targets/<distribution>/<codename>-<architecture>.json, then add its independent platform profile and package policy. Package CI tests amd64 user-space behavior inside Linux containers using the runner's host kernel. No specific kernel version is configured. The Debian Bookworm and Trixie amd64 targets passed hosted exact-source builds, installed regressions, before/after scans, consumer checks, and signed temporary APT client tests. Debian package publication is disabled; arm64 is not claimed.

The fetched source is the distribution's complete source package, including distro-specific packaging and existing patches. An upstream Git submodule alone would omit that state. Source files are pinned by URL, size, and SHA-256. For the Debian targets, signed Sources indexes authenticate the descriptor and source archive hashes; the individual .dsc uploader signatures have not been separately verified. The Ubuntu Focal descriptor has the existing limitation recorded in its target file.

## Patch and version policy

patches/metadata.json records each patch's purpose, checksum, upstream provenance, CVEs, regression tests, and appliesTo targets. An applicability entry may pin one exact source version or express inclusive/exclusive Debian-version bounds. The target's supportedSourceVersions remains an explicit allowlist: a version inside a patch range is not enough to build unless the target lists it and the build and regressions pass. Current patches are pinned to the exact version above.

The output version retains the full distribution source version and appends +getpatchedN. A new patch release from the same target base advances that target's serial; a changed distro source version gets its own reviewed target pin and release policy.

CVE-2025-49794-49796.patch adapts GNOME's Schematron lifetime and node-type checks for the pinned Focal source. It addresses CVE-2025-49794 and CVE-2025-49796, from upstream commit 81cef8c5 (https://gitlab.gnome.org/GNOME/libxml2/-/commit/81cef8c5b5aec2acdf5707e57a6db0c8d1d0abca). The pinned fixtures exercise both cases under Valgrind against the vulnerable baseline and installed patched package, followed by an xmllint consumer check.

CVE-2026-6653-debian.patch backports the parser EOF ownership and stop-loop changes needed by the pinned Bookworm and Trixie parser sources. The regression inputs include Launchpad's public XML fixture and the checked-in Chromium-derived fuzz harness. Policy-matched hosted Bookworm [run 41575270372](https://github.com/getpatched/platform/actions/runs/41575270372) and Trixie [run 41575930432](https://github.com/getpatched/platform/actions/runs/41575930432) both reproduced the use-after-free with the exact installed baseline and passed the candidate regression. Candidate-only package-aware scans cleared CVE-2026-6653 while preserving the unrelated Expat finding; signed temporary APT client checks passed. Both reports set `candidateVerified: true` and `releaseEligible: false` because production publication is disabled. Raw Trivy 0.70 still reports CVE-2026-6653 on the candidate packages because its Debian records do not define a GetPatched fixed version; the retained output is not described as clean. The platform catalogue change is in unmerged feature PR [#109](https://github.com/getpatched/platform/pull/109). No production release or publication has occurred.

## Sponsorship and licensing

Every active individual GitHub Sponsors tier grants access to official early-channel binaries for the Focal sponsor-first target; there is no tier allowlist or minimum amount. The Debian candidates have no sponsor delay and are intended to be public after their checks pass. A one-time sponsorship qualifies only while GitHub reports it active. Organization sponsorships are not yet supported because the service cannot securely map one to a specific GitHub user; organization membership alone never grants access. Access ends when GitHub reports the sponsorship inactive. Early binaries may be used privately and commercially, but may not be redistributed, sublicensed, mirrored, or shared before public release. Preserve the applicable Ubuntu or Debian source copyright file from `LICENSES/SOURCE-COPYRIGHTS.md` together with the upstream component licenses.

GetPatched-authored recipes, patches, tests, and documentation are MIT-licensed from day one. Anyone may build from public source and redistribute an independent build under MIT and applicable third-party licenses. The MIT file does not replace upstream or distro copyright and licensing obligations in the source or compiled package. Preserve the source notices linked from `LICENSES/SOURCE-COPYRIGHTS.md` and comply with each included component's license. The regression harness retains its Chromium BSD-3-Clause notice; the public PoC fixture is attributed separately and no license is asserted for it.

## Build and verification

Run [Package CI](https://github.com/getpatched/packaging-libxml2/actions/workflows/package-ci.yml) with `drift` off. Select `getpatched/focal` for the maintained Focal recipe, `getpatched/debian-bookworm` for Bookworm, or `getpatched/debian-trixie` for Trixie. The workflow builds the versions in the selected branch's manifest. Use the job for your target and its retained source, toolchain, test, and scan evidence. The Debian branches can contain newer GetPatched versions than the Focal manifest's Debian entries above.

The jobs include configured upstream and installed-package checks, compatibility checks, paired scans, and installation through a temporary signed APT repository. Package CI leaves production unchanged. [Focal evidence](https://github.com/getpatched/packaging-libxml2/actions/runs/48881643035#artifacts) · [Bookworm evidence](https://github.com/getpatched/packaging-libxml2/actions/runs/48882066486#artifacts) · [Trixie evidence](https://github.com/getpatched/packaging-libxml2/actions/runs/48882073135#artifacts)

For Focal, the Platform [operations runbook](https://github.com/getpatched/platform/blob/main/docs/operations-runbook.md#candidate-build-and-release) documents the separate installed baseline and patched regressions and release process. Ubuntu Pro/ESM compatibility remains outside the tested scope. The prior full-source snapshot is available on the [legacy branch](https://github.com/getpatched/packaging-libxml2/tree/legacy).
