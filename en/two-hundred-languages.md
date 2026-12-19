---
layout: "article"
lang: "en"
slug: "two-hundred-languages"
title: "Two Hundred Languages Are Not the World: Machine Translation and the Languages Nobody Buys In"
desc: "Machine translation has genuinely improved in ten years. The question for your language is not whether it improved, but whether you are in it."
available: [ar, en]
permalink: "/en/two-hundred-languages.html"
---

![Two hundred languages are not the world](/assets/uploads/en-02-languages-card.png)

Machine translation has genuinely improved in ten years. But the question that concerns your language is not "has it improved?" It is "did you get in?"

In 2016 Google published a paper on its neural machine translation system (GNMT), describing a move from phrase-based translation to a deep network with eight encoder and eight decoder layers (arXiv:1609.08144). The paper itself admits two problems: computational cost, and difficulty with "rare words". In 2017 came "Attention Is All You Need", which changed the architecture everything is built on (arXiv:1706.03762).

Five years later, in 2022, Meta announced a single model translating between 200 languages (https://ai.meta.com/blog/nllb-200-high-quality-machine-translation/). In 2026 machine translation is good enough for millions of people to use daily at work, in study and in travel, and poor enough that review is always advised when the text is binding.

## What "200 languages" means

The number looks large. But the world has 7,170 languages in use, and about 44% of them are threatened (Ethnologue, https://www.ethnologue.com/insights/how-many-languages/). A model covering 200 languages covers under 3% of the world's languages. The remaining 97% are absent not only from machine translation but from the whole digital infrastructure: not enough blogs, not enough indexed text, no parallel dictionaries, no native speakers in the loop.

A paper at the 2020 meeting of the Association for Computational Linguistics puts it precisely: "a very small number of the world's over 7000 languages are represented in the rapidly advancing language technologies and applications" (Joshi et al., 2020, https://www.aclweb.org/anthology/2020.acl-main.560/). The paper goes further than counting: it questions the claim that models are "language agnostic", because resources themselves are unevenly distributed — a model learns what it was taught, and abundance follows power.

## Three risks: one documented, two hypotheses

The documents do not say that machine translation kills languages. What they support can be arranged as three risks: the first documented, the second and third declared as hypotheses.

**First, documented: absence of representation.** A language that does not enter the corpus does not enter the output, or enters distorted. This is a statistical result, not a value judgement: a model learns from repetition, and what does not repeat is not learned. The C4 documentation paper notes that filtering "disproportionately removes text from minority individuals and communities" (Dodge et al., 2021, arXiv:2104.08758).

**Second, a hypothesis: flattening.** When a small language is translated through a model trained mainly on English, the output tends toward English structure and vocabulary. The point is not that the translation is wrong, but that every successful translation becomes an argument for the dominant form: the writer sees their text as "better" when it resembles English, and writes in English first next time.

**Third, a hypothesis: extinction through use.** A language stays alive while it is used in real situations — the market, the court, the school, the letter to an administration. When a machine can perform those situations on the speaker's behalf, the number of situations in which the speaker must use their language falls. The language does not die at once; the functions that kept it alive are removed one by one.

## Arabic between coverage and representation

Arabic is a useful case because it is not a small language: over 400 million speakers, a vast written tradition, a large digital presence. Yet it has a particular position in these systems.

Standard Arabic is relatively well represented. The dialects — Moroccan, Egyptian, Gulf, Levantine — are far less so, though millions of people write and speak nothing else. The practical result is that a model understands and writes the standard, stumbles in the dialect, or renders it into an artificial standard that strips it of its social position.

The second effect is deeper: when a Moroccan writer is asked to write "in Arabic" for a model or a platform, what is likely to be accepted, understood and ranked in search results is standard Arabic written in a particular way. The dialect, where real things are said, stays outside the corpus and weakens — not because anyone forbade it, but because nobody collected it.

## Translation is not neutral

Human translation was always negotiation: the translator decides what is lost and what is kept, knows they are doing it, and signs it. Machine translation does the same, without knowing, and without signing.

So the most important question in this chapter is not technical: who decides what gets translated? In the market, the decision is taken by whoever pays. Models are optimised on what is measured, what is measured is what has evaluation data, and what has evaluation data is what matters to whoever holds the money. Languages that matter to nobody are not measured; what is not measured is not improved; what is not improved is left to those who do not care.

This is not a conspiracy; it is market structure. But its effect on language is harsher than on any other commodity, because language is not a good to be consumed but a vessel in which human experience is kept. When the vessel narrows, it is not only what is said that narrows, but what can be said.

## Three figures nobody publishes

Companies say their model supports "more than 100 languages". This is usually true, and says nothing about quality, quantity, or the kind of text. Three things are usually unpublished: the number of tokens available per language in training, the ratio of original to translated text in that language, and per-language results rather than averages.

The difference between these is not a technical detail. A language trained on translated text learns the patterns of translation, not of writing. A language trained on a small quantity loses precision in rare topics, and rare topics are usually the local ones: law, custom, religion, folk medicine.

---

**From the book and its companion volumes:**

- The study, *The Word Without a Speaker: Artificial Intelligence and the Fate of Human Language* — [payhip.com/b/DGt01](https://payhip.com/b/DGt01)
- Workbook: 43 exercises in close reading, source verification and writing — [payhip.com/b/9aXwK](https://payhip.com/b/9aXwK)
- Reading and Discussion Guide — [payhip.com/b/rSYAx](https://payhip.com/b/rSYAx)
- Study Pack: timeline, glossary and references — [payhip.com/b/J6Yt5](https://payhip.com/b/J6Yt5)
- Arabic edition of the study — [payhip.com/b/d8rFw](https://payhip.com/b/d8rFw)
- Arabic study pack — [payhip.com/b/J1UDs](https://payhip.com/b/J1UDs)
