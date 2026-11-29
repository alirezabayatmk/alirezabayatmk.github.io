---
title: "Understanding BERT, one number at a time"
date: 2026-11-29 12:00:00
tags: [transformers, interactive]
description: "A step-by-step simulation of a tiny BERT, from raw text through pretraining to a fine-tuned classifier and sentence vectors, with every number computed by a PyTorch script."
image: https://alirezabayatmk.github.io/language-modeling/understanding-bert/preview.png
---

[Understanding BERT](https://alirezabayatmk.github.io/language-modeling/understanding-bert/)
is a step-by-step simulation of a tiny BERT, built like the real one: from raw
text, through pretraining on both of BERT's tasks, to a fine-tuned classifier
and trained sentence vectors. Every number at every step is on screen, and
every number is computed by real code.

[![A slide from the simulation: the network view of a tiny BERT, with the masked-language-model head on every lane and the next-sentence head on the [CLS] lane](https://alirezabayatmk.github.io/language-modeling/understanding-bert/preview.png)](https://alirezabayatmk.github.io/language-modeling/understanding-bert/)

It is the companion to [Training a Transformer](/blog/2026/11/21/training-a-transformer/),
and it follows the same run step by step. Every slide is marked as the same as
in GPT, changed for BERT, or new, so the difference between a decoder and an
encoder is visible operation by operation instead of summarized in one sentence:
there is no causal mask, every token reads both sides, and the model is trained
to fill in hidden tokens rather than to predict the next one.

The model is small enough to show in full: four two-sentence documents about
countries ("the capital of france is paris", "in france people speak french"),
a WordPiece tokenizer with 95 tokens, two layers with two attention heads each,
and vectors eight numbers wide. Everything a real BERT has is there: sentence
pairs with segment embeddings, the [CLS] and [SEP] tokens, LayerNorm after each
add, both pretraining heads and one summed loss.

The 115 slides, in order:

- **Tokenizer:** how WordPiece builds its vocabulary, and how a sentence pair
  becomes [CLS] A [SEP] B [SEP].
- **Forward pass:** embeddings with positions and segments, attention that reads
  every token, the feed-forward network, and both losses: predicting the 15% of
  tokens that were picked (most of them replaced by [MASK]), and deciding
  whether sentence B follows sentence A.
- **Backward pass and update:** the gradients through every layer and both
  heads, then AdamW, then all 3,000 steps of training, with the loss falling
  from 4.56 to 0.17.
- **Using it:** hide *france* in "the capital of france is paris", followed by
  "in france people speak french", and the model puts 0.89 on *france*; for
  that pair, it puts 0.988 on "B follows A".
- **Fine-tuning:** the pretraining heads replaced by one new layer, trained on
  24 labeled sentences, including its own backward pass. It learns all 24, but
  gets only 5 of 8 held-out sentences right; asking the pretrained model in its
  own fill-in format gets all 8 without a single label.
- **Sentence vectors:** mean pooling, training on sentence pairs, and search.

All numbers are real. They come from
[`tiny_bert.py`](https://github.com/alirezabayatmk/language-modeling/blob/main/understanding-bert/tiny_bert.py),
a 470-line PyTorch script that follows BERT (Devlin et al.) and Hugging Face's
`BertModel`. The script sits next to the slides, with the line that produces
what you're looking at highlighted, and running it on a laptop CPU reproduces
the numbers in about a minute. The lamp on each slide adds the why, the
alternatives, what it costs at full scale, and further reading; there are
optional exercises along the way.

It's part of [Language Modeling](https://alirezabayatmk.github.io/language-modeling/),
a collection of interactive simulations and runnable code on how language
models work. The source is [on GitHub](https://github.com/alirezabayatmk/language-modeling).
