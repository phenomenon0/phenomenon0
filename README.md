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

AI systems, GPU inference, quantization, and security engineer. Founder of **[OmenWorks](https://omenworks.dev/)**. I build native GPU runtimes, drop-in quantization with machine-checked invariants, computer-use &amp; durable agent infrastructure, and write hardware-physics essays at **[Mostly Quantized](https://mostlyquantized.com/)**.

### Flagship Projects

- **[`eureka-engine`](https://github.com/phenomenon0/eureka-engine)** ([Portal](https://omenworks.dev/eureka-engine/)) — **Native C11 inference engine across CUDA, Metal 4, Vulkan 1.3, HIP, and WebGPU — zero Python, zero cuBLAS, zero ggml.** Runs frontier sparse-MoE LLMs (`Qwen4-35B` `5,512 tok/s` pp2048 / `214.9 tok/s` decode; `Gemma-4-26B` `177.3 tok/s` CUDA / `112.5` Vulkan), 7 native image/video/audio/3D pipelines, and fused-HMMA CUDA Vision with `1,904/1,904` zero-spill kernels.
- **[`eureka-quant`](https://github.com/phenomenon0/eureka-quant)** ([HF Checkpoints](https://huggingface.co/OmenWorks)) — **Drop-in NVFP4 quantization for unmodified `vLLM 0.15.0` that cuts KL divergence `-52%` vs standard 4/6 NVFP4 with zero online rotation overhead.** Folds RMSNorms offline, aligns fused QKV and MoE `w1/w3` shared scales (`0` warnings across `1,040` groups on `OLMoE-1B-7B`, `3.31×` smaller, `2.47×` batched tok/s), and proves packing &amp; Hadamard invariants in `26` zero-Mathlib Lean 4.37.1 theorems.
- **[`minsky-register-research`](https://github.com/phenomenon0/minsky-register-research)** ([Interactive Paper](https://phenomenon0.github.io/minsky-register-paper/)) — **A call stack for long-horizon LLM agents that reclaims dead scratchpad KV cache without retraining.** Cuts peak 128K KV cache `29.75×` (`6.93×` faster late decode), rolls back `Gemma-4-26B` sliding-window state in `3.07 µs` with `0 B` copied (`0/18,960` MoE flips), lifts AIME 2025 `33.3% → 53.3%` (`p=0.031`) and GPQA `2.5% → 70.7%` at a 4K cap, and publishes its exact Terminal-Bench 2.1 failure boundary upfront.
- **[`TheseHands`](https://github.com/phenomenon0/TheseHands)** — **Gives LLM agents structured desktop hands across macOS (AX), Linux (AT-SPI), and Windows (C# UIA) — no OCR or brittle screenshot clicking.** Ships with an OSWorld-style execution-based eval harness (`setup → idempotency check → act → verify`) measuring seeded `pass@k` / `pass^k` reliability and per-tool latency.
- **[`agentd`](https://github.com/phenomenon0/agentd)** — **Crash-resumable Go runtime (`17k` LOC) for tool-using agents: every step journaled to SQLite so loops and human approvals survive process restarts.** Also records an immutable cross-harness MCP tape (`claude-hook`, stdio MCP) for apples-to-apples evaluation across external agent harnesses.
- **[`fabric`](https://github.com/phenomenon0/fabric)** — **Single-binary distributed task coordinator in Go (`108k` LOC) pairing an embedded NATS JetStream bus with an epoch-fenced SQLite ledger.** Handles worker placement, split-brain-safe lease fencing, dependency parking, cancellation cascades, and BLAKE3 content-addressed artifacts for multi-node agent fleets.
- **[`vizvim-lab`](https://github.com/phenomenon0/vizvim-lab)** ([Live Demo](https://phenomenon0.github.io/vizvim-lab/)) — **Real-time browser camera &amp; shader workbench running 29 custom WebGL/WASM effects and GPU-accelerated on-device hand &amp; depth ML (`5.5 s → 55 ms`) completely client-side.**

### Core Systems &amp; Infrastructure

| Project | What It Solves |
|---|---|
| [**`syte-fast`**](https://github.com/phenomenon0/syte-fast) | Accelerates a 64 Hz real-time policy (`Syte-80M`) **`9.30×`** in pure PyTorch (`27.41 → 2.95 ms` `B=1`, `3.59 ms` `B=5`, `100%` Top-1, `KL 1.6e-5`) via 2-tick ring KV, `torch.compile`, CUDA Graphs &amp; INT8. |
| [**`DeepData (vectordb)`**](https://github.com/phenomenon0/vectordb) | Single-binary multi-tenant Go vector DB (HTTP V3, gRPC, JWT quotas, BM25+HNSW, MCP) hitting `49,020 QPS` (`1.000 recall@10`) alongside an honest Qdrant 1.19 head-to-head documenting our ingest gap. |
| [**`OmenWorks/cowrie`**](https://github.com/OmenWorks/cowrie) | Canonical AI container (`Rust`/`C`/`WASM` + `40` Lean 4 proofs): `5.91×` Llama-3.3-70B vLLM KV StatePages, `98–100%` prefix reuse, Ed25519 Capability V2 &amp; `213/213` probes blocked. |
| [**`OmenWorks/wshard`**](https://github.com/OmenWorks/wshard) | Sealed single-file robotics &amp; world-model trajectories (`Python`/`Go`/`TS`): cuts H100 future-timestamp leaks `54.7% → 0%` across `221,787` steps and reads `4.16×` faster than projected Parquet. |
| [**`video-cortex`**](https://github.com/phenomenon0/video-cortex) | Zero-Python pure-CUDA **Fish Audio S2 Pro** neural voice engine (`sm_86+` PTX `mma` + pure-CUDA DAC) paired with a headless Rust Vulkan motion-graphics renderer (`vello`/`wgpu`/`naga`). |
| [**`MacHoma`**](https://github.com/phenomenon0/MacHoma) | Userspace Homa RPC transport (`IPv4/146`) in Go verified byte-for-byte against the unmodified Linux kernel `HomaModule` in QEMU (`1 B–1 MB` under `704` forced drops, `1.19M` fuzz runs, race-clean). |

*Additional public tooling:* [`control-deck`](https://github.com/phenomenon0/control-deck) (policy-gated local agent cockpit) · [`bend-py`](https://github.com/phenomenon0/bend-py) (`8,466/8,466` CPython 3.11-exact parser &amp; verified translator) · [`bend-loops`](https://github.com/phenomenon0/bend-loops) · [`ct`](https://github.com/phenomenon0/ct) (parallel agent git worktrees) · [`svg-os`](https://github.com/phenomenon0/svg-os) · [`rawbuffers`](https://github.com/phenomenon0/rawbuffers).

---

### Open-Source Kernels, Data Infra &amp; Security Fixes (`22` Landed · `12` Codebases)

| Codebase | What Landed | Ref |
|---|---|---|
| **Lance** | **Rust F16C SIMD kernels** (`f16` dot, cosine, `norm_l2`, `+1,487/-50`) &amp; local manifest symlink resolution | [`#12808`](https://github.com/lance-format/lance/pull/12808) · [`#12807`](https://github.com/lance-format/lance/pull/12807) |
| **Zephon (DatologyAI)** | **Deterministic JSONL shard byte-offset indexing** for foundation-model training (`+721/-99`) | [`#213`](https://github.com/datologyai/zephon/pull/213) |
| **LLVM** | **Compiler/object safety:** GPU `OffloadBinary` entry-count &amp; alignment validation in `libObject` | [`#251959`](https://github.com/llvm/llvm-project/pull/251959) |
| **Google Perfetto** | **Memory-safety fix:** out-of-bounds read in `protozero` `TextToProto ErrorReporter::ExtractLine` | [`#9681`](https://github.com/google/perfetto/pull/9681) |
| **PCRE2** · **HarfBuzz** | **JIT &amp; integer-overflow fixes:** JIT invalid-UTF rejection (`PT_UCNC`/`PT_PXXDIGIT`); `ItemVariationStore` `int64` delta clamp | [`#1136`](https://github.com/PCRE2Project/pcre2/pull/1136) · [`#6992`](https://github.com/harfbuzz/harfbuzz/pull/6992) |
| **LZ4** | **Codec &amp; pointer-safety fixes:** stream/HC dict guards &amp; 32-bit pointer wraparound in `LZ4F_st_update` / `lz4hc` | [`#2295`](https://github.com/lz4/lz4/pull/2295) · [`#2296`](https://github.com/lz4/lz4/pull/2296) · [`#2344`](https://github.com/lz4/lz4/pull/2344) · [`#2345`](https://github.com/lz4/lz4/pull/2345) |
| **libzip** · **libarchive** | **Archive parser hardening:** OOB reads, `zipcmp` signed overflow, OOM cleanup &amp; empty LZX Huffman guard | [`#707`](https://github.com/nih-at/libzip/pull/707) · [`#708`](https://github.com/nih-at/libzip/pull/708) · [`#709`](https://github.com/nih-at/libzip/pull/709) · [`#710`](https://github.com/nih-at/libzip/pull/710) · [`#3947`](https://github.com/libarchive/libarchive/pull/3947) |
| **Apache Wicket** | **Web security fixes:** CSP delimiter injection, `NestedFolders` path traversal &amp; `ZipResourceStream` symlink block | [`#2177`](https://github.com/apache/wicket/pull/2177) · [`#2178`](https://github.com/apache/wicket/pull/2178) · [`#2179`](https://github.com/apache/wicket/pull/2179) |
| **nDPI** · **c-ares** | **Network security fixes:** TLSF stack buffer overflow, oversized punycode/URI hardening &amp; Windows `NET_LUID` init | [`#3366`](https://github.com/ntop/nDPI/pull/3366) · [`#1458`](https://github.com/c-ares/c-ares/pull/1458) · [`#1459`](https://github.com/c-ares/c-ares/pull/1459) |

*Open performance patches in review:* [`thinking-machines-lab/tinker-cookbook#1072`](https://github.com/thinking-machines-lab/tinker-cookbook/pull/1072) (MXFP4 bucketize kernel), [`frisson-labs/Reyn#1`](https://github.com/frisson-labs/Reyn/pull/1) (zero-sync KV-cache inference), [`braintrustdata/lingua#705`](https://github.com/braintrustdata/lingua/pull/705) (Anthropic/OpenAI protocol fix).

---

### Technical Writing ([mostlyquantized.com](https://mostlyquantized.com/))

- **Issue 04:** [Inside a Google TPU: What Flies, What Breaks, and Why](https://mostlyquantized.com/blog/tpu-field-report) ([live Cloud TPU v6e-1 receipts](https://huggingface.co/datasets/OmenWorks/silicon-tpu-v6e-receipts))
- **Issue 03:** [Fifty-Six Billion Parameters, Three Billion Active: Inside Qwen4-35B-A3B](https://mostlyquantized.com/blog/qwen4-35b-a3b)
- **Issue 02:** [What Rewires Every Generation, and What Physics Keeps Fixed](https://mostlyquantized.com/blog/silicon-cliffs) (10 hardware ISAs)
- **Issue 01:** [Data Formats: What Bytes Promise and Cost](https://mostlyquantized.com/blog/format-coordinates) · **Issue 00:** [Quantization Receipts &amp; Public Retraction](https://mostlyquantized.com/)

---

**Direct Contact:** `femi@omenworks.dev` · [femiadeniran.com](https://femiadeniran.com/) · [omenworks.dev](https://omenworks.dev/) · [@Phenomenon_One](https://x.com/Phenomenon_One)
