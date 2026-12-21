<img src="hero.svg" width="100%" alt="Andy Li, ML systems and CUDA inference engineer. UBC Computer Science. An animated dot field shows his name, how chonk.cpp runs a 95B MoE model across 24 GB VRAM and host RAM, and its 6-GPU decode ladder.">

I study Computer Science at UBC (BA, expected May 2028) and completed a Fall 2026 co-op at the UBC Faculty of Pharmaceutical Sciences. I build GPU inference systems in C++ and CUDA, write upstream patches for ML and data infrastructure, and ship full-stack web apps.

### Featured: [chonk.cpp](https://github.com/V3sr/chonk.cpp)

CUDA extensions for `llama.cpp` that run oversized sparse Mixture-of-Experts models on a single GPU (`290+` stars, `22` forks, `#1` on Show HN).

- **Architecture:** Keeps hot MoE experts cached in GPU VRAM, spills cold experts to host RAM (`64 GB+` recommended), and overlaps async PCIe prefetch and selective prefill streaming with compute.
- **Measurements:** Across six NVIDIA GPUs (`12 GB` to `48 GB`) on separate `v1.1` Linux cloud receipts, diverse 4K decode scales from `18.27` tok/s on RTX 3060 to `108.21` tok/s on RTX 3090 and `132.06` tok/s on RTX A6000, reaching `150.74` tok/s on repeated 4K prompts (RTX 4090) and `171.36` tok/s on warm code (RTX 5090). Controlled RTX 3090 `v1.1` prefill ran `3.61x to 4.18x` faster than v1, and `Qwen4-35B-A3B` on RTX A4000 reached `133.78` tok/s with 6/6 exact token parity against fitted stock `llama.cpp`. [Case study](https://v3sr.ca/work/chonk-cpp/) · [Benchmark receipts](https://github.com/V3sr/chonk.cpp/tree/v1.2.0/docs/receipts).
- **Release and adoption:** The companion [NemoChonk-Nano-95B-A7B-chonk-GGUF](https://huggingface.co/V3sr/NemoChonk-Nano-95B-A7B-chonk-GGUF) passed `65,900+` Hub downloads as of Dec 21. After merging three external PRs, `v1.2.1` shipped the same day to fix missing Windows OpenSSL DLLs (`#5`), consolidate Linux CI builds (`#3`), and add target temperature controls.

### Upstream open source

- **Merged:** [juicedata/juicefs#8005](https://github.com/juicedata/juicefs/pull/8005) (Go VFS flush retry in `sliceWriter.prepareID`).
- **Approved:** [scipy/scipy#27108](https://github.com/scipy/scipy/pull/27108) (C++ removal of `O(n_col)` dense minor-axis scratch allocation in `csr_binop_csr_general`).
- **Open in ML and systems:** [ggml-org/llama.cpp#35101](https://github.com/ggml-org/llama.cpp/pull/35101) (CUDA 4-head lightning indexer key precision), [pytorch/pytorch#209216](https://github.com/pytorch/pytorch/pull/209216) (TorchInductor LPMF scheduler `O(N^2)` to `O((N + B) log N)`), [vllm-project/vllm#73446](https://github.com/vllm-project/vllm/pull/73446) and [#73449](https://github.com/vllm-project/vllm/pull/73449) (V1 scheduler and repetition-check performance), [scipy/scipy#27253](https://github.com/scipy/scipy/pull/27253) (`?gesvdx` linalg buffer overrun fix), [numpy/numpy#33746](https://github.com/numpy/numpy/pull/33746) (gufunc GIL release threshold), and [apache/datafusion#28219](https://github.com/apache/datafusion/pull/28219) (reviewer LGTM, releases input before finalization and drops reservations on output or error in ungrouped `AggregateStream`).

### Web systems and tools

- [Curriculum Explorer](https://github.com/V3sr/curriculum-explorer-public) (co-op, AWS dark production pending faculty review): Sole developer on UBC Pharmacy's curriculum mapping platform (86 FastAPI routes, 63 PostgreSQL + pgvector tables, React frontend). The public repository is a sanitized snapshot with demo data. [Case study](https://v3sr.ca/work/ubc-rover/).
- [Looseword](https://v3sr.ca/work/looseword/) (live): Campus platform on Next.js, PostgreSQL (52 tables behind `SECURITY DEFINER`), and fail-closed moderation. 5,003 site page views in 30 days on Vercel and 74,900+ Instagram views separately.
- [canvas-feedback-import](https://github.com/V3sr/canvas-feedback-import) and [AccessiNote](https://github.com/V3sr/AccessiNote): Chrome extension for conflict-safe Canvas CSV grade imports with preview and undo, and a local FastAPI lecture accessibility tool using faster-whisper and RapidOCR.
- [Temivor](https://v3sr.ca/work/temivor/) (unreleased prototype): Android and browser automation prototype cutting median browser runtime by 39.8% to 73.0% across 150 mock trials.

Running large MoEs on-prem, building AI workstations, or looking for Day-0 consumer-GPU bring-up? Reach out at [andy@v3sr.ca](mailto:andy@v3sr.ca).

[v3sr.ca](https://v3sr.ca) | [LinkedIn](https://www.linkedin.com/in/andy-li-50b944305/) | [Hugging Face](https://huggingface.co/V3sr) | [andy@v3sr.ca](mailto:andy@v3sr.ca)
