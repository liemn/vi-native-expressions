---
license: cc-by-4.0
language:
  - en
  - vi
pretty_name: Native Expressions (English to natural Vietnamese)
size_categories:
  - 1K<n<10K
task_categories:
  - translation
  - text-generation
tags:
  - vietnamese
  - english-learning
  - idioms
  - slang
  - pragmatics
  - parallel-corpus
configs:
  - config_name: default
    data_files: data/expressions.jsonl
---

# Native Expressions: English phrases and what a Vietnamese speaker would say instead

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25181542.svg)](https://doi.org/10.5281/zenodo.25181542)

1,399 everyday English expressions grouped into 108 situations (agreeing, apologising, small talk, office politics, slang and more). Each one comes with its IPA, the Vietnamese line a native speaker would naturally say in the same moment (not a word-for-word translation), when to use it, when to avoid it, and a short two-line dialogue in both languages.

Browse it as cards with audio at **https://byliem.com/native-expressions**. It is also the item pool behind the [Vietnamese AI Benchmark](https://huggingface.co/datasets/liemnguyendl/vietnamese-ai-benchmark) ([results](https://byliem.com/ai-models/vietnamese)).

## Fields

| Field | Description |
|---|---|
| `id` | Stable id |
| `topic`, `topic_en`, `topic_vi` | Situation slug and titles |
| `english` | The English expression |
| `ipa` | IPA transcription (American) |
| `vietnamese` | What a Vietnamese speaker would naturally say in the same situation |
| `vietnamese_alternatives` | Other acceptable Vietnamese lines |
| `meaning_vi` | What the expression means, in Vietnamese |
| `literal_vi` | Literal translation, when it differs from the meaning (may be empty) |
| `register` | `basic`, `native`, `casual`, `slang`, `business`, `british`, `american`, `savage` |
| `tone_vi` | Attitude, in Vietnamese (e.g. lịch sự, châm biếm) |
| `native_score`, `politeness`, `cringe_risk` | 1 to 5 |
| `use_when_vi`, `avoid_when_vi` | Usage notes, in Vietnamese |
| `example_en`, `example_vi` | Two-line dialogue and its Vietnamese version |
| `nsfw` | Contains swearing; 23 rows |
| `url` | Card page on byliem.com |

## How it was made

Topics were drafted with LLMs (`openai/gpt-oss-120b` for most topics, also `llama-3.3-70b-versatile` and `qwen/qwen3.6-27b`), with a separate pass that only rewrites the Vietnamese line to sound natural. Topics then go through an admin queue on byliem.com where a native Vietnamese speaker can edit or reject them; 16 rejected topics and unpublished drafts are not included. Only published, approved rows are in this release.

This is machine-drafted, human-reviewed data, not a gold standard. Expect some stiff Vietnamese lines, a few loose literal translations and occasional British/American IPA mixing. Reports and fixes are welcome via the Community tab or GitHub issues.

Audio is not included.

## License and citation

Data released under **CC BY 4.0**. Please credit and link the source:

```
Liam (byliem.com). Native Expressions: English to natural Vietnamese. December 2026. https://doi.org/10.5281/zenodo.25181542
https://byliem.com/native-expressions
```
