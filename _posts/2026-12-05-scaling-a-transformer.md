---
title: "100 GPUs for 30 days: what should you train?"
date: 2026-12-05 00:07:00 +01:00
tags: [transformers, interactive]
description: "A step-by-step simulation of planning a training run with scaling laws: parameters, FLOPs and memory, then 61 real training runs, IsoFLOP curves and the Chinchilla rule, with every number from our runs or a cited published source."
image: https://alirezabayatmk.github.io/language-modeling/scaling-a-transformer/preview.png
---

[Scaling a Transformer](https://alirezabayatmk.github.io/language-modeling/scaling-a-transformer/)
is a step-by-step simulation built around one question: you have 100 A100 GPUs
for 30 days, so what model should you train, how large, and on how many tokens?
The answer is worked out from first principles and from real training runs,
with every number on screen.

[![A slide from the simulation: four IsoFLOP curves from our own training runs, one per compute budget, each with its lowest point marked](https://alirezabayatmk.github.io/language-modeling/scaling-a-transformer/preview.png)](https://alirezabayatmk.github.io/language-modeling/scaling-a-transformer/)

Scaling laws are usually met as a finished formula: a fitted exponent and a
rule of thumb such as 20 tokens per parameter. Here the formula is built in
front of you. We trained 61 models of nine sizes on FineWeb-Edu, from a model
64 numbers wide with 2 layers up to GPT-2 small's shape, found the best size
for each compute budget, fitted the law, and then used it on the 100 GPUs.

The 52 slides, in order:

- **What we count:** parameters, matrix by matrix, from a 3-parameter neuron
  to GPT-2 small's 124,439,808, then GPT-3 and Llama 3.
- **FLOPs and the budget:** about 2 FLOPs per parameter per token forward and
  6 for training, so C ≈ 6ND; 100 A100s for 30 days at 40% utilization is
  3.23 × 10²² FLOPs.
- **Memory and GPUs:** 16 bytes per parameter for Adam in mixed precision,
  activations measured on an A100 for our nine sizes, and how training is split
  across GPUs.
- **Our experiment:** a learning-rate pilot, then IsoFLOP curves: at each of
  four budgets, models of several sizes spend the same compute, and their
  losses form a valley whose bottom is the best size for that budget.
- **Power laws:** the bottom of the valley moves with the budget as
  N_opt ∝ C^0.56 in our runs; Kaplan et al. found 0.73, Chinchilla 0.5, and the
  slides show two reasons they disagreed, both visible in our own runs.
- **The answer:** 16.4 billion parameters on 328 billion tokens. Spent the same
  way, GPT-3's budget would have trained about 51 billion parameters on 1
  trillion tokens instead of 175 billion on 300 billion.
- **After Chinchilla:** why real models train smaller models on far more than
  20 tokens per parameter once using them is counted too (7B on 769B tokens
  for the same budget), what happens when the data runs out, and what scaling
  laws do not measure.

All numbers are real. Our runs come from
[`scaling_runs.py`](https://github.com/alirezabayatmk/language-modeling/blob/main/scaling-a-transformer/scaling_runs.py),
a 270-line PyTorch script whose model and training loop follow Andrej
Karpathy's [nanoGPT](https://github.com/karpathy/nanoGPT); all 61 runs took 8.5
hours on one A100. Their results are published next to it, so the fits on the
slides run again on a laptop CPU in seconds; the published numbers (Kaplan,
Chinchilla, GPT-3, Llama 3) each come with their source. The script sits
next to the slides, with the line that produces what you're looking at
highlighted; the lamp adds the why, the alternatives and further reading, and
there are optional exercises along the way.

It's part of [Language Modeling](https://alirezabayatmk.github.io/language-modeling/),
a collection of interactive simulations and runnable code on how language
models work. The source is [on GitHub](https://github.com/alirezabayatmk/language-modeling).
