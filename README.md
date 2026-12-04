<p align="center">
  <a href="https://femiadeniran.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/profile-banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/profile-banner-light.svg">
      <img alt="Femi Adeniran — AI Systems Engineer & Founder of OmenWorks" src="assets/profile-banner-dark.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://femiadeniran.com/"><strong>femiadeniran.com</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://omenworks.dev/"><strong>omenworks.dev</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://omenworks.dev/eureka-engine/"><strong>Eureka Engine</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://mostlyquantized.com/"><strong>mostlyquantized.com</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://mostlyquantized.com/blog/qwen4-35b-a3b"><strong>Qwen4-35B-A3B Essay</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://huggingface.co/OmenWorks">Hugging Face</a> &nbsp;&middot;&nbsp;
  <a href="https://www.youtube.com/@omenworksdev">YouTube</a> &nbsp;&middot;&nbsp;
  <a href="https://x.com/Phenomenon_One">X</a>
</p>

---

AI systems engineer and founder of **[OmenWorks](https://omenworks.dev/)**. I build zero-Python native AI runtimes, canonical binary containers, formally verified wire security, multimodal robotics shards, and low-level local compute tools—and write visual essays on quantization and silicon physics at **[Mostly Quantized](https://mostlyquantized.com/)**.

### Flagships — [Eureka Engine](https://github.com/phenomenon0/eureka-engine) · [Cowrie v1.3.1](https://github.com/OmenWorks/cowrie) · [W-SHARD](https://github.com/OmenWorks/wshard)

#### 01 · [Eureka Engine (`phenomenon0/eureka-engine`)](https://github.com/phenomenon0/eureka-engine)

A unified, zero-Python, zero-cuBLAS, zero-ggml local AI runtime (`C11`, `CUDA PTX`, `Apple Metal 4 + NAX`, `Vulkan 1.3 SPIR-V`, `WebGPU WGSL`, Apache-2.0) for frontier sparse-MoE LLMs (`Qwen4-35B-A3B`, `Qwen3.5`), resident vision, speech, and 7 native GPU creative engines behind one OpenAI-compatible API — with native macOS/Linux/Windows desktop trays and a zero-install browser WebGPU app.

| Measured Proof | Local Hardware Receipt | Source |
|---|---|---|
| **`4,513 tok/s` pp2048 · `189.9` B=1 · `391.6–414.1 tok/s` MTP** | RTX 3090 CUDA Wave-6 `Qwen4-35B-A3B` (`UD-IQ4_XS`, 109 `sm_86` kernels, `0 B` spills, 0-VRAM NVMe PLE) — `1.62×` `llama.cpp` B=1, `1.81×` Strata `pp2048`; 17 GiB `Q4_K_M` hybrid `LFU_Decay` `122.73 tok/s` MTP (`76.2×–141.1×` vs `llama.cpp`) | [`LEDGER.md`](https://github.com/phenomenon0/eureka-engine/blob/main/receipts/qwen4-35b-a3b/LEDGER.md) · [`VERIFICATION`](https://github.com/phenomenon0/eureka-engine/blob/main/receipts/qwen4-35b-a3b/VERIFICATION-REPORT.md) |
| **`3,651–3,869 tok/s` pp2048 · `86.8` B=1 · `172.6 tok/s` MTP** | Apple M5 Pro native Metal 4 + NAX `.em4c` cartridges (`quarot4-turbo` Full-K Hadamard W4A8/W8A8 `17.26 GiB`, `1.88×–2.06×` Apple MLX, `3.03×` `llama.cpp`, `−14.8 GB` vs MLX; `192/192` bit-exact `--exact` oracle) | [`METAL4_LEDGER.md`](https://github.com/phenomenon0/eureka-engine/blob/main/receipts/qwen4-35b-a3b/METAL4_LEDGER.md) |
| **Vulkan 1.3 (NVIDIA + AMD RADV) · Windows CUDA · Browser WebGPU** | 24 SPIR-V 1.6 DP4A/BDA kernels (`37.85 tok/s` RTX 3090, live AMD RDNA2 wave64 hybrid LRU), native Windows `engine_gpu.exe`, and `15/15` Chrome Dawn WGSL pipelines (`maxErr ≤ 3.58e-7`, bit-exact PLE parity) | [`Wave-6.5 Matrix`](https://github.com/phenomenon0/eureka-engine/blob/main/receipts/qwen4-35b-a3b/LEDGER.md#wave-65--qwen4-all-around-windows-cuda--cross-vendor-vulkan-13-nvidia--amd-radv--browser-webgpu-wgsl) |
| **`1.63 s` FLUX.2 1024² · `493 ms` 48 kHz music · `28.6 ms` vision** | 7 native GPU creative pipelines (`CUDA`/`Metal`/`Vulkan` HAL: FLUX.2, Z-Image-Turbo 6.15B, Wan 2.2, LTX-2.3 22B A/V, TRELLIS.2 4B 3D, IDOL 3DGS, ACE-Step 1.5-XL) + Cowrie v1.3.1 StatePage (`4.57×` cold / `49.09×` warm resume) &amp; W-SHARD `130.1×` overlay dedup | [`ARCHITECTURE.md`](https://github.com/phenomenon0/eureka-engine/blob/main/docs/ARCHITECTURE.md) |

→ Portal &amp; WebGPU Studio: **[omenworks.dev/eureka-engine](https://omenworks.dev/eureka-engine/)** · **[Live WebGPU App](https://omenworks.dev/eureka-engine/app/)** · **[Models](https://omenworks.dev/eureka-engine/models.html)** · **[GitHub Pages](https://phenomenon0.github.io/eureka-engine/)**  
→ **Qwen4-35B-A3B Architecture Deep Dive:** **[mostlyquantized.com/blog/qwen4-35b-a3b](https://mostlyquantized.com/blog/qwen4-35b-a3b)** (*Issue 03: Fifty-Six Billion Parameters, Three Billion Active — 4-branch Hyper-Connections, 0-VRAM 20.48B Layer-1 PLE off NVMe, 3:1 GDN + Sparse QSA, 256-expert MoE, Layer-40 MTP Top-41K slicing*).

#### 02 · [Cowrie v1.3.1 (`OmenWorks/cowrie`)](https://github.com/OmenWorks/cowrie)

A canonical binary container and zero-dependency runtime (`Rust`, `C`, `Python`, `135.2 KiB` gz zero-import `WASM`, Apache-2.0, `pip install cowrie-ai==1.3.1`) for canonical prompt framing, 16 KB SHA-NI verified KV &amp; SSM StatePages, Capability V2 + Autonomy Leases, and formally verified wire security.

| Measured Proof | Hardware / Formal Receipt | Source |
|---|---|---|
| **`98.2%–100.0%` syntactic KV cache hit (`0 B` KV written)** | `A2-Split` canonical framing across 5 models (`85.1%–99.1%` volatile-trailer split, `0` extra turns) | [`a2-split.json`](https://omenworks.dev/receipts/a2-split.json) |
| **`76.7×–175.6×` edge TTFT · `59.0×` cold / `73×` warm E2E** | RTX 3090 `Qwen3.5-9B` (`32K→250K`, `KL=0.00`); Blackwell `vLLM 0.34.0` `32K` `5.91×` 70B / `3.30×` `GLM-4.5-Air` MoE / `3.15×` Mixtral | [`edge-32k-250k.json`](https://omenworks.dev/receipts/edge-32k-250k.json) · [`cloud-big-moe.json`](https://omenworks.dev/receipts/cloud-big-moe.json) |
| **`205 / 205` attacks refused · `1.91 µs` verify+CID** | `12/12` attack classes blocked, header provenance, Capability V2 + Autonomy Leases, `Ed25519` gates | [`security.json`](https://omenworks.dev/receipts/security.json) |
| **`40` Lean 4 theorems · `753 / 753` 3-way diff harness** | `26` mutants killed, `16` refutations, `18` implementation bugs caught; `83`-file open HF trace archive | [`lean.json`](https://omenworks.dev/receipts/lean.json) |

→ **[omenworks.dev/cowrie](https://omenworks.dev/cowrie)** · **[Benchmarks](https://omenworks.dev/benchmarks)** · **[Estimator](https://omenworks.dev/estimator)** · **[HF Trace Archive (83 files)](https://huggingface.co/datasets/OmenWorks/cowrie-v1.3.1-verification-receipts)**.

#### 03 · [W-SHARD (`OmenWorks/wshard`)](https://github.com/OmenWorks/wshard)

Sealed multimodal episode shards and 64B-aligned `.wpack` corpora (`Python`, zero-CGO `Go`, `TypeScript`, Apache-2.0) for robotics, RL, and world models — **`1.89 ms`** random 480p GOP seek (**`46.8×`** faster than full decode), **`0 / 221,787`** H100 causal sensor leaks (vs `54.711%` raw Parquet leaks), **`331×–420×`** smaller than raw HDF5/NPZ, **`32×–127×`** smaller overlays, and **`1,323 ns/op`** zero-CGO Go reader (`66`-file open H100 receipt archive).

→ **[omenworks.dev/wshard](https://omenworks.dev/wshard)** · **[White Paper](https://omenworks.dev/research/whitepaper)** · **[v0.3 Receipt](https://omenworks.dev/receipts/wshard-v03-upgrades.json)** · **[H100 Receipts (66 files)](https://huggingface.co/datasets/OmenWorks/wshard-h100-robotics-receipts)**.

---

### Selected Open-Source Systems

| Domain | Repositories | Summary |
|---|---|---|
| **Flagship AI Runtimes** | [`eureka-engine`](https://github.com/phenomenon0/eureka-engine) · [`OmenWorks/cowrie`](https://github.com/OmenWorks/cowrie) · [`OmenWorks/wshard`](https://github.com/OmenWorks/wshard) | Native `CUDA`/`Metal 4`/`Vulkan 1.3`/`WebGPU` LLM (`Qwen4-35B-A3B`) + 7-engine Creative runtime ([live web portal](https://omenworks.dev/eureka-engine/)), Cowrie v1.3.1 canonical frames &amp; StatePages, and sealed multimodal `.wshard`/`.wpack` robotics corpora. |
| **Formal Verification** | [`bend-py`](https://github.com/phenomenon0/bend-py) · [`bend-u64`](https://github.com/phenomenon0/bend-u64) · [`bend-i64`](https://github.com/phenomenon0/bend-i64) · [`bend-loops`](https://github.com/phenomenon0/bend-loops) · [`bend-labs`](https://github.com/phenomenon0/bend-labs) | Exact CPython 3.11 parser &amp; verified Python→Bend translator, pure-Bend checked 64-bit integer libraries, and proof-preserving research loops. |
| **Storage &amp; Transport** | [`vectordb`](https://github.com/phenomenon0/vectordb) · [`MacHoma`](https://github.com/phenomenon0/MacHoma) | Pure Go HNSW/DiskANN multi-tenant vector database and experimental native Homa transport (`IPv4/146`) for macOS/Linux in Go. |
| **Local Compute &amp; Graphics** | [`shader-msl-verify`](https://github.com/phenomenon0/shader-msl-verify) · [`svg-os`](https://github.com/phenomenon0/svg-os) · [`rawbuffers`](https://github.com/phenomenon0/rawbuffers) | Apple Silicon Metal verification harness, Rust/WASM SVG document engine, and single-header C terminal graphics library. |
| **Research &amp; Visual Writing** | [`deep-dives`](https://github.com/phenomenon0/deep-dives) · [`Manifold-constrained`](https://github.com/phenomenon0/Manifold-constrained) | Interactive systems deep dives and Manifold-Constrained Quantized MoE architecture notes. |

---

### Writing, Video &amp; Contact

- **Visual Essays ([mostlyquantized.com](https://mostlyquantized.com/)):**
  - **Issue 03:** [*Fifty-Six Billion Parameters, Three Billion Active: Inside Qwen4-35B-A3B*](https://mostlyquantized.com/blog/qwen4-35b-a3b) ([Markdown](https://mostlyquantized.com/blog/qwen4-35b-a3b.md))
  - **Issue 02:** [*What Rewires Every Generation, and What Physics Keeps Fixed*](https://mostlyquantized.com/blog/silicon-cliffs) (TPU v6e-1 &amp; 10 ISAs)
  - **Issue 01:** [*Data Formats: What Bytes Promise and Cost*](https://mostlyquantized.com/blog/format-coordinates) · **Issue 00:** [*Why Everything Useful Eventually Gets Quantized*](https://mostlyquantized.com/)
- **Research Hub &amp; Live Log:** [omenworks.dev/research](https://omenworks.dev/research) · [femiadeniran.com](https://femiadeniran.com/) · [omenworks.dev/log](https://omenworks.dev/log)
- **YouTube:** [@omenworksdev](https://www.youtube.com/@omenworksdev) (systems engineering &amp; receipts) · [Mostly Quantized](https://www.youtube.com/channel/UCDV-gnv228mmC3_KGSr3KLg) (visual AI explainers)
- **Direct Contact:** `femi@omenworks.dev` · [@Phenomenon_One](https://x.com/Phenomenon_One)
