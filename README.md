# Anurag Manoj Pandey

Founder of **[Kalki AI](https://github.com/mykalkiai)** (`mykalkiai.com`) — building private-first personal computing centered on local encrypted custody, low-latency voice interaction, edge model execution, and cross-platform companion apps.

**Live Benchmark & Case-Study Hub:** [`anuragmanoj.github.io`](https://anuragmanoj.github.io/) — Zero-JS, strict-CSP, WCAG 2.2 static site generated in Rust.

## Focus Areas

- **Local-First Privacy & Cryptography:** Encrypted user custody, strict egress guards, and roadmap toward hybrid post-quantum primitives.
- **Edge AI & Hardened OS:** Evaluating compact and MoE local models directly on edge silicon with reproducible latency/accuracy benchmarks.
- **Visual-First Interfaces:** Infographic-driven status views designed for instant comprehension with drill-down detail on demand.
- **Quantitative Paper Research:** Risk-managed statistical modeling and virtual-money research modules gated behind explicit admin controls.

## Clean-Room Zero-Dependency Rust 2021 Portfolio

14 public zero-dependency Rust 2021 repositories benchmarked against pure-Python reference implementations, each with `SECURITY.md`, adversarial tests, and reproducible CI verification:

| Repository | Domain | Verified Benchmark (vs. Pure Python) | Case Study |
| --- | --- | --- | --- |
| [`imageSimilarity`](https://github.com/anuragmanoj/imageSimilarity) | HNSW & SIMD Vector Search | `7,365.6 QPS`, p95 `0.147 ms` (**126.45×**), `recall@10=0.9390` | [Case Study](https://anuragmanoj.github.io/projects/image-similarity/) |
| [`dART`](https://github.com/anuragmanoj/dART) | Sharded ART-1 & Fuzzy ART | ART-1 `46,842` vs `629` pat/s (**74.5×**), `1.0000` parity | [Case Study](https://anuragmanoj.github.io/projects/dart/) |
| [`smart-betting-system`](https://github.com/anuragmanoj/smart-betting-system) | Virtual Dixon-Coles & Kelly | **64.25×** CLI / **80.48×** engine (`4.56e-10` diff; virtual-only) | [Case Study](https://anuragmanoj.github.io/projects/smart-betting-system/) |
| [`intelligent-scene-analysis`](https://github.com/anuragmanoj/intelligent-scene-analysis) | Modular Computer Vision | `49.77 ms` vs `2582.8 ms` (**51.89×** / **56.0×** compute), `0 px` Canny | [Case Study](https://anuragmanoj.github.io/projects/intelligent-scene-analysis/) |
| [`famineSight`](https://github.com/anuragmanoj/famineSight) | Bayesian Early-Warning Engine | `31.5 ms` engine (**48.18×**), `233.2 ms` CLI (**6.51×**), `2.16e-15` err | [Case Study](https://anuragmanoj.github.io/projects/famine-sight/) |
| [`leafMD`](https://github.com/anuragmanoj/leafMD) | Plant Disease Calibration | `161.9 MPix/s` 14t (**45.9×** 1t), `2.39e-06` L2, bit-exact 1t/14t | [Case Study](https://anuragmanoj.github.io/projects/leaf-md/) |
| [`slideSpeak`](https://github.com/anuragmanoj/slideSpeak) | Lecture Alignment & PDF Annotator | **7.26×–37.04×** (`33.64×` post-v0.2), exact path (`5.68e-14` diff) | [Case Study](https://anuragmanoj.github.io/projects/slide-speak/) |
| [`vcs-bridge`](https://github.com/anuragmanoj/vcs-bridge) | GitHub REST/App & Pluggable VCS | **11.38×** ops / **7.62×** total (`10k` webhooks + `50k` ops, `parity_ok=True`) | [Case Study](https://anuragmanoj.github.io/projects/vcs-bridge/) |
| [`bittorrent-sim`](https://github.com/anuragmanoj/bittorrent-sim) | BitTorrent Swarm & Kademlia DHT | `27.39 ms` vs `226.49 ms` (**8.27×**), bit-identical swarm SHA-256 | [Case Study](https://anuragmanoj.github.io/projects/bittorrent-sim/) |
| [`heatwaves`](https://github.com/anuragmanoj/heatwaves) | Extreme-Value Climate Modeling | `16.84 ms` vs `114.92 ms` (**6.8×–7.0×**), `9.58e-08` diff, `0.60s` build | [Case Study](https://anuragmanoj.github.io/projects/heatwaves/) |
| [`crimeCastNYC`](https://github.com/anuragmanoj/crimeCastNYC) | Spatio-Temporal 911 Analytics | `45.05 ms` / `10.6 MiB` vs `302.9 ms` (**6.72×**, **2.47×** RSS) | [Case Study](https://anuragmanoj.github.io/projects/crime-cast-nyc/) |
| [`hybrid-ml-scheduler`](https://github.com/anuragmanoj/hybrid-ml-scheduler) | Heterogeneous CPU/GPU Scheduler | **2.33×–6.87×**, `1.54s` debug build, `0` violations/mismatches | [Case Study](https://anuragmanoj.github.io/projects/hybrid-ml-scheduler/) |
| [`online-trading-engine`](https://github.com/anuragmanoj/online-trading-engine) | Paper-Only L3 Matching Engine | **5.06×** in-engine (`2.86M ops/s`), **1.78×** binary pipe (`1.01M ops/s`), 4-way SHA-256 exact | [Case Study](https://anuragmanoj.github.io/projects/online-trading-engine/) |
| [`anuragmanoj.github.io`](https://github.com/anuragmanoj/anuragmanoj.github.io) | Static Portfolio Generator | **4.14×** (10p) / **1.80×** (100p) / **1.29×** (1000p), `29` pages / `0` validator errors | [Live Site](https://anuragmanoj.github.io/) |

> **Private Repository:** `mykalkiai/kalki-fl` (privacy-preserving federated learning core in Rust with safe PEP 3118 PyO3 buffers, Poisson-subsampled PLD privacy accounting, and DP-GBDT) is private; architecture notes are published in the [case study](https://anuragmanoj.github.io/projects/kalki-fl/).

## Links

- Portfolio & Benchmarks: [`anuragmanoj.github.io`](https://anuragmanoj.github.io/)
- Organization: [`github.com/mykalkiai`](https://github.com/mykalkiai)
- Overview Site: [`mykalkiai.github.io`](https://mykalkiai.github.io)
- Website: [`mykalkiai.com`](https://mykalkiai.com)
- Contact & Partnerships: `anurag@mykalkiai.com`
