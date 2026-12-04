---
title: "Understanding T5, step by step"
date: 2026-12-05 00:05:00 +01:00
tags: [transformers, interactive]
description: "An interactive simulation of a tiny T5 encoder-decoder, from span corruption to answering questions it never saw in fine-tuning, with every number computed by a PyTorch script."
image: https://alirezabayatmk.github.io/language-modeling/understanding-t5/preview.png
---

[Understanding T5](https://alirezabayatmk.github.io/language-modeling/understanding-t5/)
is an interactive simulation of a tiny T5, built like the original: a
SentencePiece tokenizer, pretraining by span corruption, an encoder and a
decoder joined by cross-attention, and fine-tuning that turns the pretrained
model into a question answerer. Every number at every step is on screen, and
every number is computed by real code.

[![A slide from the simulation: the whole tiny T5, with the encoder reading 17 input tokens and the decoder writing 6 target tokens through cross-attention](https://alirezabayatmk.github.io/language-modeling/understanding-t5/preview.png)](https://alirezabayatmk.github.io/language-modeling/understanding-t5/)

It completes the set that began with [Training a Transformer](/blog/2026/11/21/training-a-transformer/)
and [Understanding BERT](/blog/2026/11/29/understanding-bert/). GPT is a
decoder, BERT an encoder, and T5 puts the two together. Every slide is marked as
the same as in GPT or BERT, changed for T5, or new, so what the encoder-decoder
adds is visible operation by operation: the decoder reads the encoder's output
through cross-attention, positions are learned buckets added to the attention
scores instead of vectors added to the tokens, and every task, pretraining
included, is a text in and a text out.

The model is small enough to show in full: 32 short documents, one per country
("the capital of france is paris. in france people speak french. france is in
europe."), a SentencePiece unigram vocabulary of 151 pieces, two encoder and
two decoder layers with two heads each, and vectors 16 numbers wide: 17,072
weights in all.

The 182 slides, in order:

- **Tokenizer and span corruption:** how the unigram model picks its pieces,
  then T5's pretraining task: drop 15% of the tokens in spans of about 3,
  replace each span by a sentinel, and make the target the missing spans.
- **Forward pass:** relative position buckets, the encoder's attention and
  feed-forward layers, the decoder's masked self-attention, cross-attention,
  and the loss on the target tokens.
- **Backward pass and update:** the gradients through both stacks and the
  shared embedding, AdamW, then 8,000 steps of training, with the loss falling
  from 5.14 to 0.025. Drop the end of each fact and the trained model fills in
  96 of 96.
- **Using it:** greedy decoding, one decoder pass per new token, and a "Try it"
  box where the trained model runs in your browser.
- **Fine-tuning:** 72 closed-book questions ("question: what is the capital of
  spain?"), the answer coming from the weights alone. On the 24 questions held
  out of fine-tuning it gets all 24 right; the same fine-tuning without
  pretraining gets 5.
- **Comparison:** BERT, GPT and T5 on the same document: what each reads, what
  each must predict, and what that costs.

All numbers are real. They come from
[`tiny_t5.py`](https://github.com/alirezabayatmk/language-modeling/blob/main/understanding-t5/tiny_t5.py),
a 450-line PyTorch script that follows T5 (Raffel et al., 2020) and Hugging
Face's `T5ForConditionalGeneration`. The script sits next to the slides, with
the line that produces what you're looking at highlighted, and running it on a
laptop CPU reproduces the numbers in about five minutes. The lamp on each slide
adds the why, the alternatives, what it costs at full scale, and further
reading; there are optional exercises along the way.

It's part of [Language Modeling](https://alirezabayatmk.github.io/language-modeling/),
a collection of interactive simulations and runnable code on how language
models work. The source is [on GitHub](https://github.com/alirezabayatmk/language-modeling).
