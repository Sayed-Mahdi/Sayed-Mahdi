<p align="center">
  <picture>
    <source media="(max-width: 580px)" srcset="./assets/gpu-compact-animated.svg">
    <source media="(min-width: 768px) and (max-width: 869px)" srcset="./assets/gpu-compact-animated.svg">
    <img src="./assets/gpu-animated.svg" width="100%" alt="Sayed Mahdi — AI Systems Engineer | GPU Computing &amp; Deep Learning Research">
  </picture>
</p>

**M.S. in Applied Data Science** · Clarkson University

I develop high-performance GPU inference systems, focusing on CUDA kernel optimization, speculative decoding, GPU memory efficiency and numerical correctness.

## Featured research

### [Tesseract](https://github.com/Sayed-Mahdi/Tesseract) · GPU systems &amp; LLM inference

I [lead Tesseract’s research](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/methodology.md#research-leadership-and-engineering-contributions) on the NVIDIA GeForce RTX 5090 Laptop GPU (Blackwell SM120). These development results await independent replication.

<p align="center">
  <a href="https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/portfolio/execution.md#paired-client-results"><picture>
    <source media="(min-width: 501px) and (max-width: 767px)" srcset="./assets/execution-row.svg">
    <source media="(min-width: 789px) and (max-width: 1279px)" srcset="./assets/execution-row.svg">
    <img src="./assets/execution.svg" alt="47.43% higher single-request execution rate versus native vLLM at matched DSpark settings. View paired results.">
  </picture></a>
  <a href="https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/portfolio/components.md#attention-throughput"><picture>
    <source media="(min-width: 501px) and (max-width: 767px)" srcset="./assets/attention-row.svg">
    <source media="(min-width: 789px) and (max-width: 1279px)" srcset="./assets/attention-row.svg">
    <img src="./assets/attention.svg" alt="1.70–2.11× paged attention throughput versus the fastest tested FlashInfer paths, including KV writes. View timings.">
  </picture></a>
  <a href="https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/portfolio/components.md#dram-traffic"><picture>
    <source media="(min-width: 501px) and (max-width: 767px)" srcset="./assets/traffic-row.svg">
    <source media="(min-width: 789px) and (max-width: 1279px)" srcset="./assets/traffic-row.svg">
    <img src="./assets/traffic.svg" alt="46.95–49.43% fewer DRAM bytes read with weight sharing versus separate projections in mixed BF16 graphs. View counters.">
  </picture></a>
  <a href="https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/portfolio/components.md#bitwise-validation"><picture>
    <source media="(min-width: 501px) and (max-width: 767px)" srcset="./assets/bitwise-row.svg">
    <source media="(min-width: 789px) and (max-width: 1279px)" srcset="./assets/bitwise-row.svg">
    <img src="./assets/bitwise.svg" alt="4.37 billion bitwise BF16 comparisons against serial references on Qwen3-1.7B and 4B, with zero mismatches. View counts.">
  </picture></a>
</p>

- [**Single request**](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/portfolio/execution.md#paired-client-results) · Qwen3-0.6B BF16 on vLLM 0.35.0, 80 development prompts × 64 output tokens. The paired 95% CI was **+44.44% to +50.48%**. Token sequences differed. A separate tuned suite failed the [delivery-gap check against greedy decoding](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/portfolio/execution.md#correctness-and-latency).
- [**Attention**](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/portfolio/components.md#attention-throughput) · Six component measurements include KV-cache writes. The fastest tested FlashInfer paths differed from the numerical reference.
- [**Memory traffic**](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/portfolio/components.md#dram-traffic) · CUPTI measured bytes read in mixed BF16 projection graphs. A native joint projection ran faster than the weight-sharing path.
- [**Numerical validation**](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/portfolio/components.md#bitwise-validation) · We checked valid KV entries, hidden states and logits against serial references on the same 89 development histories per model.

Improving [deadline-compliant goodput under concurrent load](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/methodology.md#the-service-target) remains an open research objective.

[Methods and contributions](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/methodology.md) · [Reproduction guide](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/reproduction.md)

### [NeuroServe](https://github.com/Sayed-Mahdi/Neuroserve) · LLM inference scheduling

I paired vLLM step timings with GPU telemetry in a randomized 240-event experiment. Among trials starting at high memory clocks, a sustained clock drop occurred within five seconds in **13 of 20** large prefill bursts (8,000 tokens) and **0 of 25** sham controls. Median decode step time over ten seconds stayed flat.

[Results](https://github.com/Sayed-Mahdi/Neuroserve/blob/main/experiments/analysis/causal_bursts_r1_L031/report.md) · [Simulator](https://github.com/Sayed-Mahdi/Neuroserve/blob/main/capdrift/sim/replay.py) · [Protocol](https://github.com/Sayed-Mahdi/Neuroserve/blob/main/docs/DECISION_CRITERIA.md)

## Selected experiments

- [**Prefill attention**](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/attention.md) · Reading fresh keys and values directly while preserving cache writes raised attention throughput **7.17–8.11%** over stock paged FlashAttention-2 in four 4,096-token configurations. A separate live check matched all 344,457,216 BF16 outputs bit for bit.
- [**CUDA numerics**](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/numerics.md) · We rejected a faster projection when 201 of 303,872 BF16 logits differed from cuBLAS. Changing the reduction order restored bitwise agreement for that dispatch.
- [**GPU profiling**](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/profiling.md) · Matrix operations alone occupied **70.60–74.54%** of three Qwen3.5-0.8B generation windows. Explore the [SM120 CUDA kernels](https://github.com/Sayed-Mahdi/Tesseract/blob/main/src/cuda/warp_projection.cu) for BF16 inputs and FP32 accumulation.
- [**Applied machine learning**](https://github.com/Clarkson-Applied-Data-Science/Gurjar_Upasani_Final_Project_IA651D1_U24) · Our Clarkson team varied tree depth to compare decision trees and random forests for diabetes classification.

## Technical expertise

- **GPU computing** · CUDA C++, Blackwell, Tensor Cores, Triton, CUTLASS, kernel fusion, memory coalescing
- **LLM inference** · vLLM, TensorRT-LLM, PyTorch, FlashAttention, FlashInfer, speculative decoding, KV caching
- **Performance engineering** · Nsight Systems, Nsight Compute, CUPTI, AIPerf
- **Numerical computing** · BF16, mixed precision, floating-point arithmetic, [bitwise verification](https://github.com/Sayed-Mahdi/Tesseract/blob/main/src/arithmetic/reference.py)
- **Systems engineering** · C++, Python, Linux, Docker, Git

## Research interests

I study how GPU architecture and kernel design affect the speed, memory use and numerical reproducibility of LLM inference. One question I’m exploring in distributed GPU computing is how the order of collective reductions affects token reproducibility.
