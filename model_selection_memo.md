# Model Selection Memo

## Recommendation

For the tested Business Operations use case, I recommend `llama3.2:3b` running locally through Ollama.

## Use Case

The objective was to evaluate whether a small local open-weight language model could support common Business Operations tasks including summarization, classification, structured output, hallucination-sensitive review, reasoning, and executive-oriented rewriting.

The same six instructor-provided prompts were executed against Llama 3.2 3B and Qwen 2.5 3B.

## Hardware and Runtime

The benchmark was performed locally on a Windows laptop with:

- Intel Core i7-13650HX CPU
- 31.69 GB RAM
- NVIDIA GeForce RTX 4060 Laptop GPU
- Approximately 8 GB VRAM
- Ollama 0.32.6

Both models were verified as running 100% on the GPU.

## Benchmark Evidence

Llama 3.2 3B achieved:

- Average response time: 4.04 seconds
- Average generation speed: 83.17 tokens/sec
- Average output length: 116.17 words

Qwen 2.5 3B achieved:

- Average response time: 4.07 seconds
- Average generation speed: 76.48 tokens/sec
- Average output length: 112.00 words

Llama therefore provided higher average generation throughput while maintaining nearly identical response latency.

See:

- `benchmark_results.csv`
- `results/raw_benchmark_log.csv`
- `results/benchmark_summary.csv`
- `images/benchmark_chart.png`
- `images/response_time_chart.png`

## Quality Evidence

The outputs were reviewed using a 1–5 rubric for accuracy, helpfulness, format adherence, completeness, grounding, clarity, and speed.

Average quality scores were:

- Llama 3.2 3B: 4.19 / 5
- Qwen 2.5 3B: 4.21 / 5

The 0.02-point difference is too small to represent a meaningful overall quality advantage in this limited experiment.

Qwen produced an especially strong grounded response on the hallucination-sensitive BOP-P4 prompt. However, its BOP-P5 reasoning output introduced unsupported details about testing stages, system stability, defect characteristics, and a phased deployment strategy.

Qwen also wrapped its BOP-P3 response in a Markdown JSON code block even though the prompt explicitly requested JSON only.

Llama produced valid JSON without additional formatting for BOP-P3 and showed more consistent instruction adherence across the tested prompt set.

See:

- `quality_scores.csv`
- `results/sample_outputs.md`
- `images/quality_chart.png`

## Speed / Quality / Memory Trade-Off

The benchmark demonstrates that the fastest model is not automatically the best model and that average quality alone does not capture all operational risks.

Qwen's average quality score was marginally higher, but Llama provided approximately 8.7% higher average token throughput and demonstrated more consistent grounding and strict-format compliance in important tests.

Both models fit comfortably within the available hardware and were successfully executed entirely on the RTX 4060 GPU.

The main trade-off accepted with Llama is a slightly larger downloaded model size in exchange for higher generation throughput and more consistent behavior in this prompt set.

## Deployment Recommendation

Llama 3.2 3B is recommended for:

- Low-risk internal Business Operations tasks
- Draft summaries
- Initial classifications
- Structured text generation
- Internal productivity assistance
- Offline or privacy-sensitive experimentation
- Classroom and portfolio demonstrations

Human review should remain part of the workflow.

A hosted model may still be preferable when:

- Complex reasoning is required
- Reliability requirements are strict
- Long context is necessary
- The decision is high-stakes
- Production-scale performance is required

## Limitations

This study compared only two 3B models and six prompts.

The quality scores involve human judgment, and the GPU-memory measurement represents total GPU usage rather than model-specific VRAM.

Long-context behavior, production security, concurrency, and repeated-run statistical variance were not tested.

## Final Decision

Based on the combined benchmark and quality evidence, `llama3.2:3b` provides the best overall speed / quality / practicality trade-off for the selected local Business Operations use case.
