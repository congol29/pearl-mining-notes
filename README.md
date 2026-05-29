# Pearl (PRL) Mining Setup Notes

Notes on setting up GPU mining for [Pearl](https://pearl.alphapool.tech) — a Layer-1 blockchain using Proof-of-Useful-Work via NoisyGEMM.

## Why Pearl?
- Mining = matrix multiplication (same math as AI workloads)
- Pre-listing = zero cost basis accumulation
- RTX 30/40/50 series supported via tensor cores
- ~3× faster on AlphaPool vs reference miners

## Hardware Benchmarks (AlphaPool)

| GPU | Hashrate | Notes |
|-----|----------|-------|
| RTX 3060 Ti | 40-50 TH/s | Budget sweet spot |
| RTX 3070 | 50-60 TH/s | 8GB VRAM |
| RTX 3090 | ~90 TH/s | Ampere flagship |
| RTX 4090 | 150-160 TH/s | Ada flagship |
| RTX 5080 | ~105 TH/s | Blackwell |

## Quick Start (Docker)

```bash
docker run --gpus all \
  -e PEARL_ADDRESS=prl1p... \
  -e PEARL_WORKER=rig01 \
  alphaminetech/pearl-miner
```

## Pool Endpoints (AlphaPool)

| Region | PPLNS (5%) | Solo (5%) |
|--------|------------|-----------|
| US East | pearl.alphapool.tech:5566 | pearl.alphapool.tech:5567 |
| Asia | sg1.alphapool.tech:5566 | sg1.alphapool.tech:5567 |

## Profitability
Break-even rental: ~$0.106/hr per GPU (RTX 3060 class)
Best rental value: RTX 3060 @ $0.06/hr, RTX 4060 @ $0.08/hr

## Resources
- [AlphaPool](https://pearl.alphapool.tech)
- [AlphaMiner GitHub](https://github.com/AlphaMine-Tech/alpha-miner)
- [Pearl Whitepaper](https://arxiv.org/abs/2504.09971)
