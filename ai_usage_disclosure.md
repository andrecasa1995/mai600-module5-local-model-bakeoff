# AI Usage Disclosure

## AI Tools Used

- ChatGPT: Yes
- Claude: No
- Gemini: No
- GitHub Copilot: No
- Other hosted AI tools: No

## Local Tools Used

- Ollama: Yes
- LM Studio: No
- llama.cpp: No
- AU lab environment: No
- Local JupyterLab / Python environment: Yes

## API Usage

- No hosted API was used to generate the benchmark responses.
- The benchmark used the local Ollama API at `http://localhost:11434`.
- No hosted model was used as one of the benchmark comparison models.

## How I Used AI

ChatGPT was used as a learning and support tool to help:

- Interpret the assignment requirements
- Organize the project workflow
- Adapt the instructor-provided High-Code example for a two-model comparison
- Review benchmark outputs
- Assist with the quality-scoring process
- Explain benchmark results
- Organize the README and model-selection memo

The actual benchmark responses and performance measurements were generated locally using Ollama on my own computer.

## Prompts Used

The local benchmark used the six instructor-provided Business Operations prompts:

- BOP-P1 — Summarization
- BOP-P2 — Classification
- BOP-P3 — Structured Output
- BOP-P4 — Hallucination-Sensitive
- BOP-P5 — Reasoning
- BOP-P6 — Tone / Persona

The exact prompts are documented in `prompt_set.md`.

## What I Verified Myself

I personally executed and verified:

- Ollama installation
- Ollama version
- Llama 3.2 3B model download
- Qwen 2.5 3B model download
- Local model inference
- GPU execution
- JupyterLab notebook execution
- All 12 benchmark executions
- Benchmark result files
- Model outputs
- Generated charts
- Final project files

## Failures / Limitations

The initial PowerShell command showed that Ollama was not installed. Ollama was then successfully installed before continuing.

The Windows `Win32_VideoController` command reported an inaccurate VRAM value for the NVIDIA GPU. The VRAM value was verified separately using `nvidia-smi`.

GPU-memory measurements during benchmarking represent total NVIDIA GPU memory usage and do not isolate the exact memory used by each individual model.

The experiment tested only two 3B local models and six Business Operations prompts.

## Academic Integrity Confirmation

I confirm that AI was used as a learning and support tool, not as a replacement for my own work. I executed the local benchmark myself and reviewed the generated evidence and results.
