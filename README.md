# MAI 600 Module 5 — Local Model Bake-Off & Quantization Study

## Project Overview

This project compares two local open-weight language models using the same fixed instructor-provided Business Operations prompt set.

The goal is to determine whether a small local language model is practical for professional Business Operations text tasks while considering response speed, output quality, hardware requirements, privacy, and hallucination risk.

## Use Case

The selected use case is professional Business Operations text support.

The six tested task types were:

- Summarization
- Classification
- Structured Output
- Hallucination-Sensitive Review
- Reasoning
- Tone / Persona Adaptation

A local model may be useful for this use case because it can provide increased privacy, reduced dependency on hosted APIs, offline operation after model download, and direct control over the inference environment.

The main risks are hallucination, unsupported assumptions, incorrect classification, format drift, and lower reasoning quality compared with larger hosted models.

## Runtime Used

- Runtime: Ollama
- Ollama Version: 0.32.6
- Environment: Local Windows laptop
- API Endpoint: http://localhost:11434
- Hosted API used for benchmark: No

## Hardware Summary

- CPU: 13th Gen Intel(R) Core(TM) i7-13650HX
- RAM: 31.69 GB
- GPU: NVIDIA GeForce RTX 4060 Laptop GPU
- VRAM: 8188 MiB (~8 GB)
- Integrated GPU: Intel(R) UHD Graphics
- Model execution: 100% GPU confirmed with `ollama ps`
- Context size observed: 4096 tokens

Both models were successfully loaded entirely on the NVIDIA GPU.

## Models Tested

### Llama

- Model: `llama3.2:3b`
- Model Family: Llama
- Downloaded Size: approximately 2.0 GB
- Loaded Size Observed: approximately 2.6 GB
- Runtime: Ollama
- Quantization: Default / runtime-managed

### Qwen

- Model: `qwen2.5:3b`
- Model Family: Qwen
- Downloaded Size: approximately 1.9 GB
- Loaded Size Observed: approximately 2.2 GB
- Runtime: Ollama
- Quantization: Default / runtime-managed

## Prompt Set

Six instructor-provided Business Operations prompts were used.

- BOP-P1 — Summarization
- BOP-P2 — Classification
- BOP-P3 — Structured Output
- BOP-P4 — Hallucination-Sensitive
- BOP-P5 — Reasoning
- BOP-P6 — Tone / Persona

The exact same prompts were used with both models to provide a consistent comparison.

See:

- `prompt_set.md`
- `data/prompt_inputs.csv`

## Benchmark Method

Each prompt was sent to each local model through the Ollama local API.

The benchmark consisted of:

- 2 models
- 6 prompts per model
- 12 total measured executions

A short warm-up request was run before benchmarking to reduce model-loading overhead during the measured prompt executions.

Temperature was set to 0 to improve consistency between tests.

The benchmark recorded:

- Wall-clock response time
- Tokens per second
- Generated token count
- Prompt token count
- Ollama load duration
- Prompt evaluation duration
- Generation duration
- Total Ollama duration
- Output length
- Approximate NVIDIA GPU memory usage

## Benchmark Results

Average results:

| Model | Avg. Response Time | Avg. Tokens/sec | Avg. Output Words |
|---|---:|---:|---:|
| llama3.2:3b | 4.04 s | 83.17 | 116.17 |
| qwen2.5:3b | 4.07 s | 76.48 | 112.00 |

The Llama model achieved approximately 8.7% higher average generation throughput than Qwen.

Average response time was nearly identical between the models.

See:

- `benchmark_results.csv`
- `results/raw_benchmark_log.csv`
- `results/benchmark_summary.csv`
- `images/benchmark_chart.png`
- `images/response_time_chart.png`

## Output Quality Evaluation

Each response was manually reviewed using a 1–5 rubric for:

- Accuracy
- Helpfulness
- Format adherence
- Completeness
- Grounding
- Clarity
- Speed

Average quality results:

| Model | Average Quality Score |
|---|---:|
| llama3.2:3b | 4.19 / 5 |
| qwen2.5:3b | 4.21 / 5 |

The average quality scores were effectively very close.

Qwen performed particularly well on the hallucination-sensitive BOP-P4 prompt and produced a concise grounded response.

However, Qwen showed a significant grounding problem on BOP-P5 by introducing unsupported testing stages, defect descriptions, and deployment assumptions that were not present in the prompt.

Qwen also did not strictly follow the JSON-only requirement in BOP-P3 because it wrapped the JSON response in Markdown formatting.

Llama followed the structured-output instruction more strictly and showed more consistent behavior across the tested tasks, although it also introduced unsupported assumptions in some responses.

See:

- `quality_scores.csv`
- `results/sample_outputs.csv`
- `results/sample_outputs.md`
- `images/quality_chart.png`

## Speed / Quality / Memory Trade-Off

The two models produced very similar average quality scores, but their performance characteristics differed.

Llama achieved:

- Higher average throughput: 83.17 tokens/sec
- Slightly lower average response time: 4.04 seconds
- Stronger strict-format adherence in the structured-output test
- More consistent grounding in the reasoning test

Qwen achieved:

- Slightly higher average quality score: 4.21 versus 4.19
- Slightly smaller downloaded model size
- Strong performance on concise hallucination-sensitive responses

The difference in average quality score was only about 0.02 points, so the quality results should be interpreted as essentially competitive rather than a decisive advantage for Qwen.

GPU memory readings remained approximately 5210 MiB during the benchmark because both models had been warmed and loaded. This is a system-level GPU measurement and should not be interpreted as isolated VRAM consumption for an individual model.

## Final Recommendation

`llama3.2:3b` is the recommended local model for this Business Operations use case.

Although Qwen achieved a marginally higher average quality score, the difference was very small. Llama provided higher average throughput, nearly identical response latency, strong format adherence, and more consistent grounding across the tested prompts.

For low-risk Business Operations tasks such as summaries, classifications, drafts, and internal text assistance, Llama 3.2 3B provides the best overall balance of speed, quality, local control, and hardware practicality on the tested laptop.

Neither model should be used without human review for high-stakes decisions or situations where unsupported assumptions could create operational, financial, legal, medical, or compliance risk.

## Limitations

This experiment has several limitations:

- Only two 3B models were tested.
- Only six short Business Operations prompts were evaluated.
- Long-context performance was not tested.
- GPU memory values are system-level measurements rather than isolated model VRAM measurements.
- Quality scoring includes human judgment.
- Production reliability and security controls were not evaluated.
- Results are specific to the tested hardware and runtime configuration.

## AI Usage Disclosure

See `ai_usage_disclosure.md`.
