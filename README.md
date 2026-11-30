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
  <a href="https://mostlyquantized.com/"><strong>mostlyquantized.com</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://huggingface.co/OmenWorks">Hugging Face</a> &nbsp;&middot;&nbsp;
  <a href="https://www.youtube.com/@omenworksdev">YouTube (@omenworksdev)</a> &nbsp;&middot;&nbsp;
  <a href="https://www.youtube.com/channel/UCDV-gnv228mmC3_KGSr3KLg">Mostly Quantized Video</a> &nbsp;&middot;&nbsp;
  <a href="https://x.com/Phenomenon_One">X</a>
</p>

---

AI systems engineer and founder of **[OmenWorks](https://omenworks.dev/)**. I build binary data formats, formally verified runtimes, vector storage, transport protocols, and low-level local AI compute tools—and write visual essays on quantization and software physics at **[Mostly Quantized](https://mostlyquantized.com/)**.

### Flagship — [Cowrie (`Neumenon/cowrie`)](https://github.com/Neumenon/cowrie)

A canonical binary container and zero-dependency runtime (`Rust`, `C`, `Python`, `80 KiB` zero-import `WASM`, Apache-2.0) for live AI agents, cross-restart GPU inference state, and wire-level capability security.

| Measured Proof | Local Hardware Receipt | Source |
|---|---|---|
| **`−89.1%` agent tokens · `16/16` vs `11/16`** | Paired RTX 3090 `Qwen3.5-9B` MCP virtualization (`3.27×` faster, `0` hijacks) | [`b2.json`](https://omenworks.dev/receipts/b2.json) |
| **`124.5×` warm / `49.7×` cold resume** | `13.8K` hybrid SSM+KV StatePage restore (`27.2 ms` SHA-NI), `5.64×` `vLLM` | [`shani.json`](https://omenworks.dev/receipts/shani.json) |
| **`13.15 µs` wire taint enforcement** | Header-level provenance, 3-state Mealy fences, `.cwwal` logs, `Ed25519` gates | [`complete.json`](https://omenworks.dev/receipts/complete.json) |
| **`26 / 26` formally proved laws** | Bend `2.0.35` (`247.47 ms`, `0` unsafe), `13/13` false mutants rejected, `8` C-ABI bugs caught | [`formal.json`](https://omenworks.dev/receipts/formal.json) |

→ Full hardware ledger, token estimator, and live commit log at **[omenworks.dev/benchmarks](https://omenworks.dev/benchmarks)** · **[omenworks.dev/estimator](https://omenworks.dev/estimator)** · **[omenworks.dev/log](https://omenworks.dev/log)**.

---

### Selected Open-Source Systems

| Domain | Repositories | Summary |
|---|---|---|
| **Live AI Runtime** | [`Neumenon/cowrie`](https://github.com/Neumenon/cowrie) | Canonical binary format, MCP context virtualization proxy (`cowrie-ai`), 16 KB `CWSP` StatePages, and drop-in adapters for vLLM, `llama.cpp`, LangGraph, PydanticAI, OpenAI Agents, ComfyUI, Diffusers, Cloudflare Workers &amp; LanceDB. |
| **Formal Verification** | [`bend-py`](https://github.com/phenomenon0/bend-py) · [`bend-u64`](https://github.com/phenomenon0/bend-u64) · [`bend-i64`](https://github.com/phenomenon0/bend-i64) · [`bend-loops`](https://github.com/phenomenon0/bend-loops) · [`bend-labs`](https://github.com/phenomenon0/bend-labs) | Exact CPython 3.11 parser &amp; verified Python→Bend translator, pure-Bend checked 64-bit integer libraries, and proof-preserving research loops. |
| **Storage &amp; Transport** | [`vectordb`](https://github.com/phenomenon0/vectordb) · [`MacHoma`](https://github.com/phenomenon0/MacHoma) · [`wshard`](https://github.com/phenomenon0/wshard) | Pure Go HNSW/DiskANN multi-tenant vector database, experimental native Homa transport (`IPv4/146`) for macOS/Linux in Go, and one-file robotics/RL episode shards with LeRobot bridge. |
| **Local Compute &amp; Graphics** | [`eureka-engine`](https://github.com/phenomenon0/eureka-engine) · [`shader-msl-verify`](https://github.com/phenomenon0/shader-msl-verify) · [`svg-os`](https://github.com/phenomenon0/svg-os) · [`rawbuffers`](https://github.com/phenomenon0/rawbuffers) | One local AI engine for chat, vision, speech, and transcription (Linux/macOS/iOS), Apple Silicon Metal verification harness, Rust/WASM SVG document engine, and single-header C terminal graphics library. |
| **Audits &amp; Visual Writing** | [`okolo-rh-review`](https://github.com/phenomenon0/okolo-rh-review) · [`deep-dives`](https://github.com/phenomenon0/deep-dives) · [`Manifold-constrained`](https://github.com/phenomenon0/Manifold-constrained) | Independent primary-source Riemann Hypothesis manuscript audit, interactive systems deep dives, and Manifold-Constrained Quantized MoE architecture notes. |

---

### Writing, Video &amp; Contact

- **Personal Monograph &amp; Live Log:** [femiadeniran.com](https://femiadeniran.com/) · [femiadeniran.com/log](https://femiadeniran.com/log)
- **Visual Essays:** [mostlyquantized.com](https://mostlyquantized.com/) — Issue 00: *Why Everything Useful Eventually Gets Quantized*
- **YouTube:** [@omenworksdev](https://www.youtube.com/@omenworksdev) (systems engineering &amp; receipts) · [Mostly Quantized](https://www.youtube.com/channel/UCDV-gnv228mmC3_KGSr3KLg) (visual AI explainers)
- **Direct Contact:** `femi@omenworks.dev` · [@Phenomenon_One](https://x.com/Phenomenon_One)
