<img src="hero.svg" width="100%" alt="Andy Li, ML systems and CUDA inference engineer. UBC Computer Science. An animated dot field shows his name, how chonk.cpp runs a 95B MoE model across 24 GB VRAM and host RAM, and its 6-GPU decode ladder.">

I study Computer Science at UBC (BA, expected May 2028) and completed a Fall 2026 co-op at the UBC Faculty of Pharmaceutical Sciences. I build GPU inference systems in C++ and CUDA, write upstream patches for ML and data infrastructure, and ship full-stack web apps.

### Featured: [chonk.cpp](https://github.com/V3sr/chonk.cpp)

CUDA extensions for `llama.cpp` that run oversized sparse Mixture-of-Experts models on a single GPU (`388` stars, `34` forks, `15` releases, `6,283` GitHub release downloads including `4,556` binaries, `#1` on Show HN / `#2` HN, [Discussion #18](https://github.com/V3sr/chonk.cpp/discussions/18)).

- **Architecture:** Keeps hot MoE experts cached in GPU VRAM, spills cold experts to host RAM (`64 GB+` recommended), and overlaps async PCIe prefetch and selective prefill streaming with compute.
- **Measurements:** On `v2.0.0` (build `2f2ac13`), a single RTX 5090 reached `733.52` tok/s across 32 short concurrent requests (`443.76` on RTX 4090, `431.81` on RTX 3090; `189/189` finished) and `623.40` tok/s warm single-user decode (`218.53` cold), with `8/8` graded coding agents passing `2.33x` faster in parallel (`6.9 s` vs `16.2 s`). Across six NVIDIA GPUs (`12 GB` to `48 GB`) on separate `v1.1` Linux cloud receipts, diverse 4K decode scaled from `18.27` tok/s (RTX 3060) to `108.21` tok/s (RTX 3090) and `132.06` tok/s (RTX A6000), reaching `150.74` tok/s on repeated 4K (RTX 4090) and `171.36` tok/s on warm code (RTX 5090). [Case study](https://v3sr.ca/work/chonk-cpp/) · [Benchmark receipts](https://github.com/V3sr/chonk.cpp/tree/v1.2.0/docs/receipts).
- **Release and adoption:** Across `13` public Hugging Face GGUF repos at [huggingface.co/V3sr](https://huggingface.co/V3sr) (`NemoChonk-Nano-95B-A7B`, `Hy4.1-flash`, `GLM-5.4`, `Qwen4-35B-A3B`, `Ornith-1.5-35B-A3B`, `Qwen4-35B-A3B-Nested`, `Ling-3.3-flash`, `NemoChonk-Flash-422B-A24B`, `Nemotron-Labs-Cascade-3-30B-A3B`, `GLM-4.7-Flash`, `Ling-3.3-flash-dspark`, `GLM-5.4-DFlash2`, and `DeepSeek-V4.1-Flash-1214`), GGUF packs reached `211,942` file downloads (`151,469` on `NemoChonk-Nano-95B-A7B-chonk-GGUF` and `23,941` on `Hy4.1-flash-chonk-GGUF`) as of Dec 29. [`v2.6.0`](https://github.com/V3sr/chonk.cpp/releases/tag/v2.6.0) is live (fixes the `chonk run nemochonk` startup crash from `v2.5.0`/`v2.5.1`, adds `chonk run deepseek41`, and adds opt-in NVMe prefill reuse), alongside `4` merged external community PRs (`thereisnotime`, `lesterppo`) and rebased mixed-quant prefill streaming credited to `chadstthomas-svg`.

### Featured: [llama.rattle](https://github.com/V3sr/llama.rattle) (`v0.2.0`)

Local GGUF inference engine for x86-64 Linux and WSL2 built in Anthropic's [Rattle](https://github.com/anthropics/rattle) (CPU inference and GPU host code) with CUDA C++ only for GPU kernels (`NVIDIA driver 550+`, PTX 8.4, no toolkit required). Includes OpenAI endpoints, Anthropic `/v1/messages`, `/metrics`, `-np` parallel slots, and a built-in chat UI.

- **RTX 3090 speed (`v0.2.0`, Muse 30B, median of 3):** `375.45` vs `116.22` tok/s for `llama.cpp` (`3.23x`, DFlash-2 on both; `llama.rattle` adds a draft tree); `52.25` vs `48.29` tok/s (`1.08x`) without a draft on the same prompt.
- **Exact proof boundary:** Both CPU binaries (AVX2 and AVX-512 VNNI) are proved memory safe down to the x86-64 bytes including SIMD (`0` FFI, no `unsafe`, `0` foreign axioms). GPU host code (`llama-rattle-gpu`) is proved conditional on `35` foreign axioms over `35` symbols (`34` CUDA Driver API symbols and `memmove`). Unproved: shell launcher, GPU executable, and `81` CUDA PTX 8.4 kernels. Neither proof rules out wrong answers or panics.

### Upstream open source

- **Merged (3):** [scipy/scipy#27108](https://github.com/scipy/scipy/pull/27108) (C++ removal of `O(n_col)` dense minor-axis scratch allocation in `csr_binop_csr_general`, merged Dec 26, 2026), [nats-io/nats-server#9021](https://github.com/nats-io/nats-server/pull/9021) (Go leafnode subject copy on cache insert in `canSubscribeInternal` to prevent buffer aliasing, merged Dec 22, 2026), and [juicedata/juicefs#8005](https://github.com/juicedata/juicefs/pull/8005) (Go VFS flush retry in `sliceWriter.prepareID`, merged Dec 15, 2026).
- **Open in ML and systems:** [apache/datafusion#28219](https://github.com/apache/datafusion/pull/28219) (reviewer LGTM, releases input before finalization and drops reservations on output or error in ungrouped `AggregateStream`), [ggml-org/llama.cpp#35101](https://github.com/ggml-org/llama.cpp/pull/35101) (CUDA 4-head lightning indexer key precision), [pytorch/pytorch#209216](https://github.com/pytorch/pytorch/pull/209216) (TorchInductor LPMF scheduler `O(N^2)` to `O((N + B) log N)`), and [vllm-project/vllm#73446](https://github.com/vllm-project/vllm/pull/73446) / [#73449](https://github.com/vllm-project/vllm/pull/73449) (V1 scheduler and repetition-check performance).

### Web systems and tools

- [Curriculum Explorer](https://github.com/V3sr/curriculum-explorer-public) (co-op, AWS dark production pending faculty review): Sole developer on UBC Pharmacy's curriculum mapping platform (86 FastAPI routes, 63 PostgreSQL + pgvector tables, React frontend). The public repository is a sanitized snapshot with demo data. [Case study](https://v3sr.ca/work/curriculum-explorer/).
- [Looseword](https://v3sr.ca/work/looseword/) (live): Campus platform on Next.js, PostgreSQL (52 tables behind `SECURITY DEFINER`), and fail-closed moderation. 5,003 site page views in 30 days on Vercel and 74,900+ Instagram views separately.
- [canvas-feedback-import](https://github.com/V3sr/canvas-feedback-import) and [AccessiNote](https://github.com/V3sr/AccessiNote): Chrome extension for conflict-safe Canvas CSV grade imports with preview and undo, and a local FastAPI lecture accessibility tool using faster-whisper and RapidOCR.
- [Temivor](https://v3sr.ca/work/temivor/) (unreleased prototype): Android and browser automation prototype cutting median browser runtime by 39.8% to 73.0% across 150 mock trials.

Running large MoEs on-prem, building AI workstations, or looking for Day-0 consumer-GPU bring-up? Reach out at [andy@v3sr.ca](mailto:andy@v3sr.ca).

[v3sr.ca](https://v3sr.ca) | [LinkedIn](https://www.linkedin.com/in/andy-li-50b944305/) | [Hugging Face](https://huggingface.co/V3sr) | [andy@v3sr.ca](mailto:andy@v3sr.ca)
