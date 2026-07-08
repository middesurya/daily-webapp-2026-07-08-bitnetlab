# BitNetLab — SPEC

**Date:** 2026-07-08
**One-liner:** Interactive 1-bit / 1.58-bit LLM quantization & matmul-free inference laboratory.

## Why this idea
1-bit / ternary LLMs (BitNet b1.58) were the #1 GitHub trend in early 2026 and are the
centerpiece of the Bay Area "efficiency-per-dollar" push (run 100B params on a CPU, no GPU).
The topic is scientifically deep (straight-through estimator, absmean weight quant, absmax
activation quant, matmul→addition), visually rich, and — critically — **not covered** by any of
the 50+ existing science labs in this collection (no quantization / inference-systems lab exists).

## Selection scoring (novelty 3x, feasibility 3x, wow 2x, learning 2x, utility 1x)
- Novelty: 10 (untouched niche, hot in 2026) ×3 = 30
- Feasibility: 9 (pure JS, real tiny in-browser QAT) ×3 = 27
- Wow: 9 (live ternary training + matmul-free animation) ×2 = 18
- Learning: 10 (STE, absmean, outliers, scaling laws) ×2 = 20
- Utility: 8 (memory/energy calculator is genuinely useful) ×1 = 8
- **Total: 103**

## Modules
1. **Ternary Quantizer** — absmean quantization of a weight matrix to {-1,0,+1}; live heatmaps,
   distribution collapse, error + sparsity.
2. **Live QAT Trainer (STE)** — train a real MLP on 2D data in-browser; compare FP32 vs ternary
   (STE) vs binary; live loss, accuracy, decision boundary.
3. **BitLinear Forward Pass** — animated matmul-free layer: RMSNorm → int8 activation quant →
   ternary weights → accumulate by add/subtract only.
4. **Bit-width vs Quality** — measured accuracy of the trained net across FP32→int8→int4→2b→1.58b→1b,
   the 1.58-bit sweet spot.
5. **Memory & Energy Calculator** — model size, footprint, matmul-free energy savings, CPU tokens/sec.
6. **Outliers & Scaling** — why activation outliers break per-tensor quant; per-channel vs per-tensor.

## Stack
Single self-contained `index.html`, zero dependencies, canvas 2D. Vercel static + cleanUrls.
