# BitNetLab — Interactive 1-bit / 1.58-bit LLM Quantization Laboratory

> **Live:** https://daily-webapp-2026-07-08-bitnetlab.vercel.app
> Part of the daily-webapp LabSeries · built autonomously with Claude Code · 2026-07-08

What if every weight in a language model were just **−1, 0, or +1**? Matrix multiplication becomes
**pure addition** — no multipliers, ~10× less arithmetic energy, and 100B-parameter models that decode
on a laptop CPU. **BitNetLab** is a zero-dependency, in-browser laboratory that shows *how* 1.58-bit LLMs
(Microsoft's BitNet b1.58) actually work — from the quantizer to the memory bill.

Everything trains and runs live in your browser. No pretrained weights, no API calls, no build step.

## The six modules

1. **Ternary Quantizer** — watch a full weight matrix collapse onto {−1,0,+1} via **absmean**
   quantization; see the distribution, the induced sparsity, and the quantization error.
2. **Live QAT Trainer** — train a real MLP on 2-D data in FP32, 1.58-bit and 1-bit and watch the
   decision boundary form. The **straight-through estimator** in action; "Race all 3" reports the
   accuracy gap live.
3. **Matmul-Free BitLinear** — step through one BitLinear neuron and watch the accumulator build with
   **add / subtract / skip** only. Zero multiplies, ever.
4. **Bit-width vs Quality** — post-training-quantize a trained net to every bit width and watch quality
   fall off a cliff below ~4 bits — then see **quantization-aware training** recover it at 1.58 bits.
5. **Memory & Energy** — dial in a parameter count and device; see model size, whether it fits in RAM,
   memory-bound decode speed, and the arithmetic-energy drop.
6. **Outliers & Scaling** — why **activation** outliers break per-tensor int8 quant, and why BitNet keeps
   weights ternary but quantizes activations per-token (the W1.58A8 recipe).

## Why this topic
1-bit / ternary LLMs were the #1 GitHub trend in early 2026 and sit at the center of the Bay-Area
"capability-per-dollar" push toward efficient, on-device inference. This lab makes the mechanism tangible.

## Tech
Single self-contained `index.html`, canvas 2D, no dependencies. Deployed as a Vercel static site.

## Faithfulness / disclaimer
Educational toy implementations of ideas from **BitNet** (Wang et al., 2023), **BitNet b1.58**
(Ma et al., 2024) and the **straight-through estimator** (Bengio et al., 2013). The networks are tiny and
trained on 2-D toy tasks; numbers are illustrative, not benchmark results.

MIT License · © 2026 Surya Midde · https://github.com/middesurya
