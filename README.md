# torch_tpu for 64-bit ARM Linux (unofficial build)
A GitHub Actions job that builds Google's [torch_tpu](https://github.com/google-pytorch/torch_tpu) (Apache-2.0) for `aarch64`, Python 3.12, from its public source. Not made or checked by Google. PyPI has only x86 packages so far; the source supports ARM since [180d9d21](https://github.com/google-pytorch/torch_tpu/commit/180d9d21) (2026-12-10).

The package does not contain `libtpu`: on ARM you supply your own `libtpu.so`, or any other library with the same public [PJRT](https://github.com/openxla/xla/tree/main/xla/pjrt/c) interface.

**State (2026-12-30):** built in the first round, in just under 5 hours: `torch_tpu-0.3.0.dev20261230051616`, Python 3.12, sha256 `ac97c2bf1179378d21e014635bcf1cbbaab5161226b341b6ed4241c318a776dd`. The wheel is in the artifacts of [run 52685126685](https://github.com/Thr45hx/torch_tpu-aarch64/actions/runs/52685126685) until 2027-01-29 (needs a GitHub login). After that, start the job again in your own copy.

**Tested so far:** on a Pixel 11 Pro XL with PyTorch 2.15.0 and [our own library](https://github.com/xThr45hx-npu/pixel-tensor-npu/tree/main/backends/pjrt) in `libtpu`'s place: `torch.compile(backend="tpu")` adds two arrays, exact. Nothing larger, and no other machine yet.

One job may run 6 hours on GitHub, so the build stops in time, keeps what it has in the cache, and starts its next round itself.
