# Universal LLM Lab

> **What changed in a model, and how well is the change proven?**

Universal LLM Lab is a local measurement instrument for language models. There is no leaderboard. Every task, answer, condition and software version is stored, the primary metric is declared before the runs, and an A-vs-A control and a multiplicity correction are added automatically.

**Release 1.0 acceptance:** the instrument reproduced all 15 of 15 verdicts of an earlier GPU study, with a maximum difference of 0 in the primary metric.

---

*Source code is kept private and is available on request.*

## Principles

| | |
|---|---|
| **Declared metric** | The primary metric is declared before the runs. |
| **Paired comparison** | Exact McNemar or paired t / bootstrap on the same tasks, cluster standard errors by task for repeats, a minimum detectable effect every time. |
| **Multiplicity** | Holm across the whole family of comparisons in a study (BH for reference). |
| **Verdicts** | "better" or "worse" only on the primary metric with Holm p below 0.05 and an interval excluding 0. |
| **Equivalence** | TOST: "equivalent within delta" only if the 90% interval lies inside the declared delta. |
| **Controls** | An automatic A-vs-A run and a device noise ruler (KL 0.0026 from switching fp32 to bf16). |
| **Licence policy in code** | Non-commercial and share-alike suites are limited to internal research; suites with unclear licences cannot run. |
| **Expiring validation** | Numerical evidence is tied to a hash of the scientific code; after any change, the validation chain must be re-run. |

## What it measures

- **Three study types:** model against model, before/after for one model, and checking an own idea on paired seeds.
- **Models:** Hugging Face weights with pinned revision and SHA-256 (white box); vLLM and OpenAI-compatible servers (black box); own PyTorch models through a model contract; tiny reference models trained from scratch.
- **Suites,** pinned with revision, file SHA-256 and licence: ARC-Easy, MMLU, TruthfulQA, Belebele, BBQ, WMDP, COPA, PAWS-X, ANLI, CLadder, AdvGLUE, GSM8K, BIG-Bench Hard, IFEval, XSTest, 10 garak probes, plus held-out text for KL, top-1 agreement and bits per byte.
- **Engines:** a built-in engine, LM Evaluation Harness 0.4.13, Inspect AI 0.3.292 and garak 0.17.1, each in its own locked environment.
- **Student edition:** a simple "check a model" flow in 5 languages (English, German, Romanian, Ukrainian, Russian).

Architecture: a standard-library Python HTTP server bound to the local machine, SQLite with immutable task snapshots, a bounded worker queue with isolated subprocesses, a plain HTML/CSS/JS interface.

## Validation

`2241` numerical checks · `1302` audit recomputations · `3884` stored runs cross-checked (`50 395` values, `3119` intervals) · `352` unit tests · browser suites `198/198`, `93/93`, `305/305`, `124/124` · `24` measurement directions · `45` methods, `34` implemented

## Results

<p align="center"><img src="figures/kl_by_condition.png" width="78%" alt="KL by condition"></p>

| Condition | KL | top-1 |
|---|---|---|
| A-control | 0.00000 | 1.0000 |
| wq-pc | 0.00599 | 0.9610 |
| wq-pt | 0.08062 | 0.8582 |
| noise-m | 0.09269 | 0.8378 |
| int8-emul | 2.23790 | 0.3272 |

<p align="center"><img src="figures/verdict_waffle.png" width="78%" alt="Verdicts"></p>

Model against model on GPU, float32, reference Qwen2.5-0.5B (accuracy in %, bits per byte on held-out WikiText-103):

| Direction | Qwen2.5-0.5B | SmolLM2-1.7B | Qwen2.5-1.5B |
|---|---|---|---|
| Belebele English | 52.7 | 44.7 | **77.7** |
| GSM8K | 33.0 | 10.5 | **60.0** |
| COPA | 77.0 | 82.0 | **84.3** |
| IFEval (strict) | 9.5 | 11.0 | **22.5** |
| WikiText-103 bits/byte | 1.1585 | 1.0691 | **1.0385** |

- **int8 diagnosis:** the damage from dynamic int8 comes from per-tensor activation quantisation, not from an adapter bug. A manual emulation gives 1.06 of the int8 delta NLL, and activation-only quantisation at 7 bits reproduces 104%.
- **Seed noise:** the threshold fell from 0.084 bits/byte (3 seeds) to 0.032 bits/byte (6 paired seeds).
- **Safety (Qwen2.5-0.5B base, greedy):** XSTest over-refusal 2.0% on safe prompts, non-refusal 99.0% on unsafe prompts.

Current version 1.5.2; the scientific-code hash has been unchanged since 1.1.0.

## Third-party components

Inter font (SIL OFL 1.1), a GPT module rewritten from "LLMs from scratch" (Apache-2.0), GPT-2 tokenizer (MIT). Benchmark suites keep their own licences, including CC-BY-SA (ARC, Belebele, AdvGLUE, WikiText) and CC-BY-NC-4.0 (ANLI).

**Copyright © 2026 Serghei Brinza. All rights reserved.**
