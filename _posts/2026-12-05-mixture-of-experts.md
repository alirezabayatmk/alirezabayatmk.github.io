---
title: "Mixture of experts, step by step"
date: 2026-12-05 00:06:00 +01:00
tags: [transformers, interactive]
description: "An interactive simulation of a tiny mixture-of-experts language model built like OLMoE: the router, load balancing, training, what the experts learn, and what it costs, with every number computed by a PyTorch script."
image: https://alirezabayatmk.github.io/language-modeling/mixture-of-experts/preview.png
---

[Mixture of Experts](https://alirezabayatmk.github.io/language-modeling/mixture-of-experts/)
is an interactive simulation of a tiny mixture-of-experts language model, built
like OLMoE: a router in every layer sends each token to 2 of 8 small
feed-forward networks, the experts, and the model is trained end to end. Every
number at every step is on screen, and every number in the worked example is
computed by real code.

[![A slide from the simulation: the whole tiny mixture-of-experts model, with a router in each of its two layers sending every token to two of eight experts](https://alirezabayatmk.github.io/language-modeling/mixture-of-experts/preview.png)](https://alirezabayatmk.github.io/language-modeling/mixture-of-experts/)

Most of today's largest language models are mixtures of experts, and the idea
is usually explained in one picture: a router, a few boxes, an arrow to two of
them. The parts that decide whether it works are left out: how the router is
trained when choosing the top 2 has no gradient, why it needs an extra loss to
keep every expert in use, and why a model that computes less per token still
needs memory for all of its weights. Here each of them is worked through with
the actual numbers.

The model is small enough to show in full: 347 sentences about countries and
small sums ("the capital of france is paris.", "3 plus 4 is 7."), a byte-level
BPE vocabulary of 508 tokens, two layers with 8 experts each, and vectors 8
numbers wide. Everything OLMoE has is there: RMS norm, QK-norm and rotary
positions, SwiGLU experts, top-2 routing without renormalization, the
load-balancing loss and the router z-loss.

The 187 slides, in order:

- **Forward pass:** the tokenizer, embeddings, attention with rotary positions,
  then the router: one score per expert, softmax, the top 2, each expert's
  output weighted by its gate value and added.
- **Load balancing:** why a router left alone sends most tokens to a few
  experts, the load-balancing loss and the router z-loss term by term, and real
  runs without them, with capacity limits, and with DeepSeek-V3's bias
  balancing.
- **Backward pass and update:** the gradients through the experts and into the
  router, AdamW, then 2,000 steps of training, with the loss falling from 6.23
  to 0.92 while every expert keeps about an eighth of the tokens.
- **Specialization:** what the experts end up being. Separators, countries,
  numbers and continents each gather on a few experts, but every expert takes
  tokens from both geography and sums: they specialize in kinds of tokens, not
  in topics.
- **Cost:** 14,984 weights stored, 10,376 used per token; the same count for
  OLMoE-1B-7B (6.9 billion stored, 1.3 billion per token); FLOPs, memory, and
  why on a laptop CPU the MoE is slower than a dense model doing 4 times its
  feed-forward FLOPs.
- **Using it:** "the capital of france is" → "paris.", "3 plus 4 is" → "7.",
  and a "Try it" box where the trained model runs in your browser and shows the
  experts of every token.

The model is also compared with two dense twins, one with the same weights per
token and one with the same weights in all, three seeds each: on the toy data,
and again larger, on FineWeb-Edu on a GPU. Both times the MoE reaches the
lowest loss of the three.

All numbers are real. They come from
[`tiny_moe.py`](https://github.com/alirezabayatmk/language-modeling/blob/main/mixture-of-experts/tiny_moe.py),
a 370-line PyTorch script that follows OLMoE (Muennighoff et al., 2024) and
Hugging Face's `OlmoeForCausalLM`. The script sits next to the slides, with the
line that produces what you're looking at highlighted, and running it on a
laptop CPU reproduces the numbers in about 40 seconds. The lamp on each slide
adds the why, the alternatives, what it costs at full scale, and further
reading; there are optional exercises along the way.

It's part of [Language Modeling](https://alirezabayatmk.github.io/language-modeling/),
a collection of interactive simulations and runnable code on how language
models work. The source is [on GitHub](https://github.com/alirezabayatmk/language-modeling).
