# torch_tpu for 64-bit ARM Linux (unofficial build)
A GitHub Actions job that builds Google's [torch_tpu](https://github.com/google-pytorch/torch_tpu) (Apache-2.0) for `aarch64`, Python 3.12, from its public source. Not made or checked by Google. PyPI has only x86 packages so far; the source supports ARM since [180d9d21](https://github.com/google-pytorch/torch_tpu/commit/180d9d21) (2026-12-10).

The package does not contain `libtpu`: on ARM you supply your own `libtpu.so`, or any other library with the same public [PJRT](https://github.com/openxla/xla/tree/main/xla/pjrt/c) interface.

**State:** the job is new and has not finished yet. When it has, the wheel is under Actions, in the artifacts of the last run.

One job may run 6 hours on GitHub, so the build stops in time, keeps what it has in the cache, and starts its next round itself.
