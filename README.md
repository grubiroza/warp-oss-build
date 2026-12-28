# warp-oss-build

Personal recipe that builds the open source [Warp](https://github.com/warpdotdev/warp) terminal (`warp-oss`) for Windows x64 on a GitHub-hosted runner, optionally with small local patches.

Not affiliated with or endorsed by Warp. No binaries are published here: build artifacts are for personal testing and expire after a few days.

- `.github/workflows/build.yml` – manual runs only. `check` compiles without producing a program, `test` runs the tests of the UI framework, `test-app` those of the patched parts of the app, `build` produces the program.
- `patches/*.patch` – applied in name order on top of the pinned Warp commit. Empty means unmodified Warp.
- The Warp commit, Rust version and every download are pinned in the workflow. Updating means changing `WARP_COMMIT` and `WARP_TAG`.

Warp is licensed under AGPL-3.0 (its UI framework under MIT). The recipe and patches here are AGPL-3.0, see `LICENSE`.
