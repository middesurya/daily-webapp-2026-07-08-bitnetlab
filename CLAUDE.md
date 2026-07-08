# CLAUDE.md — daily-webapp build memory (BitNetLab, 2026-07-08)

## Collection identity
github.com/middesurya hosts a LabSeries: interactive, single-file, zero-dependency HTML "labs" that make
a cutting-edge ML/science concept tangible (6 tabbed modules, canvas 2D, dark theme). ~50 topics already
built — ALWAYS audit the profile first and pick an UNCOVERED niche.

## Covered so far (do NOT repeat)
optimizers (muon, thermotrain, TTT, grokking, MoE, specdecode, reasonforge), geometry (hyperbolic,
tropical, geometric-algebra, info-geo, topo, sheaf, conformal, koopman), dynamics (bifurcation,
criticality, fluctuation, renorm, free-energy, thermocomp), architectures (mamba/SSM, KAN, liquid,
hopfield, JEPA/world-model, diffusion-LM, latent-reasoning, circuit-tracing, superposition, VSA, SNN,
photonic, memristor), bio (protein-LM, gene-circuits, morphogenesis, crystals), quantum (QEC), plus
causal, symreg, flow-matching, PINN, evo-algos, emergent-comm, gaussian-splat, neurosym.
**2026-07-08 added: quantization / efficient inference (BitNetLab).**

## Still-open niches for future days
muP / Tensor-Programs hyperparameter transfer · model merging / task arithmetic (mergekit) ·
RoPE / positional-encoding length generalization · KV-cache compression / attention sinks ·
sparse/linear attention · speculative *sampling* variants · mixture-of-depths / early exit ·
scaling laws / Chinchilla · Platonic Representation Hypothesis / cross-model alignment · sparse
autoencoders (SAE dictionaries) as a standalone lab.

## Reusable design system
CSS vars (--bg/--panel/--line/--ink/--mut/--acc/--acc2/--acc3), sticky `nav.tabs`, JS module registry
(`reg({id,tab,num,build(root)})`) with lazy per-tab build, `.card`/`.ctl`/`.seg`/`.stat`/`.bars`/`.note`
components, `mulberry32` seeded RNG + `gauss()`, `hidpi(canvas,w,h)` for crisp canvas. Keep it one file.

## Build lessons (append-only)
1. Static HTML apps: embed data inline; never fetch(). vercel.json = {"cleanUrls": true}. Always
   `vercel --yes --prod --token "$VERCEL_TOKEN"`. HTTPS git remotes (multi-account SSH conflicts).
2. Assemble big files in quoted heredocs (`<<'EOF'`) so `$`, backticks, and `${}` template literals are
   preserved. Validate with `new Function(js)` after EVERY chunk.
3. Verify without a browser: (a) static check that every `$('#id')`/`querySelector('#id')` in a module
   resolves to an `id="..."` in that module's template; (b) jsdom + Proxy canvas-2D stub to actually run
   each module's build() and click every tab — catches ReferenceErrors compilation misses.
4. For "live training" modules keep the net tiny ([2,H,H,2]), use Adam on latent weights, and the STE:
   forward with quantized weights, backprop as if the quantizer were identity. It really learns.
