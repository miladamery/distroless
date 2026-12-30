# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

"Distroless" container images: an application plus its runtime dependencies and nothing else, with no shell, package manager or docs. Images are assembled layer by layer with Bazel (bzlmod: Bazel version pinned in `.bazelversion`, dependencies in `MODULE.bazel`, `WORKSPACE` is vestigial) straight from Debian 13 "trixie" `.deb` packages rather than from a Debian base image. Node.js is the exception and comes from upstream tarballs. Every commit to `main` is built and published to `gcr.io/distroless` by Cloud Build (`.cloudbuild/`).

## Commands

Run from the repo root. `./knife` and the other scripts are bash, and the CI workflows run on Ubuntu runners.

### Build

- `bazel build //...` builds everything not tagged `manual`.
- One image: `bazel build //base:base_root_amd64_debian13`.
- Every published image, as CI builds them: `bazel build //:sign_and_push $(bazel query 'kind(oci_image, deps(//:sign_and_push))')`.

### Test

- `./knife test` runs the unit tests plus every target tagged with the host architecture (`amd64` on x86-64), which is how the image tests get selected. Plain `bazel test //...` skips all image tests because they are tagged `manual`.
- One image test: `bazel test //static:static_amd64_debian13_test` (naming a `manual` target explicitly runs it).
- Unit tests only: `bazel test //... --build_tests_only`.
- `bazel test //python3:check_ldconfig_tests` checks that the committed ldconfig caches are current.
- `./examples/test.sh` builds and runs each `examples/*/Dockerfile` with Docker (skips `examples/cc`).

Image tests are `container_structure_test` rules driven by the YAML files in each package's `testdata/`. They start containers, so they need a Docker daemon (`.bazelrc` forwards `DOCKER_HOST`); CI runs only the ones tagged `amd64`.

### Lint and lockfiles

- `./knife lint --check` runs buildifier (CI pins 3.2.0: `go install github.com/bazelbuild/buildtools/buildifier@3.2.0`); `./knife lint` fixes in place. `.pre-commit-config.yaml` adds buildifier-lint, prettier and a commitizen commit-msg hook. `CONTRIBUTING.md` also asks for `pylint --disable=R,C` on Python files.
- `bazel mod deps --lockfile_mode=update` after any change that adds or removes external repositories (`MODULE.bazel`, lock files, inputs to the module extensions). CI builds with `--lockfile_mode=error`, so a stale `MODULE.bazel.lock` fails it.

### Load an image into local Docker

Image targets only produce an OCI layout directory. Loading one requires an `oci_load` rule that you then `bazel run`; add one (for example in the root `BUILD`):

```starlark
load("@rules_oci//oci:defs.bzl", "oci_load")

oci_load(
    name = "local_build",
    image = "//base:base_root_amd64_debian13",
    repo_tags = ["distroless/base:local"],
)
```

| Run                                                | Tag loaded into Docker                         |
| -------------------------------------------------- | ---------------------------------------------- |
| `bazel run //examples/go:tarball`                  | `distroless/examples/go:latest`                |
| `bazel run //examples/python3:tarball_debian13`    | `distroless/examples/py:latest`                |
| `bazel run //python3:load_python3_root_amd64_debian13` | `bazel/python3:python3_root_amd64_debian13` |

### Dependency maintenance (`./knife`)

`knife` needs `bazel`, `jq` and `curl` on `PATH` (`node` and `gpg` for the node commands). The workflows under `.github/workflows/update-*.y*ml` run these commands daily and open PRs, so version bumps are normally automatic.

- `./knife lock` regenerates every `private/repos/deb/*.lock.json` from its `.yaml` manifest (snapshot repos first, then the others). A single repo: `bazel run @trixie//:lock`.
- `./knife update-snapshots` moves the `snapshot.debian.org` timestamps in the manifests forward (never back); follow it with `./knife lock`.
- `./knife deb-versions [-a arch] [-p package] [-c codename]` prints locked package versions as JSON.
- `./knife update-node-archives` and `./knife update-node-keys` regenerate the Node.js archive list and the keyring used to verify it.

### Release and image diffing (maintainer tooling)

- `bazelisk run :sign_and_push --config=release -- --keyless <service-account>` publishes. `--config=release` is what substitutes `{REGISTRY}`, `{PROJECT_ID}` and `{COMMIT_SHA}` (from `private/stamp.bash`); without it the binary stops on "unstamped placeholder".
- `bazel build :sign_and_push.query` writes `bazel-bin/sign_and_push_query`, one `repository image-label` line per published tag. The Config Check PR bot diffs this file against `main`.
- `bazel run //private/tools/diff:diff -- --only //<label>` reproduces the Image Check PR comment. It compares a freshly built image against `gcr.io/distroless` with `diffoci` and needs `crane`, `diffoci`, `mkcert` and `zot` on `PATH`.

## Architecture

### Layer stack

Each image is an `oci_image` (from `rules_oci`) whose `base` is its parent, plus a few more tar layers:

```
static ──► base_nossl ──► java_base ──► java17 | java21 | java25
  │
  └────► base ──► cc ──┬──► nodejs22 | nodejs24 | nodejs26
                       └──► python3
```

Every image exists as `root` and `nonroot` (uid 65532) variants, each with a `_debug` sibling that adds busybox under `/busybox` (`experimental/busybox`) with entrypoint `/busybox/sh`. Shared filesystem content (`/tmp`, `/etc/passwd`, `/etc/group`, home directories, `/etc/os-release`, `C.utf8` locale, CA bundle) lives in `common/`; the Java keystore is derived from the CA bundle.

### Target naming

