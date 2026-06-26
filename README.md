# Repro: source directory in an external repo no longer allowed to cross a package boundary (9.1.1 → 9.2.0rc1)

## Layout
- `vendored/` — a separate Bazel module (consumed as an external repo by `main/`)
  - `data/` — a source directory consumed directly via `srcs = ["data"]`
  - `data/sub/BUILD.bazel` — makes `data/sub` a package, i.e. `data` crosses a package boundary
  - `BUILD.bazel` — a `genrule` whose `srcs` is the `data` source directory
- `main/` — root module that pulls in `vendored` via `local_path_override`

## Steps
```sh
cd main
USE_BAZEL_VERSION=9.1.1     bazel build @vendored//:srcs   # PASS
USE_BAZEL_VERSION=9.2.0rc1  bazel build @vendored//:srcs   # FAIL
```

## Expected (9.1.1) vs actual (9.2.0rc1)
9.1.1 builds successfully. 9.2.0rc1 fails with:
```
ERROR: .../external/vendored+/BUILD.bazel:1:8: Executing genrule @@vendored+//:srcs failed:
  error traversing directory '@@vendored+//:data':
  Directory artifact data crosses package boundary into package rooted at data/sub
```

## Notes
- The directory must live in an **external repository** for the difference to appear.
  The identical layout entirely inside the main repo fails on BOTH 9.1.1 and 9.2.0rc1.
- Workaround that restores 9.1.1 behaviour on 9.2.0rc1 (disables source-directory tracking globally):
  ```sh
  bazel --host_jvm_args=-DBAZEL_TRACK_SOURCE_DIRECTORIES=0 build @vendored//:srcs
  ```
- Suspected cause: bazelbuild/bazel commit 6ab54da ("[9.2.0] Fix repo collisions when
  checking package traversals of source dirs", PR #29692 / backport #29998, fixes #29688).
  It makes the package-boundary lookup repo-aware; previously the lookup always resolved
  against the MAIN repo, so a sub-package *inside an external repo* was never detected.
