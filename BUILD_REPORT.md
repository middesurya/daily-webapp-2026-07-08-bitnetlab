# BUILD REPORT — BitNetLab (2026-07-08)

## Idea selection
Audited the existing github.com/middesurya profile first (per instruction): ~50 "science/ML concept
lab" webapps already cover optimizers, geometry, SSMs, mech-interp, diffusion, quantum, bio, dynamics.
**Quantization / efficient-inference systems were entirely absent.** Cross-referenced July-2026 trends
(X + Bay Area AI): 1-bit/1.58-bit LLMs (BitNet b1.58) were the #1 GitHub trend in early 2026 and the
efficiency theme dominates 2026 LLM research. Chosen for maximum novelty against the existing corpus +
strong current relevance.

Score (novelty 3x, feasibility 3x, wow 2x, learning 2x, utility 1x): **103** — highest among candidates
(others considered: muP/Tensor-Programs scaling, model merging / task arithmetic, RoPE length-gen).

## What was built
Six-module single-file lab (~60 KB, zero deps):
1. Ternary Quantizer (absmean, live heatmaps + histogram + sparsity)
2. Live QAT Trainer (real in-browser MLP, STE, FP32/1.58b/1b, "Race all 3")
3. Matmul-Free BitLinear (animated add/subtract/skip accumulator, multiply counter)
4. Bit-width vs Quality (PTQ curve + QAT ternary star, the QAT recovery gap)
5. Memory & Energy calculator (size, RAM fit, mem-bound tok/s, energy/MAC)
6. Outliers & Scaling (per-tensor vs per-token int8 activation quant)

## Verification
- Full JS compiled via `new Function()` after every chunk.
- Static check: every `$('#id')` reference resolves to a defined element in all 6 modules.
- jsdom render with canvas stub: all 6 modules `build()` without runtime error; all tabs clickable;
  zero window errors; zero "Module error" notes.
- Numerical: real training run — FP32 100% / ternary 95% / binary 100% on moons; ternarize() gives
  sane scale (~0.5) and ~26% sparsity on uniform weights.

## Build lessons (added to CLAUDE.md)
- Build a large single-file app in `<<'EOF'` (quoted heredoc) chunks so JS template literals / `$` /
  backticks survive verbatim; validate JS after each chunk.
- jsdom + a Proxy canvas-2D stub is a fast, browser-free way to actually execute every module's build()
  and catch runtime ReferenceErrors that pure `new Function()` compilation misses.
- Static "referenced id ∈ defined ids" check per module catches the single most common bug class.

## Ship
- GitHub: github.com/middesurya/daily-webapp-2026-07-08-bitnetlab (public, MIT)
- Vercel: static, `{"cleanUrls": true}`
