---
title: "Named entity recognition before neural networks"
date: 2026-11-29 10:00:00
tags: [nlp, interactive]
description: "A step-by-step simulation of five classic ways to find names in text, from hand-written rules to a CRF, each built on CoNLL-2003 and scored on its test set."
image: https://alirezabayatmk.github.io/language-modeling/named-entity-recognition/preview.png
---

[Named Entity Recognition Before Neural Networks](https://alirezabayatmk.github.io/language-modeling/named-entity-recognition/)
is a step-by-step simulation of five classic ways to find the names of people,
organizations and places in text: hand-written rules, a gazetteer, a hidden
Markov model, a token classifier and a conditional random field. Each one is
built on the CoNLL-2003 training set and scored on its test set, and every
number for the five methods is computed by real code.

[![A slide from the simulation: a conditional random field on the example sentence, a chain of tags where every word gets a score for each tag and every pair of neighboring tags gets a transition score](https://alirezabayatmk.github.io/language-modeling/named-entity-recognition/preview.png)](https://alirezabayatmk.github.io/language-modeling/named-entity-recognition/)

These methods are usually summarized as history before the neural part begins.
But their ideas are still inside today's taggers: BIO tags, entity-level
scoring, the Viterbi search, and the CRF's scores for which tag may follow
which. Here each method is worked through on real data, with its probabilities
on screen, and each is scored the same way, so you can see exactly what every
step up buys.

On the CoNLL-2003 test set (3,453 sentences, 5,648 names), entity-level F1:

- **Hand-written rules (0.48):** nine rules about capital letters, titles and
  context words, and where they break.
- **A gazetteer (0.60):** look up every name seen in training. This is the
  shared task's own baseline; it finds 94% of the names it has seen and none of
  the new ones.
- **A hidden Markov model with Viterbi (0.73):** the trellis worked out on
  screen, and what to do with words never seen in training.
- **A token classifier (0.73):** features of each word and its neighbors, and
  logistic regression. It decides each token alone, and produces 537 tag
  sequences that are impossible, such as a name that continues without having
  started.
- **A conditional random field (0.79):** the same features plus scores for tag
  pairs, trained on whole sentences. No impossible sequences, and the most new
  names found (64%).

Along the way: why names are hard (a university is not a name, *TU Delft* is),
how a model picks up a shortcut from the data (a Reuters dateline starts with a
place, so the CRF learns that the word before a date is a place), and how far
later systems went on the same test set.

All numbers are real. They come from
[`classic_ner.py`](https://github.com/alirezabayatmk/language-modeling/blob/main/named-entity-recognition/classic_ner.py),
a 240-line Python script that builds and scores all five methods; it downloads
CoNLL-2003 (Tjong Kim Sang & De Meulder, 2003) and runs on a laptop CPU in about
two minutes. The example sentences are written for the page. The script sits
next to the slides, with the line that produces what you're looking at
highlighted; the lamp adds the why, the alternatives and further reading, and
there are optional exercises along the way.

It's part of [Language Modeling](https://alirezabayatmk.github.io/language-modeling/),
a collection of interactive simulations and runnable code on how language
models work. The source is [on GitHub](https://github.com/alirezabayatmk/language-modeling).
