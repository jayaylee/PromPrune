<p align="center">
  <h1 align="center">
    (PromPrune) Balancing Saliency and Coverage:<br>
    Semantic Prominence-Aware Budgeting<br>
    for Visual Token Compression in VLMs
    <a href="https://arxiv.org/abs/2603.14892">
      <img src="https://img.shields.io/badge/arXiv-Paper-b31b1b.svg" alt="arXiv">
    </a>
  </h1>
</p>
<p align="center">
  <a href="https://scholar.google.com/citations?hl=ko&user=jrEMx68AAAAJ"><strong>Jaehoon Lee</strong></a> ·
  <a href="https://scholar.google.com/citations?hl=ko&user=hKLerF8AAAAJ"><strong>Mingi Jung</strong></a> ·
  <a href="https://scholar.google.com/citations?hl=ko&user=--GPDZgAAAAJ"><strong>Soohyuk Jang</strong></a> ·
  <a href="https://scholar.google.co.kr/citations?user=NmAwtsIAAAAJ&hl=ko"><strong>Seungryong Yoo</strong></a> ·
  <a href="https://scholar.google.com/citations?user=wleS-UQAAAAJ&hl=ko"><strong>Dahuin Jung</strong></a> ·
  <a href="https://scholar.google.com/citations?user=Bphl_fIAAAAJ&hl=ko&oi=sra"><strong>Sungroh Yoon</strong></a>
</p>

<p align="center">
  <img src="assets/promprune_teaser.png" alt="saliency-coverage trade-off differs across samples" width="100%">
</p>

<p>
🔥 Visual token compression makes VLMs cheaper by keeping only a small set of visual tokens, typically chosen for <strong>local saliency</strong>, <strong>global coverage</strong>, or a fixed mix of both. <strong>But is there one right balance for every image?</strong> We find that <strong>the best trade-off between saliency and coverage changes from sample to sample</strong>. When the key content is concentrated in a few regions, salient tokens matter most. When it is spread across the scene, broad coverage matters more. <strong>PromPrune</strong> reads how semantic prominence is distributed in each image and <strong>adapts how the token budget is split between saliency and coverage</strong>. On LLaVA-NeXT-7B, it reduces FLOPs by <strong>88%</strong> and prefill latency by <strong>22%</strong> while preserving <strong>97.5%</strong> of the original accuracy.
</p>

---

## News

- **[2026/03]** 🚀 Our code is available.

Evaluation code for **LLaVA-NeXT** and **Qwen2.5-VL** will be released soon.

---

# Method

<p align="center">
  <img src="assets/promprune_pipeline.png" alt="PromPrune overview" width="100%">
</p>

## 1. Semantic Prominence-Aware Budget Allocation

PromPrune measures how concentrated or spread out the semantic content of each image is, using the spectral entropy of its visual tokens. Concentrated content shifts the budget toward salient tokens, and spread-out content shifts it toward coverage.

## 2. Two-Stage Token Selection

PromPrune first keeps the most salient tokens within the saliency budget, then fills the remaining budget with mutually diverse tokens for global coverage.

---

# Results

**LLaVA-1.5-7B**, relative performance (Rel.) to the full-token model, averaged over 9 benchmarks (MME, POPE, MMBench, TextVQA, ScienceQA, GQA, VQAv2, VizWiz, MM-Vet):

| Method | 128 tokens | 64 tokens | 32 tokens |
|---|:---:|:---:|:---:|
| FastV | 92.0% | 75.3% | 62.4% |
| SparseVLM | 96.5% | 88.5% | 79.2% |
| VisionZip | 94.7% | 94.1% | 89.4% |
| VisPruner | 96.3% | 94.8% | 89.8% |
| DivPrune | 96.7% | 93.6% | 91.9% |
| **PromPrune** | **97.2%** | **95.3%** | **93.5%** |

---

# Qualitative Visualization

<p align="center">
  <img src="assets/promprune_tokens.png" alt="PromPrune token selection" width="80%">
</p>

PromPrune combines saliency-driven tokens (red) and coverage-driven tokens (cyan) in a proportion that fits each image, producing a more representative token set than either strategy alone.

---

# Repository Structure

```
PromPrune/
├── llava/              # LLaVA with PromPrune visual token compression
├── lmms-eval/          # evaluation framework
├── eval_promprune.sh   # evaluation script
└── assets/
```

---

# Installation

```bash
git clone https://github.com/jayaylee/PromPrune.git
cd PromPrune
conda create -n promprune python=3.10 -y
conda activate promprune
cd lmms-eval && pip install -e . && cd ..
pip install -e .
```

---

# Evaluation

```bash
bash eval_promprune.sh                                    # LLaVA-1.5-7B, 128 tokens, MME
VISUAL_TOKEN_NUM=64 bash eval_promprune.sh --tasks pope   # 64 tokens, POPE
```

PromPrune hyperparameters can be overridden with `PROMPRUNE_KR_MIN`, `PROMPRUNE_KR_MAX` (saliency allocation range), `PROMPRUNE_MU` (entropy midpoint), and `PROMPRUNE_TAU` (sigmoid smoothness).

---

# Citation

```bibtex
@article{lee2026promprune,
  title   = {Balancing Saliency and Coverage: Semantic Prominence-Aware Budgeting for Visual Token Compression in VLMs},
  author  = {Lee, Jaehoon and Jung, Mingi and Jang, Soohyuk and Yoo, Seungryong and Jung, Dahuin and Yoon, Sungroh},
  journal = {arXiv preprint arXiv:2603.14892},
  year    = {2026}
}
```

---

# Acknowledgements

This project builds upon [LLaVA](https://github.com/haotian-liu/LLaVA), [lmms-eval](https://github.com/EvolvingLMMs-Lab/lmms-eval), and [fast-map-dpp](https://github.com/laming-chen/fast-map-dpp). We thank the authors for their great work.

---

# License

This project is licensed under the **Apache License 2.0**.

---

# Contact

For questions or collaboration, please open an [issue](https://github.com/jayaylee/PromPrune/issues).

---

⭐ **If you find this repository helpful, please consider giving it a star!**
