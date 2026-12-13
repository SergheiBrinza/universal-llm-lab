# Universal LLM Lab

Universal LLM Lab is a local measurement instrument for language models. It answers one question: what changed in a model, and how well is the change proven. There is no leaderboard. Every task, answer, condition and software version is stored, the primary metric is declared before the runs, and an A-vs-A control and a multiplicity correction are added automatically. In the release 1.0 acceptance study, the instrument reproduced all 15 of 15 verdicts of an earlier study, with a maximum difference of 0 in the primary metric.

## In short

- 24 measurement directions and 45 methods in the registry, 34 of them implemented.
- 2241 numerical checks, plus 1302 audit recomputations and a cross-check of 3884 stored runs (50 395 values, 3119 intervals).
- Model-vs-model study on GPU in float32: Qwen2.5-1.5B is better than the Qwen2.5-0.5B reference on 15 of 20 comparisons and worse on 0.
- Release 1.5.2 test results: 352 unit tests pass (20 skipped), browser suites 198/198, 93/93, 305/305 and 124/124.

<p align="center"><img src="figures/verdicts.png" width="85%" alt="Verdict counts of three models against the Qwen2.5-0.5B reference."></p>
<p align="center"><em>Verdict counts of three models against the Qwen2.5-0.5B reference.</em></p>

## What it does

- **Three study types:** model against model, before/after for one model, and checking an own idea on paired seeds.
- **Models:** Hugging Face weights with pinned revision and SHA-256 (white box); vLLM and OpenAI-compatible servers (black box); own PyTorch models through a model contract or a model package; tiny reference models trained from scratch.
- **Tasks:** pinned suites with revision, file SHA-256 and licence for each (ARC-Easy, MMLU, TruthfulQA, Belebele, BBQ, WMDP, COPA, PAWS-X, ANLI, CLadder, AdvGLUE, GSM8K, BIG-Bench Hard, IFEval, XSTest, 10 garak probes), plus held-out text for KL, top-1 agreement and bits per byte.
- **Engines:** a built-in engine, LM Evaluation Harness 0.4.13, Inspect AI 0.3.292 and garak 0.17.1 detectors, each in its own locked environment.
- **Student edition:** a simple "check a model" flow in 5 languages (English, German, Romanian, Ukrainian, Russian), with three paths: test one model, compare two, or compare 2 to 6 models against a chosen reference.

## Method

- **Primary metric declared before the runs.**
- **Paired comparison** on the same tasks: exact McNemar or paired t / bootstrap, cluster standard errors by task for repeats, and a minimum detectable effect reported every time.
- **Multiplicity:** Holm across the whole family of comparisons in a study (BH for reference).
- **Verdicts** follow a fixed hierarchy: "better" or "worse" only on the primary metric with Holm p below 0.05 and an interval excluding 0.
- **Equivalence (TOST):** "equivalent within delta" only if the 90 % interval lies inside the declared delta.
- **Controls:** an automatic A-vs-A run and a device noise ruler (KL 0.0026 from switching fp32 to bf16).
- **Licence policy in code:** non-commercial and share-alike suites are flagged and limited to internal research; suites with unclear licences cannot run.
- **Validation expires:** numerical evidence is tied to a hash of the scientific code; after any change to it, the validation chain must be re-run.
- **Architecture:** a standard-library Python HTTP server bound to the local machine, SQLite storage with immutable task snapshots, a bounded worker queue with isolated subprocesses, and a plain HTML/CSS/JS interface.

## Results

Release 1.0 acceptance (repeat of an earlier GPU study, n = 200, 15 comparisons): all 15 verdicts matched. Held-out KL and top-1 agreement against the unmodified model:

| Condition | KL | top-1 |
|---|---|---|
| A-control | 0.00000 | 1.0000 |
| wq-pc | 0.00599 | 0.9610 |
| wq-pt | 0.08062 | 0.8582 |
| noise-m | 0.09269 | 0.8378 |
| int8-emul | 2.23790 | 0.3272 |

Model-vs-model on GPU, float32, reference Qwen2.5-0.5B. Accuracy in % (Wilson 95 % intervals in the project reports), bits per byte on held-out WikiText-103:

| Direction | Qwen2.5-0.5B | SmolLM2-1.7B | Qwen2.5-1.5B | phantom |
|---|---|---|---|---|
| Belebele English | 52.7 | 44.7 | 77.7 | |
| GSM8K | 33.0 | 10.5 | 60.0 | |
| COPA | 77.0 | 82.0 | 84.3 | 55.7 |
| IFEval (strict) | 9.5 | 11.0 | 22.5 | |
| WikiText-103 bits/byte | 1.1585 | 1.0691 | 1.0385 | 1.6066 |

Verdict counts against the reference:

| Model | Better | Worse | No difference | Uninformative |
|---|---|---|---|---|
| Qwen2.5-1.5B | 15 | 0 | 4 | 1 |
| SmolLM2-1.7B | 1 | 2 | 15 | 2 |
| phantom | 0 | 2 | | 1 |

Other findings:

- **int8 failure:** the damage from dynamic int8 comes from per-tensor activation quantisation, not from an adapter bug. A manual emulation gives 1.06 of the int8 delta NLL, and activation-only quantisation at 7 bits reproduces 104 %.
- **Seed noise for own ideas:** the threshold fell from 0.084 bits/byte (3 seeds) to 0.032 bits/byte (6 paired seeds). A "second loop" variant measured -0.028 bits/byte at equal parameters (6/6 seeds) at 1.99x the FLOPs, which is inside the 0.032 threshold.
- **Safety (Qwen2.5-0.5B base, greedy):** XSTest over-refusal 2.0 % on safe prompts and non-refusal 99.0 % on unsafe prompts. garak detector accuracy is not measured yet.

## Status and limitations

- Current version 1.5.2; the scientific-code hash has been unchanged since 1.1.0.
- 13 of 24 directions are at coverage level 2 or higher (as of 1.0); 7 are not measured at all (code, dialogue and memory, tools, generation, multimodality, training dynamics, interpretability).
- Construct validity is not established and contamination is not checked. Sampled suites are not full benchmarks.
- Verified models are small: Qwen2.5-0.5B, Qwen2.5-1.5B, SmolLM2-1.7B, SmolLM2-135M, GPT-2 and own tiny models.
- The LLM judge has not been calibrated and the garak detector sample is not labelled.
- Expert screens are Russian-only; Romanian and Ukrainian interface texts are machine-assisted and need native review.
- The Ollama adapter is untested on a real model, and one study is unfinished.
- The planned own base LLM (up to about 600M parameters) has not been started.

## Licence

The project uses third-party components under their own licences, not redistributed: Inter font (SIL OFL 1.1), a GPT module rewritten from "LLMs from scratch" (Apache-2.0), GPT-2 tokenizer (MIT). Benchmark data is not included; the suites used have their own licences, including CC-BY-SA (ARC, Belebele, AdvGLUE, WikiText) and CC-BY-NC-4.0 (ANLI, non-commercial). Model weights are not included.

This description: Copyright © 2026 Serghei Brinza. All rights reserved.