- Single-arch image: `//<dir>:<image>[_debug]_<user>_<arch>_<distro>`, for example `//cc:cc_debug_nonroot_arm64_debian13`.
- Multi-arch index (`oci_image_index`): drop `_<arch>`, for example `//cc:cc_debug_nonroot_debian13`.
- Structure test: append `_test`.
- Published tags: `gcr.io/distroless/<image>[-debian13]:<latest|nonroot|debug|debug-nonroot>[-<arch>]`, plus `{COMMIT_SHA}` tags. All of them are derived in the root `BUILD` (`VARIANTS`, `ALL`).

### How an image directory is laid out

Each of `static/`, `base/`, `cc/`, `java/`, `nodejs/` and `python3/` is the same three files, expanded with list comprehensions instead of hand-written targets:

- `config.bzl` declares distros, per-distro architectures and the `.deb` package list per image (the *what*).
- `<image>.bzl` holds macros that declare images, indexes and structure tests for every user × debug × arch (the *how*). The axes `DEBUG_MODE` and `USERS` come from `common/variables.bzl`.
- `BUILD` iterates the config and calls the macros.

The root `BUILD` reads the same `config.bzl` files, so a distro, architecture or runtime version added to a config produces its targets and published tags automatically.

### Debian packages as layers

- `private/repos/deb/` holds four manifests with lock files: `trixie` (static, base, cc and node dependencies), `trixie_java`, `trixie_python` and `trixie_adoptium` (the only non-Debian source). `deb.MODULE.bazel` passes each one through `rules_distroless`'s `apt.install` with `resolve_transitive = False`, which generates `@<repo>//<pkg>/<debian-arch>` targets from the lock. A package has to be listed in a manifest and locked before an image can use it, and the runtime libraries an image needs must be listed explicitly.
- Images reference packages through `deb.package(arch, distro, pkg, repo_suffix)` and friends in `private/util/deb.bzl`, which translates distro names to Debian codenames and architecture names to Debian ones (`arm` to `armhf`, `ppc64le` to `ppc64el`). The fourth argument selects the non-default repo (`"java"`, `"python"`, `"adoptium"`).
- A package target (template in `private/repos/deb/package.BUILD.tmpl`) is a tar with the file tree plus `/var/lib/dpkg/status.d/<pkg>` metadata, the layout that CVE scanners rely on (see `PACKAGE_METADATA.md`), and an SPDX document.

### SBOM plumbing

Every layer is expected to export an SPDX document in an output group named `spdx`. `image_aspect` (`private/pkg/oci_image_spdx.bzl`) gathers those documents through each image's `base` and `tars` and produces one SBOM per image, which `//:sign_and_push` attaches with `cosign attest --type spdx`. The aspect does not complain when a layer lacks the group, so such a layer is silently absent from the SBOM. Build derived Debian layers with `deb_derived_package` and other content with `package_spdx` plus `merge_providers`.

### Publishing

`//:sign_and_push` (macro in `private/oci/sign_and_push.bzl`, binary in `sign_and_push.go`) pushes each image by digest with `crane`, verifies existing keyless signatures with `cosign`, attests and signs only images that are not already signed, then applies all tags. An unchanged image is therefore pushed as the same digest without being signed again. `//:attach_lifecycle_tags` (`private/tools/lifecycle/`) tags older untagged images in the registry as `update-available-<sha256>`.

### Build-time checks

- `.bazelrc` attaches the aspect `//private/util:validate_usr_symlinks.bzl` to every build. It validates the merged-usr symlink convention across every `tars` input of every `oci_image`.
- Build tar layers with the `tar` wrapper in `private/util/tar.bzl`: with `mtree` it uses `aspect_bazel_lib`'s tar for exact owner, mode and timestamps, otherwise `rules_pkg`'s `pkg_tar`.

### Generated and coupled files

Changing one of these means the others have to move too:

- A change to the lock files also changes the golden SBOMs in `private/pkg/test/oci_image/` (regenerate with `bazel run @//private/pkg/test/oci_image:test_sboms`), the committed `python3/ldconfig/ld.so.cache.<arch>` files (regenerate with `bazel run //python3:update_ldconfig`, which runs `ldconfig` inside the built image and needs Docker, plus QEMU for foreign architectures), and the exact version strings in `java/testdata/`.
- `private/extensions/node.bzl` and the version assertions in `nodejs/testdata/` are both written by `./knife update-node-archives`; do not hand-edit them.
- `BLOCKED_CA_CERTIFICATES` in `common/BUILD.bazel` and `blockedSPKIs` in `common/cacerts_test.go` must stay in sync.
- Adding a runtime version means editing several hard-coded lists. Java: `ADOPTIUM_DEB_PER_DISTRO` (`java/BUILD`), `JAVA_MAJOR_VERSIONS` (`java/config.bzl`), `trixie_adoptium.yaml`, `java/jre_ver.bzl` (fails analysis on unknown majors), `knife.d/update_java_versions.sh`, and new YAMLs in `java/testdata`. Node: `nodejs/config.bzl`, the `use_repo(node, …)` list in `MODULE.bazel`, and the major-version literal in `knife`.
- `downloader.cfg` holds Bazel downloader rewrites (URL to mirror); `.bazelrc` enables 20 download retries and a doubled HTTP timeout because `snapshot.debian.org` is unreliable. Put machine-local flags in the git-ignored `.bazelrc.user`, which `.bazelrc` imports last.

### Stale documentation

`CONTRIBUTING.md` refers to `//base:static_root_amd64_debian17`. No such target exists; the equivalent today is `//static:static_root_amd64_debian13`.
