---
title: "Decoding strategies, step by step"
date: 2026-12-18 00:05:00 +01:00
tags: [transformers, interactive]
description: "An interactive simulation of how a language model turns next-token probabilities into text: greedy decoding, beam search, sampling, top-k, top-p and min-p, penalties, stopping and constraints, on a tiny GPT that runs in the page and on Qwen2.5-0.5B."
image: https://alirezabayatmk.github.io/language-modeling/decoding-strategies/preview.png
---

[Decoding Strategies](https://alirezabayatmk.github.io/language-modeling/decoding-strategies/)
is an interactive simulation of how a language model turns its next-token
probabilities into text, one token at a time. Each decoding rule gets its own
chapter, every number at every step is on screen, and the small model runs in
the page, so every probability is computed as you watch.

[![A slide from the simulation: beam search with two beams on the tiny GPT, every candidate scored by its log-probability; at the sixth step both beams finish, and japanish beats japanese](https://alirezabayatmk.github.io/language-modeling/decoding-strategies/preview.png)](https://alirezabayatmk.github.io/language-modeling/decoding-strategies/)

The same model can loop, write a quiz, or tell a fluent story, depending only
on the rule that picks its tokens. Decoding is usually explained as a list of
settings: a temperature, a top-p, a number of beams. What is left out is what
each one does to a real distribution. Greedy can miss the most likely text, the
most likely text can be wrong, and on an open prompt the most likely texts are
not good texts. Here each of these is shown with the actual numbers.

There are two models. The first is the tiny GPT of
[Training a Transformer](https://alirezabayatmk.github.io/language-modeling/training-a-transformer/),
trained on 8 sentences ("the capital of japan is tokyo", "in italy people speak
italian"), with 57 tokens and 2,160 weights: small enough to show every step of
a search. The second is Qwen2.5-0.5B, a real base model with 0.49 billion
weights, on an open prompt: "The museum was quiet in the morning. The first
visitors".

The 48 slides, in order:

- **Overview:** which rule suits which task, the decoding loop, the two models,
  and one step of softmax.
- **Greedy:** on "in japan people speak" it writes "japanese". At "jap an" it
  takes e (0.523) over is (0.442), but is starts the more likely text. Qwen,
  greedy, writes "The museum was closed for the day." 7 times, each copy more
  likely than the last.
- **Beam search:** an exact search that finds the most likely text in 67
  forward passes, then two beams step by step, 114 candidates per step. Every
  K ≥ 2 finds "japanish". On Qwen, 4 and 8 beams end the loop but write a math
  word problem and a multiple-choice quiz, and 8 beams take 8.2 times as long
  as greedy.
- **Sampling and temperature:** 20 samples drawn in the page, counted against
  their exact probabilities, and a Qwen sample at T = 1 that turns into a
  grammar exercise, then Chinese.
- **Top-k, top-p, min-p:** on a peaked step made flat by T = 2, top-p 0.9 keeps
  6 tokens, 5 of them wrong starts; min-p 0.1 keeps 2.
- **Penalties and stopping:** a repetition penalty of 1.2 ends Qwen's loop, but
  the text jumps to an exam question in Chinese; then an end token, a stop
  string, a token limit.
- **Constraints:** with the answer limited to a list of languages, "is" is
  forbidden at "jap an", and the answer is "japanese"; then JSON and grammars.
- **Which rule when:** likely is not good; a question with one right answer,
  which sampling misses 3 times in 7; the defaults real models ship; one step
  with every control, in `generate()`'s order; a vote over the 20 samples.

The most striking result is "japanish". It is the tiny model's most likely
text (P = 0.2439, against 0.2356 for greedy's "japanese"), yet it is not a
word and not in the training data: the start of "japanese" and the end of
"spanish". A better search gives a worse answer. The vote at the end is one
way out: "japanese" gets 6 votes, "japanish" 5, and a check against real words
removes "japanish". [Test-Time Compute](https://alirezabayatmk.github.io/language-modeling/test-time-compute/)
picks up from there, on real math problems.

All numbers are real. Every rule is in
[`decoding.py`](https://github.com/alirezabayatmk/language-modeling/blob/main/decoding-strategies/decoding.py),
a 200-line PyTorch script that loads the trained tiny GPT and reproduces the
slides' numbers on a laptop CPU in a few seconds; the page computes the same
numbers in your browser and checks them against it. Qwen's texts were recorded
with Hugging Face's `generate()` and are marked as recorded. The script sits
next to the slides, with the line that produces what you're looking at
highlighted; the lamp ("More") on each slide adds the why, the variants and
what real libraries do, and there are optional exercises along the way.

It's part of [Language Modeling](https://alirezabayatmk.github.io/language-modeling/),
a collection of interactive simulations and runnable code on how language
models work. The source is [on GitHub](https://github.com/alirezabayatmk/language-modeling).
