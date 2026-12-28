<p align="center">
  <a href="https://femiadeniran.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/profile-banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/profile-banner-light.svg">
      <img alt="Femi Adeniran — AI Systems Engineer &amp; Founder of OmenWorks" src="assets/profile-banner-dark.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://femiadeniran.com/"><strong>femiadeniran.com</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://omenworks.dev/"><strong>omenworks.dev</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://mostlyquantized.com/"><strong>mostlyquantized.com</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://huggingface.co/OmenWorks"><strong>Hugging Face (OmenWorks)</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/OmenWorks"><strong>@OmenWorks</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://x.com/Phenomenon_One">X</a>
</p>

---

AI systems, GPU inference, quantization, and security engineer. Founder of **[OmenWorks](https://omenworks.dev/)**. I build native C/CUDA/Metal/Vulkan inference runtimes, quantization codecs with Lean 4 invariants, durable agent &amp; computer-use infrastructure, and write hardware-physics essays at **[Mostly Quantized](https://mostlyquantized.com/)**.

### Upstream Open Source (`22` Merged PRs · `12` Codebases, Dec 2026)

| Repository | Merged PR(s) | Scope |
|---|---|---|
| [`lance-format/lance`](https://github.com/lance-format/lance/pull/12808) | `#12808`, `#12807` | Rust F16C SIMD kernels (`f16` dot, cosine, `norm_l2`, `+1,487/-50`); manifest symlink resolution |
| [`datologyai/zephon`](https://github.com/datologyai/zephon/pull/213) | `#213` | Byte-offset indexing for deterministic JSONL foundation-model training shards (`+721/-99`) |
| [`llvm/llvm-project`](https://github.com/llvm/llvm-project/pull/251959) | `#251959` | `[Object]` Validate GPU `OffloadBinary` entry count and alignment |
| [`google/perfetto`](https://github.com/google/perfetto/pull/9681) | `#9681` | `protozero`: fix out-of-bounds read in `TextToProto ErrorReporter::ExtractLine` |
| [`PCRE2Project/pcre2`](https://github.com/PCRE2Project/pcre2/pull/1136) · [`harfbuzz/harfbuzz`](https://github.com/harfbuzz/harfbuzz/pull/6992) | `#1136`, `#6992` | JIT invalid-UTF rejection (`PT_UCNC`/`PT_PXXDIGIT`); `ItemVariationStore` int64 delta clamping |
| [`lz4/lz4`](https://github.com/lz4/lz4/pull/2344) · [`nih-at/libzip`](https://github.com/nih-at/libzip/pull/708) · [`libarchive`](https://github.com/libarchive/libarchive/pull/3947) | `#2295–96`, `#2344–45`, `#707–710`, `#3947` | 32-bit pointer wraparound, stream/HC dict guards, OOB reads, Huffman bounds &amp; OOM cleanup |
| [`apache/wicket`](https://github.com/apache/wicket/pull/2179) · [`ntop/nDPI`](https://github.com/ntop/nDPI/pull/3366) · [`c-ares`](https://github.com/c-ares/c-ares/pull/1458) | `#2177–79`, `#3366`, `#1458–59` | Path/symlink traversal &amp; CSP hardening; TLSF stack buffer overflow fix; URI/Windows hardening |

*Open AI-performance PRs:* [`thinking-machines-lab/tinker-cookbook#1072`](https://github.com/thinking-machines-lab/tinker-cookbook/pull/1072) (MXFP4 bucketize), [`frisson-labs/Reyn#1`](https://github.com/frisson-labs/Reyn/pull/1) (zero-sync cached KV), [`braintrustdata/lingua#705`](https://github.com/braintrustdata/lingua/pull/705).

---

### Core Open-Source Systems

| Project | Focus | Verified Receipt |
|---|---|---|
| [**`eureka-quant`**](https://github.com/phenomenon0/eureka-quant) | Activation-aware NVFP4 quantization (`EUQ v2.1`), drop-in `vLLM` exporter &amp; `26` Lean 4.37.1 theorems | Unmodified `vLLM 0.15.0` MoE (`0` fused-scale warnings across `1,040` groups, `3.31×` smaller, `2.47×` batched tok/s); `Gemma-4-26B` `-52%` WT2 KL vs `NVFP4-4/6` with zero online rotation |
| [**`eureka-engine`**](https://github.com/phenomenon0/eureka-engine) | Zero-Python C11/CUDA/Metal 4/Vulkan 1.3/HIP/WebGPU multimodal runtime | `Qwen4-35B-A3B` `5,512 tok/s` pp2048 (`1.55×` vs `llama.cpp`), `214.9 tok/s` B=1; `Gemma-4-26B` `177.3 tok/s` CUDA / `112.5` Vulkan; `1,904/1,904` `0 B`-spill kernels |
| [**`minsky-register-research`**](https://github.com/phenomenon0/minsky-register-research) ([Paper](https://phenomenon0.github.io/minsky-register-paper/)) | Gradient-free KV call-stack, zero-copy SWA rollback &amp; hybrid SSM snapshots | `29.75×` peak KV cut at 128K (`6.93×` late decode), `3.07 µs` zero-copy rollback (`0/18,960` MoE flips), AIME 2025 `33.3% → 53.3%` (`p=0.03125`), GPQA `2.5% → 70.7%` @4K |
| [**`TheseHands`**](https://github.com/phenomenon0/TheseHands) | Native cross-platform computer-use agent (macOS AX, Linux AT-SPI, Windows UIA) | Accessibility-tree desktop control (zero OCR) + OSWorld-style execution-based `pass@k`/`pass^k` eval harness with anti-memorization seeding |
| [**`agentd`**](https://github.com/phenomenon0/agentd) &amp; [**`fabric`**](https://github.com/phenomenon0/fabric) | Durable agent runtime &amp; distributed task coordinator (Go, SQLite, NATS JetStream) | Crash-resumable SQLite-journaled loops, persistent approvals, cross-harness MCP tape (`agentd`, 17k LOC) + epoch-fenced leasing &amp; BLAKE3 CAS (`fabric`, 108k LOC) |
| [**`OmenWorks/cowrie`**](https://github.com/OmenWorks/cowrie) &amp; [**`OmenWorks/wshard`**](https://github.com/OmenWorks/wshard) | Canonical AI container, KV StatePages &amp; sealed multimodal robotics shards | `5.91×` Llama-3.3-70B vLLM StatePages, `40` Lean 4 proofs, `213/213` probes blocked (`cowrie`); `0/221,787` H100 causal leaks, `4.16×` vs Parquet (`wshard`) |
| [**`syte-fast`**](https://github.com/phenomenon0/syte-fast) · [**`video-cortex`**](https://github.com/phenomenon0/video-cortex) | Low-latency PyTorch/CUDA policy acceleration &amp; pure-CUDA voice / Vulkan graphics | `9.30×` `B=1` (`27.41 → 2.95 ms`, `100%` Top-1, `KL 1.6e-5`) on `Syte-80M`; pure-CUDA Fish Audio S2 Pro (`sm_86+` PTX) + Rust Vulkan `vello`/`naga` |
| [**`DeepData (vectordb)`**](https://github.com/phenomenon0/vectordb) · [**`MacHoma`**](https://github.com/phenomenon0/MacHoma) | Multi-tenant Go vector DB (`HTTP V3`/gRPC/JWT/MCP) &amp; userspace Homa transport | `49,020 QPS` / `1.000 recall@10` on `sift-100k` (honest Qdrant 1.19 benchmark); byte-exact Linux `HomaModule` QEMU interop (`1.19M` fuzz execs) |
| [**`vizvim-lab`**](https://github.com/phenomenon0/vizvim-lab) ([Live Demo](https://phenomenon0.github.io/vizvim-lab/)) | Real-time browser camera shader lab &amp; on-device GPU hand/depth ML | 29 real-time WebGL/WASM effects + GPU-accelerated MediaPipe hand tracking (`5.5 s → 55 ms`) |

*Supporting work:* [`control-deck`](https://github.com/phenomenon0/control-deck) (policy-gated local agent cockpit) · [`bend-py`](https://github.com/phenomenon0/bend-py) &amp; [`bend-loops`](https://github.com/phenomenon0/bend-loops) (CPython 3.11 parser &amp; proof-preserving research loop) · [`ct`](https://github.com/phenomenon0/ct) (parallel agent git worktrees) · [`svg-os`](https://github.com/phenomenon0/svg-os) · [`rawbuffers`](https://github.com/phenomenon0/rawbuffers) · [`shader-msl-verify`](https://github.com/phenomenon0/shader-msl-verify).

---

### Technical Writing ([mostlyquantized.com](https://mostlyquantized.com/))

- **Issue 04:** [Inside a Google TPU: What Flies, What Breaks, and Why](https://mostlyquantized.com/blog/tpu-field-report) ([live Cloud TPU v6e-1 receipts](https://huggingface.co/datasets/OmenWorks/silicon-tpu-v6e-receipts))
- **Issue 03:** [Fifty-Six Billion Parameters, Three Billion Active: Inside Qwen4-35B-A3B](https://mostlyquantized.com/blog/qwen4-35b-a3b)
- **Issue 02:** [What Rewires Every Generation, and What Physics Keeps Fixed](https://mostlyquantized.com/blog/silicon-cliffs) (10 hardware ISAs)
- **Issue 01:** [Data Formats: What Bytes Promise and Cost](https://mostlyquantized.com/blog/format-coordinates) · **Issue 00:** [Quantization Receipts &amp; Public Retraction](https://mostlyquantized.com/)

---

**Direct Contact:** `femi@omenworks.dev` · [femiadeniran.com](https://femiadeniran.com/) · [omenworks.dev](https://omenworks.dev/) · [@Phenomenon_One](https://x.com/Phenomenon_One)
