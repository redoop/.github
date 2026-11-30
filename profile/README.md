# 👋 Redoop Inc

**Redoop Inc** is a big data & AI infrastructure company based in Beijing, China.
We build open-source tooling for big data clusters, cloud-native platforms and AI/LLM inference,
and we design open-silicon accelerators — including custom RISC-V silicon for edge LLM workloads.

> This organization hosts **original projects only**. Upstream dependencies are consumed directly
> from their own repositories; mirror forks are intentionally not kept here.

---

## 🚀 Recent

- **[xiangshan-vdot](https://github.com/redoop/xiangshan-vdot)** — a custom RISC-V vector dot-product instruction (`vdot.vv` / Xkhmvdot)
  for edge LLM inference on the XiangShan Kunminghu V2 processor. 12.7x fewer GEMM instructions,
  three-way golden verification (NEMU / Spike / RTL), and a full toolchain (LLVM MC, intrinsics, GEMM kernels).
- **[riscv-bitnet-accelerator](https://github.com/redoop/riscv-bitnet-accelerator)** — a RISC-V AI accelerator SoC with a
  multiplier-free BitNet architecture: PicoRV32 core plus dual accelerators (~6.4 GOPS).
- **[PhiloChip](https://github.com/redoop/PhiloChip)** — philosophy-inspired CPU architectures, from I Ching to OISC.

## 🧱 Data & Cloud Infrastructure

| Area | Projects |
| --- | --- |
| Big data packaging | [redoop-bigtop](https://github.com/redoop/redoop-bigtop) (Apache BigTop for Redoop), [bigtop-hadoop](https://github.com/redoop/bigtop-hadoop) |
| Cluster services | [ServiceMaker](https://github.com/redoop/ServiceMaker) (service components on Apache Ambari), [spec](https://github.com/redoop/spec) (Hadoop compression acceleration libs) |
| Operations | [cdh-health-inspector](https://github.com/redoop/cdh-health-inspector), [CRH-dev](https://github.com/redoop/CRH-dev) |

## ⚙️ AI & Developer Tooling

| Area | Projects |
| --- | --- |
| LLM inference | [cLLM](https://github.com/redoop/cLLM) — C++ rewrite of xLLM for higher throughput and better resource utilization |
| Agent kernels | [dsh-rs](https://github.com/redoop/dsh-rs) (Rust port of DeepSeek Harness), [cordis-rust](https://github.com/redoop/cordis-rust) (everything-is-a-plugin kernel) |
| Tooling | [dsh-plugin-web-search-searxng](https://github.com/redoop/dsh-plugin-web-search-searxng) (SearXNG search provider for DSH), [rust-claude-code](https://github.com/redoop/rust-claude-code) (Rust CLI coding assistant) |

## 🔬 Open Silicon

| Area | Projects |
| --- | --- |
| RISC-V & AI accelerators | [xiangshan-vdot](https://github.com/redoop/xiangshan-vdot), [riscv-bitnet-accelerator](https://github.com/redoop/riscv-bitnet-accelerator), [BitNetOnChip](https://github.com/redoop/BitNetOnChip), [redoop-riscv-ai-accelerator-top](https://github.com/redoop/redoop-riscv-ai-accelerator-top) |
| Classic CPUs | [my6502](https://github.com/redoop/my6502), [my8086](https://github.com/redoop/my8086), [m3-103-fpga](https://github.com/redoop/m3-103-fpga) (1958 М-3 replica) |
| MCU / SoC | [stm32-mcu](https://github.com/redoop/stm32-mcu) (tape-out ready, open EDA), [ecos-top](https://github.com/redoop/ecos-top), [pidansoc](https://github.com/redoop/pidansoc) |
| Wireless PHY | [wifi-chip](https://github.com/redoop/wifi-chip) (802.11a/g OFDM), [ble-chip](https://github.com/redoop/ble-chip) (LE 1M PHY + Link Layer), [uwb-chip](https://github.com/redoop/uwb-chip) (802.15.4a/4z HRP), [lora-rf-chip](https://github.com/redoop/lora-rf-chip) |
| Sensors & crypto | [temp-sensor-chip](https://github.com/redoop/temp-sensor-chip) (TS130 on SkyWater 130nm), [btc-miner-chip](https://github.com/redoop/btc-miner-chip) (SHA-256d) |
| Quantum | [qpu-chip](https://github.com/redoop/qpu-chip) (QPU front-end + QEC decoding accelerator) |

## 🌐 Websites

- Company: [www.redoop.com](https://github.com/redoop/www.redoop.com) · [www-next](https://github.com/redoop/www-next)
- Community: [www.redoop.org](https://github.com/redoop/www.redoop.org) · [community](https://github.com/redoop/community)
- Docs: [enterprise.redoop.com](https://github.com/redoop/enterprise.redoop.com) · [docs.redoop.com](https://github.com/redoop/docs.redoop.com)

## 🔗 Links

- Website: [www.redoop.com](https://www.redoop.com)
- Community: [www.redoop.org](https://www.redoop.org)
- Enterprise docs: [enterprise.redoop.com](https://enterprise.redoop.com)

---

*This organization profile is maintained in [.github](https://github.com/redoop/.github) — feel free to open a PR to suggest updates.*
