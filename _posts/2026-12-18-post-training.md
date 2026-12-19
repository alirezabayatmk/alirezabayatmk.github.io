---
title: "Post-training, step by step"
date: 2026-12-18 00:08:00 +01:00
tags: [transformers, interactive]
description: "An interactive simulation of how a base model becomes an assistant, followed on OLMo 2 1B and one grade-school math problem: SFT, LoRA, DPO and RL with GRPO, each run for real, with every number on screen."
image: https://alirezabayatmk.github.io/language-modeling/post-training/preview.png
---

[Post-Training](https://alirezabayatmk.github.io/language-modeling/post-training/)
is an interactive simulation of how a base model becomes an assistant. It
follows one real model, OLMo 2 1B, and one math question through supervised
fine-tuning, LoRA, DPO and reinforcement learning with GRPO. Each method gets
its formula, one training step on the example with every number on screen, and
a real training run.

[![A slide from the simulation: the nine checkpoints of OLMo 2 1B compared in the evaluation, as a tree from the base model through supervised fine-tuning, LoRA, DPO and GRPO to Ai2's published SFT, DPO, RLVR and Instruct checkpoints](https://alirezabayatmk.github.io/language-modeling/post-training/preview.png)](https://alirezabayatmk.github.io/language-modeling/post-training/)

Post-training is usually explained as a pipeline diagram: SFT, then preference
tuning, then RL, with a loss formula under each box. What happens inside the
network is left out. Which tokens count in the loss, and why the prompt does
not? Why does LoRA's A get no gradient at the first step? What does DPO's
frozen reference actually contribute? Where does GRPO's baseline come from,
and what does a group of answers that are all right teach? Here each of these
is worked through on a model with 1.48 billion weights, down to single
weights of one matrix.

The model is OLMo-2-0425-1B: 16 blocks, 1,484,916,736 weights, with its
pretraining checkpoints published by Ai2. The example is the same in
every chapter: Ashley's pizza problem from GSM8K's test set, a $15 pizza and a
tip of 1/5 of it. The right answer is 18. The data is real too: 16,000
conversations from the Tülu 3 SFT mixture, 8,192 pairs from Ai2's OLMo 2 1B
preference mix, and GSM8K's training problems for RL.

The 172 slides, in order:

- **Overview (2):** the plan, and the question: what should OLMo answer?
- **Base model (30):** OLMo 2 1B part by part, one forward pass, backward pass
  and AdamW update on one sentence, the loss at Ai2's published pretraining
  checkpoints falling from 11.93 to 2.49 over 4 trillion tokens, and what that
  costs. It ends with a part-by-part comparison with the tiny GPT of
  [Training a Transformer](https://alirezabayatmk.github.io/language-modeling/training-a-transformer/):
  what only grew, and what is built differently.
- **SFT data (6):** a prompt and the answer we want, the chat template, labels
  of −100 so that only answer tokens count, and the two masks.
- **Base performance (4):** the base model on the plain question. Greedy
  decoding invents a $2.50 delivery fee and answers 5.50; tuned sampling ends
  with 18 in 14 of 32 draws.
- **SFT (22):** one step on the worked solution, through W_q of block 9:
  teacher forcing, the loss on the 49 answer tokens, the gradient, clipping
  from a length of 27.47 down to 1, and AdamW. Then the 1,000-step run and its
  memory.
- **LoRA (42):** rank, A random and B zero so the model starts unchanged, why
  A gets no gradient at step 1, 112 adapters with 12,058,624 trained numbers
  (0.81% of the model), why 123 times fewer trained numbers is not 123 times
  faster, merging back into W₀, and the run against full fine-tuning.
- **DPO data (5):** a preference pair, one raw row of Ai2's mix (labeled by an
  LLM judge, not by people), the template and the batching.
- **DPO (23):** Ai2's SFT model answers the pizza problem with 3, the tip
  alone, with p = 0.99999. One step on a right and a wrong answer turns the
  margin from −0.0253 to 0.0498. Then the frozen reference in memory, and the
  128-step run.
- **RL data (5):** a prompt and a checker instead of an answer to copy; the
  checker's rule; why groups whose 8 answers all score the same teach nothing.
- **RL (26):** REINFORCE, PPO and GRPO; a reward model trained on preference
  pairs that barely tells right from wrong on this problem (4.46 on average
  for both in the group of 8); one GRPO step on a group of 8 answers, 5 right and 3
  wrong; PPO's clip; and the 120-step run.
- **Evaluation (7):** nine checkpoints, each answering the question 32 times,
  majority vote, what the numbers can and cannot tell, and the three ways of
  teaching side by side.

Some results. One SFT step at the peak learning rate lowers the example's loss
from 0.99 to 0.28; over 1,000 steps the held-out loss goes from 1.250 to
1.095, and LoRA reaches 1.109 while training 0.81% of the numbers. DPO's
128 steps raise the share of held-out pairs ranked the right way from 44.5% to
64.5%, but the pizza problem does not move: the greedy answer stays 3. The 120
GRPO steps raise greedy accuracy on 200 GSM8K test problems from 0.575 to
0.655. At the end, all nine checkpoints, ours and Ai2's, take the same test:
10 of 32 right for the base model, 18 and 23 after our two SFT runs, 12 for
Ai2's SFT model and 13 after our DPO, 16 for Ai2's DPO model and 23 after our
GRPO, 21 and 22 for Ai2's RLVR and Instruct models. The slides say what this
can tell: SFT made the largest difference, GRPO perhaps helped (the ranges
touch), and DPO shows no change on this problem. They also say what it cannot
tell: which method is best. The runs start from different checkpoints and use
different data, and it is one problem, 32 samples and one seed per run.

All numbers are real. They come from real training runs of OLMo 2 1B: full
fine-tuning and LoRA from the base model, DPO from Ai2's SFT checkpoint and
GRPO from Ai2's DPO checkpoint, so each run starts where Ai2's pipeline stood.
Ai2's released checkpoints are measured the same way. Next to the slides is
[`post_training.py`](https://github.com/alirezabayatmk/language-modeling/blob/main/post-training/post_training.py),
191 lines that write out the operations behind the slides one per line:
generation, SFT, LoRA, DPO and GRPO with PyTorch and transformers. It is meant
to be read next to the slides, and the code panel shows the lines that compute
each step. The lamp ("More") adds details, common settings from papers and
libraries, and further reading.

It's part of [Language Modeling](https://alirezabayatmk.github.io/language-modeling/),
a collection of interactive simulations and runnable code on how language
models work. The source is [on GitHub](https://github.com/alirezabayatmk/language-modeling).
