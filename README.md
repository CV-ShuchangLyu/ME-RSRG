<div align="center">
<h3> Think and Answer ME: Benchmarking and Exploring Multi-Entity Reasoning Grounding in Remote Sensing </h3>

  <p align="center">
    <a href='https://arxiv.org/abs/2603.12788'>
      <img src='https://img.shields.io/badge/Paper-PDF-green?style=flat&logo=arXiv&logoColor=green' alt='arXiv PDF'> </a>
    <a href='https://github.com/CV-ShuchangLyu/ME-RSRG'  style='padding-left: 0.5rem;'>
      <img src='https://img.shields.io/badge/Project-Page-blue?style=flat&logo=Google%20chrome&logoColor=blue' alt='Project Page'> </a>
    <a href='https://huggingface.co/datasets/AlleyOop26/ME-RSRG' style='padding-left: 0.5rem;'>
      <img src='https://img.shields.io/badge/Hugging%20Face-Dataset-orange?logo=huggingface' alt='Dataset'>
  </p>
</div>


[Shuchang Lyu](https://scholar.google.com.hk/citations?user=SwGcxzMAAAAJ&hl=zh-TW), [Haiquan Wen](https://scholar.google.com/citations?user=hQadNAUAAAAJ), [Guangliang Cheng](https://scholar.google.com/citations?user=FToOC-wAAAAJ&hl=en), [Meng Li](https://scholar.google.com/citations?hl=zh-CN&user=wlI9uTYAAAAJ), [Zheng Zhou](https://scholar.google.com/citations?user=L5o4LTcAAAAJ&hl=en&oi=sra), [You Zhou](https://scholar.google.com.hk/citations?user=dfEZDv4AAAAJ&hl=en), [Dingding Yao](https://scholar.google.com/citations?user=UrqQkEsAAAAJ&hl=zh-CN), [Zhenwei Shi](https://scholar.google.com.hk/citations?user=kNhFWQIAAAAJ&hl=en&oi=ao)

<div align="left">
  <img src="Figs/Github_icon.png" width="100%">
</div>

## Introduction

Welcome to our work **Think and Answer ME**, for multi-entity reasoning grounding in remote sensing.

In this work, we propose:

> ✅ **One Task and Dataset:** **ME-RSRG:** Multi-Entity Remote Sensing Reasoning Grounding. **ME-GeoG12k** A new benchmark dataset for ME-RSRG.
>
> ✅ **One Framework: EARI:** An Entity-Aware Reasoning Injection framework based on MLLMs.
>
> ✅ **Two-Stage Optimization:** Combining supervised fine-tuning (SFT) with entity-aware reward-driven GRPO (EAR-GRPO).
>

### Proposed Dataset: ME-GeoG12k

<div align="left">
  <img src="Figs/Fig1.png" width="100%">
    <figcaption>
  <strong>(a) Dataset production.</strong> The construction pipeline of ME-GeoG12k follows a 5-step process: dataset collection, instance selection, manual annotation, expert assessment, and CoT generation.
  <strong>(b) Dataset statics.</strong> ME-GeoG12k contains 7,162 images and 12,091 image-text instances, split into 10,305 training instances and 1,786 test instances.
  <strong>(c) Data case.</strong> Representative examples showing large-scale spatial layouts, multi-entity ambiguity, and structured reasoning requirements.
</figcaption>
</div>

### Proposed Baseline Method: EAR Framework
<div align="left">
  <img src="Figs/Fig2.png" width="100%">
    <figcaption>
  <strong>Overview of EAR framework.</strong> We adopt a two-stage optimization strategy. SFT is first applied as a cold-start initialization. With SFT-parameters loaded to policy model, entity-aware reward-driven GRPO is then employed to further refine the model.
</figcaption>
</div>

### Proposed Improved Method: EARI Framework
<div align="left">
  <img src="Figs/Fig3.png" width="100%">
    <figcaption>
  <strong>Overview of EARI framework.</strong>  EARI is integrated into the language model decoder as an intermediate residual module, which consists of a
three-stage entity-relation aware cross-attention pipeline.
</figcaption>
</div>

## News 🔥🔥
[TBD] Realease inference and evaluation code.

[TBD] Realease all models one-by-one.

[2026-07-31] Qwen3.5-4B is included. The model and results will be updated soon!!

[2026-07-16] We fix our evaluation code. The code will be released soon!! The results will be updated soon!!

[2026-07-03] We improve our proposed **EAR** to **EARI**, more models will be available soon!! [Hugging Face Models](https://huggingface.co/AlleyOop26)

[2026-05-19] Our proposed EAR model series is released on Hugging Face!! [Hugging Face Models](https://huggingface.co/AlleyOop26)

[2026-04-27] Our proposed ME-RSRG dataset is released on Hugging Face!! [Hugging Face Dataset](https://huggingface.co/datasets/AlleyOop26/ME-RSRG/tree/main). Our Arxiv paper is also uploaded on Hugging Face!! [Hugging Face Paper](https://huggingface.co/papers/2603.12788)

[2026-03-17] The original version of our proposed ME-RSRG dataset is released!! [google drive](https://drive.google.com/file/d/1GRrDBYmYr0IuLXENR5ZmXmvswjcY0SEI/view?usp=drive_link)

[2026-03-16] The arxiv version of our paper is released!! [ArXiv paper] (https://arxiv.org/abs/2603.12788)

## Implementation

### Datasets: ME-RSRG
The original dataset contains the original images and annotations (.xml).

* For each folder (rsvg_hr, dior_rsvg, opt-rsvg), we provide list (.txt) in ''Annotations'' folder
* In experiments, the ''train'' and ''val'' sets are merged for training while the ''test'' set is used for testing.
* The ''train_with_think'' set provides the instances with ''\<think\>\</think\>'' tags. This set is used in SFT stage.
* The instances of ''train_with_think'' is a sub-set of ''train'' set, which means the instances in ''train_with_think'' (removing \<think\> tags) are also used in GRPO stage
* **The three .json files are actually used for training (SFT & GRPO) and support the ms-swift data format.**

### Models: EAR & EARI
| Model Name | Acc@0.5(sub./obj./mean) | Download Link | Model Name | Acc@0.5(sub./obj./mean) | Download Link | 
| :--- | :---: | :--- |:--- | :---: | :--- |
| **EAR-Qwen3-VL-4B** | 38.52/36.83/37.65 | [![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Models-blue)](https://huggingface.co/AlleyOop26/EAR-Qwen3-VL-4B)| **EARI-Qwen3-VL-4B** | 41.38/39.14/40.22 | TBD|
| **EAR-Qwen2.5-VL-3B** | 38.63/42.08/40.41 |[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Models-blue)](https://huggingface.co/AlleyOop26/EAR-Qwen2.5-VL-3B)|**EARI-Qwen2.5-VL-3B** | 36.34/44.02/40.30 | TBD|
| **EAR-Qwen2.5-VL-7B** | 44.40/48.90/46.72 | TBD |**EARI-Qwen2.5-VL-3B** | TBD | TBD|
| **EAR-Qwen2-VL-2B** | 27.55/22.93/25.16 | TBD |**EARI-Qwen2-VL-2B** | 30.29/28.02/29.12 | TBD|

## Please Cite
```
@misc{lyu2026thinkanswermebenchmarking,
      title={Think and Answer ME: Benchmarking and Exploring Multi-Entity Reasoning Grounding in Remote Sensing}, 
      author={Shuchang Lyu and Haiquan Wen and Guangliang Cheng and Meng Li and Zheng Zhou and You Zhou and Dingding Yao and Zhenwei Shi},
      year={2026},
      eprint={2603.12788},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2603.12788}, 
}
```
