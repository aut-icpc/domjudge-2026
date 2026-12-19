# ACPC 2026 fork

The ACPC branch is `acpc-2026`. The published release is
[`9.0.3-acpc.1`](https://github.com/aut-icpc/domjudge-2026/tree/9.0.3-acpc.1)
on DOMjudge 9.0.3. The [build](https://github.com/aut-icpc/domjudge-2026/actions/runs/50389150596)
published the DOMserver and judgehost images. The earlier `.0` run stopped during validation.
A release does not update the VMs. Follow the
[deployment guide](https://github.com/aut-icpc/acpc-infra/blob/main/docs/domjudge.md)
and [rehearsal checklist](https://github.com/aut-icpc/acpc-infra/blob/main/docs/readiness.md).

## Changes relative to upstream

- The [tag workflow](.github/workflows/acpc-images.yml) builds both images using pinned
  packaging scripts and checks the World Finals 2026 compiler environment. The judge chroot
  uses the selected Ubuntu snapshot, OpenJDK 21, Kotlin 1.9.24 and PyPy 7.3.18 for Python 3.11.
- The [chroot builder](misc-tools/dj_make_chroot.in) installs GCC 14 alongside GCC 13.
  [C](sql/files/defaultdata/c/run) and [C++](sql/files/defaultdata/cpp/run) explicitly select
  GCC 14 with GNU C23 and GNU C++23, following the contestant image scripts. The workflow
  checks that the precompiled C++ header is selected and the resulting program runs.
- The [language fixture](webapp/src/DataFixtures/DefaultData/LanguageFixture.php) enables
  Kotlin submissions with main-class detection. Check existing database language settings
  and active compile scripts after every upgrade. Loading a new image preserves existing data.
- The [team page](webapp/src/Controller/Team/MiscController.php) refreshes every ten seconds.
  This adds requests to the server. Measure them with normal scoreboard and submission traffic.

Worker count, parallel judging, scoring, xheaders, printing, TLS and monitoring are managed in
the infrastructure checkout. The intended configuration is three workers per judgehost,
nine total, with parallel judging on. Confirm the live configuration on campus.

## December 19 campus corrections

The campus test fleet runs the pinned `9.0.3-acpc.1` images with release-scoped infrastructure
corrections. Those apply the current team refresh and submission-detail controllers and relocate
the same PyPy build to a path mounted during judging. The branch contains the corresponding
source fixes. Verify the five live languages, authenticated team refresh and submission detail
access before removing the overrides for a later release.

## Publishing a later release

Merge the selected upstream stable tag, review the diff against it and check the compiler
scripts and local changes. Use a fresh tag of the form `VERSION-acpc.N` on this branch.
The tag triggers publication to GHCR and Docker Hub. Wait for a successful build, verify
both Docker Hub digests and update the version, tag and digests together in infrastructure.
Set the matching `submit_tag` in the image checkout and run `ansible/tools/check-submit.sh`.
Rehearse the database change, upgrade and rollback before using the release for a contest.
