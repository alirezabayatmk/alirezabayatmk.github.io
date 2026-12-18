---
title: "Test-time compute, step by step"
date: 2026-12-18 00:06:00 +01:00
tags: [transformers, interactive]
description: "An interactive simulation of spending more computation per question after training: chain of thought, majority vote, pass@k, best of N with a process verifier, search over steps, self-refinement, thinking models and budget forcing, measured on real samples from Qwen models."
image: https://alirezabayatmk.github.io/language-modeling/test-time-compute/preview.png
---

[Test-Time Compute](https://alirezabayatmk.github.io/language-modeling/test-time-compute/)
is an interactive simulation of spending more computation on each question
once training is done: writing the steps out, sampling many answers and voting,
letting a verifier pick, searching over steps, rewriting, and thinking longer.
Every method runs on the same problems, and every number on screen comes from
real samples.

[![A slide from the simulation: the map of where the compute went on GSM8K, with the accuracy of each method placed by answers per question and tokens per answer](https://alirezabayatmk.github.io/language-modeling/test-time-compute/preview.png)](https://alirezabayatmk.github.io/language-modeling/test-time-compute/)

Test-time compute is usually shown as one rising curve: more compute at answer
time, higher accuracy. The curve hides what decides what to do: why a vote
stops improving, what it costs to pick the right answer out of many, and
whether the same compute would have bought more as a larger model. Here each
method is measured on the same problems, in tokens and in FLOPs.

The models are Qwen2.5-0.5B-Instruct and Qwen2.5-1.5B-Instruct, and Qwen3-1.7B,
which can think before it answers or not. Qwen2.5-Math-PRM-7B, a process reward
model with 7.6 billion weights, scores every step of a solution. The problems
are 500 GSM8K test problems and MATH-500, competition problems at five levels
of difficulty. The two Qwen2.5 models drew 64 samples per GSM8K problem and 32
per MATH-500 problem.

The 49 slides, in order:

- **Overview:** three families of test-time compute (a longer answer, more
  answers, a search over partial answers), and one problem answered directly,
  step by step, and 16 times with a vote.
- **Chain of thought:** writing the steps first raises Qwen2.5-0.5B from 5.4%
  to 48.4% on GSM8K, for 319 tokens per answer instead of 8.4.
- **Majority vote:** sampling with a temperature, from
  [Decoding Strategies](https://alirezabayatmk.github.io/language-modeling/decoding-strategies/),
  reading the answer out of the text, and the vote: 44.2% with one sample,
  62.8% with 64. Then an adaptive vote that stops once the samples agree.
- **Metrics:** pass@k and its estimator, worked by hand on 33 right samples of
  64, and two questions behind every result: is a right answer among the
  samples, and does the picker return it? For the 0.5B model, a right answer
  was there for 468 of 500 problems; the vote picked it for 314.
- **Best of N with a verifier:** step scores of real samples (a nonsense step
  gets 0.01), best of N, the weighted vote, and a misread question with fluent
  steps that fools the verifier. On the same 32 samples, the vote gets 62.0%
  and best of N by the weakest step 81.6%.
- **Search over steps:** beam search from Decoding Strategies, now over
  reasoning steps ranked by the verifier. On MATH-500 with N = 16 it reaches
  58.6%, against 51.0% for best of N, but the verifier reads up to 14 times as
  many tokens.
- **Self-refinement:** the model reviews its own answer and rewrites it, with
  no outside feedback; in one example it invents a problem and turns a right
  90 into a wrong 110.
- **Thinking models:** Qwen3-1.7B with thinking on goes from 83.5% to 91.1% on
  GSM8K and from 71.2% to 82.8% on MATH-500, for 6 to 7 times the tokens. At
  every level, its wrong answers come with longer thinking.
- **Budget forcing:** cap the thinking at B tokens: from 17.5% with none to
  90.0% with 8,192, on 200 MATH-500 problems. Appending "Wait" makes the model
  check again, but 5 answers turn right, 5 turn wrong and 190 stay the same.
- **Which method when:** FLOPs per problem (2 × parameters × tokens × samples,
  from [Scaling a Transformer](https://alirezabayatmk.github.io/language-modeling/scaling-a-transformer/)),
  equal compute, what each method bought, the map, and more ways to spend
  compute at answer time.

Three results stand out. The vote levels off because wrong answers agree: on
one problem, 32 of 64 samples count legs instead of pairs of legs and outvote
the 24 right ones; if every wrong answer were different, the vote of 64 would
reach 89.0% instead of 62.8%. Self-refinement cancels out: in its first round
the 0.5B model turns 13 right answers wrong and 10 wrong answers right. And at
equal compute a larger model is worth more on hard problems: 16 votes of the
0.5B model (1.1 × 10¹³ FLOPs) beat one 1.5B answer on MATH-500's easiest level,
81.7% against 76.5%, but not on the hardest, 16.9% against 18.3%, where the
1.5B answer costs 2.1 × 10¹².

All numbers are real. Every sample was drawn with vLLM on one A100, and the
slides show the samples themselves, the votes and the verifier's step scores.
[The code behind the numbers](https://github.com/alirezabayatmk/language-modeling/blob/main/test-time-compute/ttc_code.py)
sits next to the slides, with the lines that produce what you're looking at
highlighted; it is there to be read, not run on its own. Published results,
such as Wei et al. on chain of thought, come with their source. The lamp on
each slide adds how a curve was computed, what a count leaves out, likely
questions and further reading; there are two optional exercises along the way.

It's part of [Language Modeling](https://alirezabayatmk.github.io/language-modeling/),
a collection of interactive simulations and runnable code on how language
models work. The source is [on GitHub](https://github.com/alirezabayatmk/language-modeling).
