---
title: "Efficient inference, step by step"
date: 2026-12-18 00:07:00 +01:00
tags: [transformers, interactive]
description: "An interactive simulation of why generating text is limited by memory and of nine ways to make it cheaper, from the KV cache and batching to speculative decoding, GQA, MLA and quantization, worked out on a tiny GPT and measured on Qwen2.5 models on one A100."
image: https://alirezabayatmk.github.io/language-modeling/efficient-inference/preview.png
---

[Efficient Inference](https://alirezabayatmk.github.io/language-modeling/efficient-inference/)
is an interactive simulation of why generating text is limited by memory, and
of nine ways to make it cheaper. Each method is worked out on a tiny GPT, with
every number on screen, and then measured on Qwen2.5 models on one A100 GPU.

[![A slide from the simulation: one decode step with the KV cache, where the new token adds one row of q, k and v, and the stored K and V of both blocks of the tiny GPT do the rest](https://alirezabayatmk.github.io/language-modeling/efficient-inference/preview.png)](https://alirezabayatmk.github.io/language-modeling/efficient-inference/)

A reasoning answer is hundreds of tokens long, and every token is one more pass
through the model. Inference cost is usually explained in FLOPs. What that
leaves out is that a decode step is limited by reading memory, not by
arithmetic: at batch 1, reading the 15.23 GB of Qwen2.5-7B's weights takes
9.8 ms, the arithmetic 201 times less, and the measured step 12.2 ms. Almost
every method on the page either reads fewer bytes per token or makes more
tokens per read.

The worked examples use the tiny GPT of
[Training a Transformer](https://alirezabayatmk.github.io/language-modeling/training-a-transformer/),
with its trained weights: two blocks, vectors 8 numbers wide, 2,160
parameters, completing "the capital of france is" with "paris". It is small
enough to show its whole KV cache, every score and every rounded weight. The
measurements use Qwen2.5-0.5B, 1.5B and 7B on one A100, with Hugging Face
Transformers and vLLM, mostly on GSM8K problems.

The 76 slides, in order:

- **Overview:** prefill and decode, why a pass without a cache repeats the
  whole past, and the nine methods sorted by what they change.
- **KV cache:** one decode step with the cache, number by number (4,432 FLOPs
  instead of 31,024, the same logits up to rounding); 57,344 bytes per token for Qwen2.5-7B,
  measured in GPU memory and equal to the formula to the byte.
- **Batching:** bytes against FLOPs, the A100's roofline with its ridge at 201
  FLOPs per byte, step times from batch 1 to 256, then static against
  continuous batching.
- **Paged attention:** the cache in blocks with a page table per request; in
  vLLM on our GPU, 828 GSM8K requests fit instead of 78.
- **Prefix caching:** requests with the same start share its cached blocks; the
  first token comes sooner, decoding stays the same.
- **FlashAttention:** why the n × n scores cost bytes, and the online softmax:
  two tiles of keys give exactly the output of one softmax.
- **Speculative decoding:** the accept rule min(1, p / q) and the redraw from
  max(0, p − q), worked on a tiny draft and target; why the output follows the
  target exactly; then Qwen2.5-0.5B drafting for Qwen2.5-7B, and vLLM timings.
- **MQA and GQA:** query heads sharing key and value heads, tiny variants with
  three seeds each, the GQA paper's T5-XXL results, and uptraining.
- **MLA:** DeepSeek's latent cache, the absorbed query that needs no rebuilt
  keys, and 576 cached numbers per token and layer instead of 32,768.
- **Quantization:** int8 and int4 worked on one row of weights, how many bits
  the tiny GPT needs, Qwen2.5-7B in 8 and 4 bits, and the KV cache in 8 bits.
- **Which method when:** time to the first token, time per output token and
  throughput; every method with what was measured or checked for it; serving on several
  GPUs; and the methods beyond this page.

A few results stand out. A step of 64 requests takes 1.3 times as long as a
step of one, so the GPU makes 49 times the tokens per second. Continuous
batching finishes the same 512 requests 2.14 times faster than static batching.
Speculative decoding gives 1.5 times the tokens per second at batch 1, with a
small draft model and with a draft that only copies earlier text. fp8 weights
make Qwen2.5-7B 1.61 times faster at batch 1 but slower for 300 requests at
once, because the A100 has no fp8 arithmetic. Rounding the cache to fp8 without
scales raises the perplexity from 3.03 to 26.7; int8 with one scale per token
and head keeps it at 3.10. And DeepSeek-V3 caches 4.66 times less per token
than Llama 3 70B: 9.21 GB instead of 42.95 GB for one request of 131,072
tokens.

All numbers are real. The tiny model's come from
[`tiny_infer.py`](https://github.com/alirezabayatmk/language-modeling/blob/main/efficient-inference/tiny_infer.py),
a 252-line PyTorch script built on Andrej Karpathy's
[nanoGPT](https://github.com/karpathy/nanoGPT); it reuses the tiny GPT of
Training a Transformer and runs on a laptop CPU in about 3 minutes. The Qwen2.5
numbers come from our own runs on one A100 with Hugging Face Transformers and
vLLM 0.34; published numbers each come with their source. The script sits next
to the slides, with the lines behind the tiny model's numbers highlighted; the
lamp ("More") on each slide adds the why, the terms and further reading, and
there are optional exercises along the way.

It's part of [Language Modeling](https://alirezabayatmk.github.io/language-modeling/),
a collection of interactive simulations and runnable code on how language
models work. The source is [on GitHub](https://github.com/alirezabayatmk/language-modeling).
