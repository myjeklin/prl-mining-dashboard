# PRL Mining Dashboard

A lightweight, open-source web dashboard for monitoring Pearl (PRL) network mining activity — no backend required.

![Dashboard Preview](https://img.shields.io/badge/status-active-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue) ![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

## Features

- **Wallet Lookup** — enter any `prl1…` address to check balance and blocks mined
- **Profitability Calculator** — estimate daily profit based on GPU rental cost, hashrate, and PRL price
- **Mining Pool Comparison** — compare fees, hashrate, and payout minimums across popular PRL pools
- **Network Status** — live block height indicator and network health overview
- **Quick Start Guide** — step-by-step setup commands for Modal.com and RunPod GPU cloud

## Live Demo

Open `index.html` directly in any browser — no server needed.

## Getting Started

```bash
git clone https://github.com/YOUR_USERNAME/prl-mining-dashboard
cd prl-mining-dashboard
open index.html   # macOS
# or just double-click index.html on Windows/Linux
```

## What is Pearl (PRL)?

Pearl is a Layer-1 blockchain using **Proof-of-Useful-Work (PoUW)** — miners run large-scale matrix multiplication (the same math behind AI models) instead of traditional SHA-256 hashing. Mainnet launched April 27, 2026.

- Official site: [compute.pearlresearch.ai](https://compute.pearlresearch.ai)
- Research paper: [arxiv.org/abs/2504.09971](https://arxiv.org/abs/2504.09971)
- GitHub: [github.com/pearl-research-labs/pearl](https://github.com/pearl-research-labs/pearl)

## Mining Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| GPU | H100 80GB SXM5 | H200 141GB |
| CUDA | 12.x | 12.8+ |
| RAM | 64 GB | 128 GB |
| Storage | 200 GB NVMe | 500 GB NVMe |
| OS | Ubuntu 22.04 | Ubuntu 22.04 |

> Consumer GPUs (RTX 4090, A100, etc.) are excluded by the official miner binary. Community pools like AlphaPool support broader GPU ranges.

## GPU Cloud Options

| Platform | Free Credit | H100 Price | Notes |
|----------|-------------|------------|-------|
| Modal.com | $30/month | ~$3.90/hr | Serverless, best for beginners |
| RunPod | $5–10 | ~$3.95/hr | Pod-based, more control |
| vast.ai | — | from $1.20/hr | Cheapest, peer-to-peer marketplace |

### Mining on Modal.com

```bash
pip install modal
modal token set --token-id YOUR_ID --token-secret YOUR_SECRET

git clone https://github.com/direkturcrypto/modal-pearl
cd modal-pearl
# Edit WALLET in akoya_modal.py

modal deploy akoya_modal.py
modal run akoya_modal.py
```

## Roadmap

- [ ] Live API integration with Pearl block explorer
- [ ] Real-time PRL price feed
- [ ] Multi-wallet portfolio tracker
- [ ] Mobile responsive layout improvements
- [ ] Pool hashrate live data

## Contributing

Pull requests welcome! Please open an issue first to discuss major changes.

## Disclaimer

This dashboard uses estimated/demo data. Always verify information from official sources before making financial decisions. Mining profitability is not guaranteed and decreases as network difficulty rises.

## License

MIT
