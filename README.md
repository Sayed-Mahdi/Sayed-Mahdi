<p>
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/matrix-compact.svg">
    <img src="./assets/matrix.svg" width="100%" alt="Sayed Mahdi — CUDA and LLM inference">
  </picture>
</p>

### AI Systems Engineer & Deep Learning Learning Researcher

M.S. in Applied Data Science · Clarkson University

I lead research on high-performance LLM inference. I use GPU traces to find bottlenecks, then test whether changes to CUDA kernels and scheduling deliver the same tokens sooner.

## Featured research

<table>
<tr><td>
<h3><a href="https://github.com/Sayed-Mahdi/Tesseract">Tesseract</a> · Prefill attention in vLLM</h3>
<p>Reading fresh keys and values directly while retaining paged KV cache writes improved <strong>attention throughput by 7.17–8.11%</strong> over stock paged FlashAttention-2.</p>
<p>The benchmark covered four 4,096-token configurations on an RTX 5090 Laptop GPU. A separate live check matched all 344,457,216 BF16 attention values bit for bit.</p>
<p><a href="https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/attention.md">Benchmark</a> · <a href="https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/methodology.md">Methods</a> · <a href="https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/reproduction.md">Replay</a></p>
</td></tr>
</table>

<table>
<tr><td>
<h3><a href="https://github.com/Sayed-Mahdi/Neuroserve">NeuroServe</a> · Scheduling under load</h3>
<p>In a randomized 240-event run, I paired vLLM step timings with GPU telemetry to study how prefill bursts affect decoding.</p>
<p>Among trials starting at high memory clocks, a sustained drop occurred within five seconds in <strong>13 of 20</strong> large bursts (8,000 tokens) and <strong>0 of 25</strong> sham controls. Median decode step time over ten seconds stayed flat.</p>
<p><a href="https://github.com/Sayed-Mahdi/Neuroserve/blob/main/experiments/analysis/causal_bursts_r1_L031/report.md">Results</a> · <a href="https://github.com/Sayed-Mahdi/Neuroserve/blob/main/capdrift/sim/replay.py">Simulator</a> · <a href="https://github.com/Sayed-Mahdi/Neuroserve/blob/main/docs/DECISION_CRITERIA.md">Protocol</a></p>
</td></tr>
</table>

## Selected experiments

**[CUDA numerics](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/numerics.md)** · We rejected a faster projection kernel when 201 of 303,872 BF16 logits differed from cuBLAS. Changing the warp reduction order restored bitwise agreement.

**[Deep learning on GPUs](https://github.com/Sayed-Mahdi/Tesseract/blob/main/docs/profiling.md)** · Matrix operations alone occupied 70.60–74.54% of three Qwen3.5-0.8B generation traces. The [SM120 CUDA kernels](https://github.com/Sayed-Mahdi/Tesseract/blob/main/src/cuda/warp_projection.cu) assign one warp per output tile and accumulate BF16 products in FP32.

**[Applied machine learning](https://github.com/Clarkson-Applied-Data-Science/Gurjar_Upasani_Final_Project_IA651D1_U24)** · In a Clarkson team project, we varied tree depth to compare decision trees and random forests for diabetes classification.

## Engineering toolkit

<p>
  <img src="./assets/nvidia.svg" alt="CUDA C++" height="28">
  <img src="./assets/pytorch.svg" alt="PyTorch" height="28">
  <img src="./assets/python.svg" alt="Python" height="28">
  <img src="./assets/docker.svg" alt="Docker" height="28">
</p>

- **Systems** · C++, CUDA C++, Python, Linux, Docker, Git
- **GPU architecture** · Tensor Cores, Triton, CUTLASS, memory layout, kernel fusion
- **Generative AI** · vLLM, PyTorch, TensorRT-LLM, FlashAttention, FlashInfer, KV caching, speculative decoding
- **Performance** · Nsight Systems, Nsight Compute, CUPTI, memory optimization
- **Numerical computing** · Mixed precision, reduction order, [bitwise verification](https://github.com/Sayed-Mahdi/Tesseract/blob/main/src/arithmetic/reference.py)

**Research interest** · How does the order of collective reductions affect token reproducibility in distributed GPU inference?
