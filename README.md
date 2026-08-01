# LLM Inference Suite

🚧 **Status: In Progress**

A benchmarking suite for evaluating quantization strategies for LLM inference deployment. This project systematically compares precision formats on a 7B parameter model to identify the best trade-off between performance and output quality across consumer and cloud GPU environments.

## What's Being Benchmarked

- **FP16** — full half-precision baseline
- **GPTQ INT4** — post-training 4-bit quantization
- **GGUF Q4_K_M** — 4-bit quantization optimized for CPU/GPU hybrid inference

## Metrics

- **Throughput** (tokens/sec)
- **Time-to-first-token (TTFT)**
- **GPU memory footprint**
- **Quality degradation** — measured via [HellaSwag](https://rowanzellers.com/hellaswag/)

## Goal

Surface the optimal precision-performance trade-off for deploying a 7B model on both consumer and cloud GPU hardware.

## Roadmap

- [ ] Benchmark harness for throughput / TTFT / memory
- [ ] FP16 baseline results
- [ ] GPTQ INT4 results
- [ ] GGUF Q4_K_M results
- [ ] HellaSwag quality evaluation across all three formats
- [ ] Summary report with recommendations

Results and setup instructions will be added as the benchmarking work progresses.
