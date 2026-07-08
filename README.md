# HoloCount: A Holistic Visual Counting Benchmark for MLLMs

<p align="center">
  <a href="https://arxiv.org/abs/2607.06420">
    <img src="https://img.shields.io/badge/arXiv-Paper-red" alt="arXiv">
  </a>
  <a href="https://huggingface.co/datasets/MM-MVR/HoloCount">
    <img src="https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Dataset-yellow" alt="HuggingFace">
  </a>
  <a href="https://mm-mvr.github.io/HoloCount/">
    <img src="https://img.shields.io/badge/Project-Page-blue" alt="Project Page">
  </a>
</p>

## Abstract

Visual counting is a fundamental pillar of multimodal intelligence, requiring a seamless integration of fine-grained grounding and spatial reasoning. While Multimodal Large Language Models (MLLMs) have achieved remarkable success in qualitative scene understanding, their quantitative precision remains a significant bottleneck, often characterized by persistent numerical hallucinations. Existing counting benchmarks primarily focus on basic perception in simplified contexts, failing to capture the complex failure modes that emerge under logical constraints or adversarial conditions. To address these limitations, we introduce HoloCount, a holistic and diagnostically rich benchmark structured around a three-level hierarchical taxonomy. HoloCount evaluates MLLMs across: (1) Semantic Counting, focusing on atomic and property-based enumeration; (2) Analytical Counting, assessing logical composition through spatial and set-based reasoning; and (3) Robustness Testing, probing model integrity against adverse scenarios and grounded counter-priors, such as high-density scenes and linguistic biases. Through an exhaustive evaluation of over 20 state-of-the-art MLLMs, we reveal a critical performance gap: even top-tier models degrade significantly as tasks transition from perception to complex analytical reasoning and adverse scenarios. Our findings provide a systematic landscape of current MLLM counting capabilities and offer a roadmap for developing more grounded and reliable multimodal systems.

## Overview

- **2,480** QA pairs
- **20** fine-grained subsets
- **1,481** visual concepts
- **30+** evaluated MLLMs

## Taxonomy

<p align="center">
  <img src="assets/fig1.png" width="90%">
</p>

## Examples

<p align="center">
  <img src="assets/fig2.png" width="90%">
</p>

## Main Results

<p align="center">
  <img src="assets/main_results.png" width="90%">
</p>

## Dataset Access

The dataset is hosted on HuggingFace:

```python
from datasets import load_dataset

dataset = load_dataset("MM-MVR/HoloCount")
```

## Citation

```bibtex
@article{deng2026holocount,
  title={HoloCount: A Holistic Visual Counting Benchmark for MLLMs},
  author={Deng, Jinhong and Qiao, Limeng and Wan, Guanglu},
  journal={arXiv preprint arXiv:2607.06420},
  year={2026}
}
```

## License

This project is released under the [MIT License](LICENSE).

## Contact

- Jinhong Deng (dengjinhong@meituan.com)
