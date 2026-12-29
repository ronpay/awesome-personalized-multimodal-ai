<div align="center">

# Awesome Personalized Multimodal AI

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![arXiv](https://img.shields.io/badge/arXiv-2612.41901-b31b1b.svg)](https://arxiv.org/abs/2612.41901)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)

**Papers, benchmarks, and code for multimodal large language models (MLLMs) that know their user.**

<img src="assets/overview.webp" width="92%" alt="A guide to the paper. Targets, what is personalized: static one-shot, contextualized, and long-term personalization, with increasing user context. Capabilities, what it can do: recognition and grounding, answer generation, image generation, editing, and action. Mechanisms, how it is achieved: where the personal signal enters (context, representation, or system level) and when training happens (per user, once, or never). The paper then covers applications, evaluation, and open challenges.">

</div>

A general MLLM can recognize *a* dog. A personalized one recognizes *your* dog, remembers that it is on a diet, and answers accordingly. This list collects work on that second kind of model, organized by the taxonomy in our paper:

> **Personalizing Multimodal Large Language Models: Targets, Capabilities, and Mechanisms**<br>
> Rongpei Hong, Jian Lang, Fan Zhou<br>
> [arXiv](https://arxiv.org/abs/2612.41901) · [HTML](https://rongpei.org/roxiv/html/2612.00004) · [PDF](https://arxiv.org/pdf/2612.41901) · [BibTeX](#citation)

If you find this list useful, please consider giving it a star ⭐ and [citing the paper](#citation).

## Contents

- [Taxonomy](#taxonomy)
- [Systems](#systems)
  - [Static one-shot personalization](#static-one-shot-personalization)
  - [Contextualized personalization](#contextualized-personalization)
  - [Long-term personalization](#long-term-personalization)
- [Find systems by mechanism, capability, or application](#find-systems-by-mechanism-capability-or-application)
- [Benchmarks](#benchmarks)
  - [Concept-centric benchmarks](#concept-centric-benchmarks)
  - [User-centric benchmarks](#user-centric-benchmarks)
- [Surveys](#surveys)
- [Contributing](#contributing)
- [Citation](#citation)

## Taxonomy

The paper asks three questions about every system.

1. **What is personalized?** The *target* depends on how much user context there is and how long it lasts. The system tables below are grouped by it.
2. **What can the system do?** Five *capabilities*: recognition and grounding, answer generation, image generation, editing, and action.
3. **How is it achieved?** Two complementary *mechanism* axes: where the personal signal enters the model, and when training happens.

<div align="center">
<img src="assets/taxonomy.webp" width="92%" alt="Taxonomy of personalization mechanisms. Signal pathways cover the context level (in-context injection, visual prompting, retrieval), the representation level (per-concept soft prompts, encoder-derived representations), and the system level (memory construction, agentic orchestration). Training regimes cover train-per-user, train-once, and train-never.">
<br><em>Mechanism taxonomy with representative systems (Figure 5 of the paper).</em>
</div>

<br>

<details>
<summary><b>What the labels in the tables mean</b></summary>

| Signal pathway | Level | Meaning |
|:--|:--|:--|
| In-context | Context | Raw references, profile, or history placed in the prompt |
| Visual prompt | Context | Boxes, marks, or highlights drawn onto the image |
| Retrieval | Context | Relevant records fetched from a personal store |
| Soft prompt | Representation | Tokens optimized separately for each concept |
| Encoder | Representation | Vectors produced by a reusable encoder, with no per-concept training |
| Memory | System | A store that the system writes, updates, and consolidates |
| Agent | System | Model-driven decisions such as planning, search, or verification |

| Training | Meaning |
|:--|:--|
| Per user | Gradients run again for each new user or concept |
| Once (SFT) | One shared supervised run, then reused for unseen users |
| Once (RL) | One shared RL or preference-optimization run |
| Training-free | No gradients between enrollment and answer |
| Synthetic data | Also proposes a personalized data-synthesis pipeline |

A dash under *Signal pathway* means the work has no pathway of its own. A dash under *Resources* means we found no public release.

</details>

## Systems

Newest first within each group. A system that spans several targets is listed under its primary one.

### Static one-shot personalization

The user enrolls a concept, such as a pet, a friend, or a mug, with a name and a few reference images. The model must recognize it and refer to it correctly.

| Method and paper | Venue | Capabilities | Signal pathway | Training | Resources |
|:--|:--|:--|:--|:--|:--|
| **ICPT**<br>[Personalize Your Large Vision-language Models With In-context Prompt Tuning](https://arxiv.org/abs/2605.31513) | ECCV'26 | Recognition<br>Answering | Encoder | Once&nbsp;(SFT) | – |
| **Sync-R1**<br>[Uni-Synergy: Bridging Understanding and Generation for Personalized Reasoning via Co-operative Reinforcement Learning](https://arxiv.org/abs/2605.10445) | NeurIPS'26 | Recognition<br>Answering<br>Image&nbsp;gen | Soft&nbsp;prompt | Per&nbsp;user<br>Once&nbsp;(RL) | [![Code](https://img.shields.io/github/stars/arctanxarc/UniCTokens?style=social&label=Code)](https://github.com/arctanxarc/UniCTokens/tree/main/sync_r1_grpo) |
| **Ego**<br>[Ego: Embedding-Guided Personalization of Vision-Language Models](https://arxiv.org/abs/2603.09771) | CVPR'26 | Recognition<br>Answering | Encoder | Training&#8209;free | [![Code](https://img.shields.io/github/stars/vdorovatas/Ego?style=social&label=Code)](https://github.com/vdorovatas/Ego) |
| **OmniPersona**<br>[Unified Personalized Understanding, Generating and Editing](https://arxiv.org/abs/2601.06965) | CVPR'26 | Recognition<br>Answering<br>Image&nbsp;gen<br>Editing | Soft&nbsp;prompt | Per&nbsp;user | – |
| **VAP**<br>[Bring My Cup! Personalizing Vision-Language-Action Models with Visual Attentive Prompting](https://arxiv.org/abs/2512.20014) | ICML'26 | Action | Visual&nbsp;prompt | Training&#8209;free | [![Code](https://img.shields.io/github/stars/Leesangoh/VAP?style=social&label=Code)](https://github.com/Leesangoh/VAP)<br>[Project](https://vap-project.github.io/) |
| **MM-R1**<br>[MM-R1: Unleashing the Power of Unified Multimodal Large Language Models for Personalized Image Generation](https://arxiv.org/abs/2508.11433) | AAAI'26 | Image&nbsp;gen | In-context | Once&nbsp;(RL)<br>Synthetic&nbsp;data | – |
| **CaT**<br>[Concept-as-Tree: A Controllable Synthetic Data Framework Makes Stronger Personalized VLMs](https://arxiv.org/abs/2503.12999) | ECCV'26 | Recognition<br>Answering | – | Per&nbsp;user<br>Synthetic&nbsp;data | [![Code](https://img.shields.io/github/stars/zengkaiya/CaT?style=social&label=Code)](https://github.com/zengkaiya/CaT) |
| **PeKit**<br>[Personalization Toolkit: Training Free Personalization of Large Vision Language Models](https://arxiv.org/abs/2502.02452) | TMLR'26 | Recognition<br>Answering | Retrieval<br>Visual&nbsp;prompt | Training&#8209;free | – |
| **Online-PVLM**<br>[Online-PVLM: Advancing Personalized VLMs with Online Concept Learning](https://arxiv.org/abs/2511.20056) | arXiv'25 | Recognition<br>Answering | Encoder | Once&nbsp;(SFT) | – |
| **Jarvis**<br>[Jarvis: Towards Personalized AI Assistant via Personal KV-Cache Retrieval](https://arxiv.org/abs/2510.22765) | arXiv'25 | Answering | Retrieval<br>Encoder | Training&#8209;free | – |
| **SLC**<br>[Small-Large Collaboration: Training-efficient Concept Personalization for Large VLM using a Meta Personalized Small VLM](https://arxiv.org/abs/2508.07260) | arXiv'25 | Recognition<br>Answering | Agent | Once&nbsp;(SFT) | [![Code](https://img.shields.io/github/stars/Hhankyangg/SLC?style=social&label=Code)](https://github.com/Hhankyangg/SLC) |
| **RePIC**<br>[RePIC: Reinforced Post-Training for Personalizing Multi-Modal Language Models](https://arxiv.org/abs/2506.18369) | NeurIPS'25 | Recognition<br>Answering | In-context | Once&nbsp;(RL) | [![Code](https://img.shields.io/github/stars/oyt9306/RePIC?style=social&label=Code)](https://github.com/oyt9306/RePIC) |
| **UniCTokens**<br>[UniCTokens: Boosting Personalized Understanding and Generation via Unified Concept Tokens](https://arxiv.org/abs/2505.14671) | NeurIPS'25 | Recognition<br>Answering<br>Image&nbsp;gen | Soft&nbsp;prompt | Per&nbsp;user | [![Code](https://img.shields.io/github/stars/arctanxarc/UniCTokens?style=social&label=Code)](https://github.com/arctanxarc/UniCTokens)<br>[Project](https://chawuciren11.github.io/UniCTokens.github.io/)<br>[Data](https://huggingface.co/datasets/HankYang428/unictokens_data) |
| **Yo'Chameleon**<br>[Yo'Chameleon: Personalized Vision and Language Generation](https://arxiv.org/abs/2504.20998) | CVPR'25 | Recognition<br>Answering<br>Image&nbsp;gen | Soft&nbsp;prompt | Per&nbsp;user | [![Code](https://img.shields.io/github/stars/WisconsinAIVision/YoChameleon?style=social&label=Code)](https://github.com/WisconsinAIVision/YoChameleon)<br>[Project](https://thaoshibe.github.io/YoChameleon/) |
| **R2P**<br>[Training-Free Personalization via Retrieval and Reasoning on Fingerprints](https://arxiv.org/abs/2503.18623) | ICCV'25 | Recognition<br>Answering | Retrieval<br>Agent | Training&#8209;free | [![Code](https://img.shields.io/github/stars/Deepayan137/R2P?style=social&label=Code)](https://github.com/Deepayan137/R2P)<br>[Project](https://deepayan137.github.io/papers/training-free-personalization.html)<br>[Data](https://drive.google.com/file/d/1VntjTpEIW40hLMhvoIqjATzs1Tjiry31/view) |
| **PVChat**<br>[PVChat: Personalized Video Chat with One-Shot Learning](https://arxiv.org/abs/2503.17069) | ICCV'25 | Recognition<br>Answering | Soft&nbsp;prompt | Per&nbsp;user<br>Synthetic&nbsp;data | [![Code](https://img.shields.io/github/stars/DavidYan2001/PVChat?style=social&label=Code)](https://github.com/DavidYan2001/PVChat) |
| **PRPG**<br>[Personalized Representation from Personalized Generation](https://arxiv.org/abs/2412.16156) | ICLR'25 | Recognition | – | Per&nbsp;user<br>Synthetic&nbsp;data | [![Code](https://img.shields.io/github/stars/ssundaram21/personalized-rep?style=social&label=Code)](https://github.com/ssundaram21/personalized-rep)<br>[Project](https://personalized-rep.github.io/)<br>[Data](https://huggingface.co/datasets/chaenayo/PODS) |
| **RAP**<br>[RAP: Retrieval-Augmented Personalization for Multimodal Large Language Models](https://arxiv.org/abs/2410.13360) | CVPR'25 | Recognition<br>Answering | Retrieval | Once&nbsp;(SFT)<br>Synthetic&nbsp;data | [![Code](https://img.shields.io/github/stars/Hoar012/RAP-MLLM?style=social&label=Code)](https://github.com/Hoar012/RAP-MLLM)<br>[Project](https://hoar012.github.io/RAP-Project/) |
| **PVIT**<br>[Personalized Visual Instruction Tuning](https://arxiv.org/abs/2410.07113) | ICLR'25 | Recognition<br>Answering | In-context | Once&nbsp;(SFT)<br>Synthetic&nbsp;data | [![Code](https://img.shields.io/github/stars/andyzworks/PVIT?style=social&label=Code)](https://github.com/andyzworks/PVIT)<br>[Data](https://huggingface.co/datasets/Sterzhang/PVIT-3M) |
| **MC-LLaVA**<br>[MC-LLaVA: Multi-Concept Personalized Vision-Language Model](https://arxiv.org/abs/2411.11706) | arXiv'24 | Recognition<br>Answering | Soft&nbsp;prompt<br>Visual&nbsp;prompt | Per&nbsp;user | [![Code](https://img.shields.io/github/stars/arctanxarc/MC-LLaVA?style=social&label=Code)](https://github.com/arctanxarc/MC-LLaVA)<br>[Data](https://drive.google.com/file/d/1RgpLbNGaSYav0qVCw3gmVT1fRjyyk9VQ/view) |
| **Yo'LLaVA**<br>[Yo'LLaVA: Your Personalized Language and Vision Assistant](https://arxiv.org/abs/2406.09400) | NeurIPS'24 | Recognition<br>Answering | Soft&nbsp;prompt | Per&nbsp;user | [![Code](https://img.shields.io/github/stars/WisconsinAIVision/YoLLaVA?style=social&label=Code)](https://github.com/WisconsinAIVision/YoLLaVA)<br>[Project](https://thaoshibe.github.io/YoLLaVA/)<br>[Data](https://huggingface.co/datasets/thaoshibe/YoLLaVA) |
| **MyVLM**<br>[MyVLM: Personalizing VLMs for User-Specific Queries](https://arxiv.org/abs/2403.14599) | ECCV'24 | Recognition<br>Answering | Soft&nbsp;prompt | Per&nbsp;user | [![Code](https://img.shields.io/github/stars/snap-research/MyVLM?style=social&label=Code)](https://github.com/snap-research/MyVLM)<br>[Project](https://snap-research.github.io/MyVLM/) |

### Contextualized personalization

The user context also includes attributes, preferences, or a persona, but it is bounded and fully supplied within one inference episode.

| Method and paper | Venue | Capabilities | Signal pathway | Training | Resources |
|:--|:--|:--|:--|:--|:--|
| **ACB**<br>[Personal Visual Context Learning in Large Multimodal Models](https://arxiv.org/abs/2605.10936) | arXiv'26 | Recognition<br>Answering | Memory<br>Retrieval<br>Agent | Training&#8209;free | [Project](https://vision.cs.utexas.edu/projects/PersonalVCL/) |
| **MyEgo**<br>[Ego-Grounding for Personalized Question-Answering in Egocentric Videos](https://arxiv.org/abs/2604.01966) | CVPR'26 | Recognition<br>Answering | In-context | Training&#8209;free | [![Code](https://img.shields.io/github/stars/Ryougetsu3606/MyEgo?style=social&label=Code)](https://github.com/Ryougetsu3606/MyEgo) |
| **CoViP**<br>[Contextualized Visual Personalization in Vision-Language Models](https://arxiv.org/abs/2602.03454) | ICML'26 | Recognition<br>Answering | In-context | Once&nbsp;(RL) | [![Code](https://img.shields.io/github/stars/oyt9306/CoViP?style=social&label=Code)](https://github.com/oyt9306/CoViP)<br>[Project](https://oyt9306.github.io/covip.github.io/)<br>[Data](https://huggingface.co/datasets/Yeongtak/benchmark_CoViP_captioning) |
| **VPTT**<br>[Visual Personalization Turing Test](https://arxiv.org/abs/2601.22680) | CVPR'26 | Image&nbsp;gen<br>Editing | Retrieval | Training&#8209;free | [Project](https://snap-research.github.io/vptt/) |
| **DEPER**<br>[Personalized Image Descriptions from Attention Sequences](https://arxiv.org/abs/2512.06662) | CVPR'26 | Answering | Encoder | Once&nbsp;(SFT) | – |
| **MMPB**<br>[MMPB: It's Time for Multi-Modal Personalization](https://arxiv.org/abs/2509.22820) | NeurIPS'25 | Recognition<br>Answering | In-context | Training&#8209;free | [![Code](https://img.shields.io/github/stars/AIDASLab/MMPB?style=social&label=Code)](https://github.com/AIDASLab/MMPB)<br>[Project](https://aidaslab.github.io/MMPB/)<br>[Data](https://huggingface.co/datasets/snu-aidas/MMPB) |
| **User-VLM 360**<br>[USER-VLM 360: Personalized Vision Language Models with User-aware Tuning for Social Human-Robot Interactions](https://arxiv.org/abs/2502.10636) | ICMI'25 | Recognition<br>Answering | – | Once&nbsp;(SFT)<br>Once&nbsp;(RL) | [![Code](https://img.shields.io/github/stars/hamedR96/User-VLM?style=social&label=Code)](https://github.com/hamedR96/User-VLM)<br>[Project](https://hamedr96.github.io/User-VLM/) |
| **MUSE**<br>[Muse: A Multimodal Conversational Recommendation Dataset with Scenario-Grounded User Profiles](https://arxiv.org/abs/2412.18416) | ACL'25 Findings | Answering | In-context | Training&#8209;free | – |

### Long-term personalization

The user context is a multimodal history that keeps growing. The system must maintain it, find the evidence that matters now, and follow changes over time.

| Method and paper | Venue | Capabilities | Signal pathway | Training | Resources |
|:--|:--|:--|:--|:--|:--|
| **PR-Calibrator**<br>[PersonaTrust: Benchmarking Trustworthy Personalized MLLM Assistants](https://rongpei.org/roxiv/abs/2612.00001) | ICLR'27 | Answering | Agent | Training&#8209;free | – |
| **SMILE**<br>[SMILE: Small-Large Collaboration for Efficient Long-Term MLLM Personalization](https://rongpei.org/roxiv/abs/2612.00002) | ICLR'27 | Recognition<br>Answering | Agent | Once&nbsp;(RL) | – |
| **VIMGer**<br>[Know Me to Draw Me: Towards Personalized Visual Imagination from Long-Term Human–MLLM Assistant Interaction](https://rongpei.org/roxiv/abs/2612.00003) | ICLR'27 | Image&nbsp;gen | In-context | Once&nbsp;(RL) | – |
| **EgoMemory**<br>[EgoMemory: Memory-Augmented Personalized Retrieval for Long-Context Egocentric Video](https://aclanthology.org/2026.findings-acl.362/) | ACL'26 Findings | Recognition | Memory<br>Retrieval<br>Agent | Training&#8209;free | – |
| **GDP**<br>[GDP: Graph-Based Dynamic Personalization for Multimodal Large Language Models](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ray_GDP_Graph-Based_Dynamic_Personalization_for_Multimodal_Large_Language_Models_CVPRF_2026_paper.pdf) | CVPR'26 Findings | Recognition<br>Answering | Memory<br>Retrieval | Once&nbsp;(SFT) | – |
| **LongMP-Bench**<br>[LongMP-Bench: A Benchmark for Multimodal Persona Understanding in Long-Term Dialogues](https://aclanthology.org/2026.findings-acl.1159/) | ACL'26 Findings | Recognition<br>Answering | Memory<br>Retrieval | Training&#8209;free | – |
| **TAME-O**<br>[TAMEing the Open-World Personalization: Towards Open-Set Personalized MLLM Assistant](https://arxiv.org/abs/2611.14118) | NeurIPS'26 | Recognition<br>Answering | Memory<br>Retrieval | Training&#8209;free | [![Code](https://img.shields.io/github/stars/ronpay/TAME-O?style=social&label=Code)](https://github.com/ronpay/TAME-O) |
| **ReasonRec**<br>[ReasonRec: A Reasoning-Augmented Multimodal Agent for Unified Recommendation](https://arxiv.org/abs/2606.28357) | ACL'26 Findings | Answering | In-context<br>Agent | Once&nbsp;(SFT) | – |
| **VisualMem**<br>[Personal Visual Memory from Explicit and Implicit Evidence](https://arxiv.org/abs/2605.28806) | NeurIPS'26 | Recognition<br>Answering | Memory<br>Retrieval | Training&#8209;free | [![Code](https://img.shields.io/github/stars/viettmab/VisualMem?style=social&label=Code)](https://github.com/viettmab/VisualMem)<br>[Project](https://viettmab.github.io/visualmem-page/)<br>[Data](https://huggingface.co/datasets/viettmab/visualmem) |
| **POLAR**<br>[Personalizing Embodied Multimodal Large Language Model Agents over Long-term User Interactions](https://arxiv.org/abs/2605.26256) | arXiv'26 | Recognition<br>Action | Memory<br>Retrieval<br>Agent | Training&#8209;free | – |
| **Drive-My-Way**<br>[Drive My Way: Preference Alignment of Vision-Language-Action Model for Personalized Driving](https://arxiv.org/abs/2603.25740) | CVPR'26 | Action | Encoder | Once&nbsp;(RL) | [![Code](https://img.shields.io/github/stars/tasl-lab/DMW?style=social&label=Code)](https://github.com/tasl-lab/DMW)<br>[Project](https://dmw-cvpr.github.io/)<br>[Data](https://huggingface.co/datasets/tasl-lab/PDD) |
| **PEARL**<br>[PEARL: Personalized Streaming Video Understanding with Runtime-Defined Concepts](https://arxiv.org/abs/2603.20422) | arXiv'26 | Recognition<br>Answering | Memory<br>Retrieval | Training&#8209;free | [![Code](https://img.shields.io/github/stars/Yuanhong-Zheng/PEARL?style=social&label=Code)](https://github.com/Yuanhong-Zheng/PEARL)<br>[Data](https://huggingface.co/datasets/zyh200727/PSVU-Bench) |
| **PersonaVLM**<br>[PersonaVLM: Long-Term Personalized Multimodal LLMs](https://arxiv.org/abs/2604.13074) | CVPR'26 Highlight | Answering | Memory<br>Retrieval<br>Agent | Once&nbsp;(RL) | [![Code](https://img.shields.io/github/stars/MiG-NJU/PersonaVLM?style=social&label=Code)](https://github.com/MiG-NJU/PersonaVLM)<br>[Project](https://personavlm.github.io/)<br>[Data](https://huggingface.co/datasets/ClareNie/Persona-MME) |
| **ATM-Bench**<br>[According to Me: Long-Term Personalized Referential Memory QA](https://arxiv.org/abs/2603.01990) | arXiv'26 | Recognition<br>Answering | Memory<br>Retrieval | Training&#8209;free | [![Code](https://img.shields.io/github/stars/JingbiaoMei/ATM-Bench?style=social&label=Code)](https://github.com/JingbiaoMei/ATM-Bench)<br>[Project](https://atmbench.github.io/)<br>[Data](https://huggingface.co/datasets/Jingbiao/ATM-Bench) |
| **M2A**<br>[M2A: Multimodal Memory Agent with Dual-Layer Hybrid Memory for Long-Term Personalized Interactions](https://arxiv.org/abs/2602.07624) | arXiv'26 | Answering | Memory<br>Retrieval<br>Agent | Training&#8209;free | [![Code](https://img.shields.io/github/stars/Little-Fridge/M2A?style=social&label=Code)](https://github.com/Little-Fridge/M2A) |
| **TAME**<br>[TAMEing Long Contexts in Personalization: Towards Training-Free and State-Aware MLLM Personalized Assistant](https://arxiv.org/abs/2512.21616) | KDD'26 | Recognition<br>Answering | Memory<br>Retrieval | Training&#8209;free | [![Code](https://img.shields.io/github/stars/ronpay/TAME?style=social&label=Code)](https://github.com/ronpay/TAME) |
| **LinkedOut**<br>[LinkedOut: Linking World Knowledge Representation Out of Video LLM for Next-Generation Video Recommendation](https://arxiv.org/abs/2512.16891) | CVPR'26 Findings | Answering | Encoder | Once&nbsp;(SFT) | – |
| **PerTouch**<br>[PerTouch: VLM-Driven Agent for Personalized and Semantic Image Retouching](https://arxiv.org/abs/2511.12998) | AAAI'26 | Editing | Memory<br>Retrieval<br>Agent | Once&nbsp;(SFT) | [![Code](https://img.shields.io/github/stars/Auroral703/PerTouch?style=social&label=Code)](https://github.com/Auroral703/PerTouch)<br>[Project](https://auroral703.github.io/PerTouch/) |
| **VRAgent-R1**<br>[VRAgent-R1: Boosting Video Recommendation with MLLM-based Agents via Reinforcement Learning](https://arxiv.org/abs/2507.02626) | AAAI'26 | Answering | In-context<br>Agent | Once&nbsp;(RL) | [![Code](https://img.shields.io/github/stars/Sranc3/VRAgent-R1?style=social&label=Code)](https://github.com/Sranc3/VRAgent-R1) |
| **MEMENTO**<br>[Embodied Agents Meet Personalization: Investigating Challenges and Solutions Through the Lens of Memory Utilization](https://arxiv.org/abs/2505.16348) | ICLR'26 | Recognition<br>Action | Memory<br>Retrieval<br>Agent | Training&#8209;free | [![Code](https://img.shields.io/github/stars/Connoriginal/MEMENTO?style=social&label=Code)](https://github.com/Connoriginal/MEMENTO)<br>[Project](https://connoriginal.github.io/MEMENTO/) |

## Find systems by mechanism, capability, or application

The same systems, indexed by their other labels. A system appears once for every label it carries.

**By signal pathway**

| Level | Pathway | Systems |
|:--|:--|:--|
| Context | In-context | [VIMGer](https://rongpei.org/roxiv/abs/2612.00003), [ReasonRec](https://arxiv.org/abs/2606.28357), [MyEgo](https://arxiv.org/abs/2604.01966), [CoViP](https://arxiv.org/abs/2602.03454), [MM-R1](https://arxiv.org/abs/2508.11433), [VRAgent-R1](https://arxiv.org/abs/2507.02626), [MMPB](https://arxiv.org/abs/2509.22820), [RePIC](https://arxiv.org/abs/2506.18369), [MUSE](https://arxiv.org/abs/2412.18416), [PVIT](https://arxiv.org/abs/2410.07113) |
| Context | Visual prompt | [VAP](https://arxiv.org/abs/2512.20014), [PeKit](https://arxiv.org/abs/2502.02452), [MC-LLaVA](https://arxiv.org/abs/2411.11706) |
| Context | Retrieval | [EgoMemory](https://aclanthology.org/2026.findings-acl.362/), [GDP](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ray_GDP_Graph-Based_Dynamic_Personalization_for_Multimodal_Large_Language_Models_CVPRF_2026_paper.pdf), [LongMP-Bench](https://aclanthology.org/2026.findings-acl.1159/), [TAME-O](https://arxiv.org/abs/2611.14118), [VisualMem](https://arxiv.org/abs/2605.28806), [POLAR](https://arxiv.org/abs/2605.26256), [ACB](https://arxiv.org/abs/2605.10936), [PEARL](https://arxiv.org/abs/2603.20422), [PersonaVLM](https://arxiv.org/abs/2604.13074), [ATM-Bench](https://arxiv.org/abs/2603.01990), [M2A](https://arxiv.org/abs/2602.07624), [VPTT](https://arxiv.org/abs/2601.22680), [TAME](https://arxiv.org/abs/2512.21616), [PerTouch](https://arxiv.org/abs/2511.12998), [MEMENTO](https://arxiv.org/abs/2505.16348), [PeKit](https://arxiv.org/abs/2502.02452), [Jarvis](https://arxiv.org/abs/2510.22765), [R2P](https://arxiv.org/abs/2503.18623), [RAP](https://arxiv.org/abs/2410.13360) |
| Representation | Soft prompt | [Sync-R1](https://arxiv.org/abs/2605.10445), [OmniPersona](https://arxiv.org/abs/2601.06965), [UniCTokens](https://arxiv.org/abs/2505.14671), [Yo'Chameleon](https://arxiv.org/abs/2504.20998), [PVChat](https://arxiv.org/abs/2503.17069), [MC-LLaVA](https://arxiv.org/abs/2411.11706), [Yo'LLaVA](https://arxiv.org/abs/2406.09400), [MyVLM](https://arxiv.org/abs/2403.14599) |
| Representation | Encoder | [ICPT](https://arxiv.org/abs/2605.31513), [Drive-My-Way](https://arxiv.org/abs/2603.25740), [Ego](https://arxiv.org/abs/2603.09771), [LinkedOut](https://arxiv.org/abs/2512.16891), [DEPER](https://arxiv.org/abs/2512.06662), [Online-PVLM](https://arxiv.org/abs/2511.20056), [Jarvis](https://arxiv.org/abs/2510.22765) |
| System | Memory | [EgoMemory](https://aclanthology.org/2026.findings-acl.362/), [GDP](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ray_GDP_Graph-Based_Dynamic_Personalization_for_Multimodal_Large_Language_Models_CVPRF_2026_paper.pdf), [LongMP-Bench](https://aclanthology.org/2026.findings-acl.1159/), [TAME-O](https://arxiv.org/abs/2611.14118), [VisualMem](https://arxiv.org/abs/2605.28806), [POLAR](https://arxiv.org/abs/2605.26256), [ACB](https://arxiv.org/abs/2605.10936), [PEARL](https://arxiv.org/abs/2603.20422), [PersonaVLM](https://arxiv.org/abs/2604.13074), [ATM-Bench](https://arxiv.org/abs/2603.01990), [M2A](https://arxiv.org/abs/2602.07624), [TAME](https://arxiv.org/abs/2512.21616), [PerTouch](https://arxiv.org/abs/2511.12998), [MEMENTO](https://arxiv.org/abs/2505.16348) |
| System | Agent | [PR-Calibrator](https://rongpei.org/roxiv/abs/2612.00001), [SMILE](https://rongpei.org/roxiv/abs/2612.00002), [EgoMemory](https://aclanthology.org/2026.findings-acl.362/), [ReasonRec](https://arxiv.org/abs/2606.28357), [POLAR](https://arxiv.org/abs/2605.26256), [ACB](https://arxiv.org/abs/2605.10936), [PersonaVLM](https://arxiv.org/abs/2604.13074), [M2A](https://arxiv.org/abs/2602.07624), [PerTouch](https://arxiv.org/abs/2511.12998), [VRAgent-R1](https://arxiv.org/abs/2507.02626), [MEMENTO](https://arxiv.org/abs/2505.16348), [SLC](https://arxiv.org/abs/2508.07260), [R2P](https://arxiv.org/abs/2503.18623) |

**By training regime**

| Training | Systems |
|:--|:--|
| Per user | [Sync-R1](https://arxiv.org/abs/2605.10445), [OmniPersona](https://arxiv.org/abs/2601.06965), [CaT](https://arxiv.org/abs/2503.12999), [UniCTokens](https://arxiv.org/abs/2505.14671), [Yo'Chameleon](https://arxiv.org/abs/2504.20998), [PVChat](https://arxiv.org/abs/2503.17069), [PRPG](https://arxiv.org/abs/2412.16156), [MC-LLaVA](https://arxiv.org/abs/2411.11706), [Yo'LLaVA](https://arxiv.org/abs/2406.09400), [MyVLM](https://arxiv.org/abs/2403.14599) |
| Once (SFT) | [GDP](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ray_GDP_Graph-Based_Dynamic_Personalization_for_Multimodal_Large_Language_Models_CVPRF_2026_paper.pdf), [ReasonRec](https://arxiv.org/abs/2606.28357), [ICPT](https://arxiv.org/abs/2605.31513), [LinkedOut](https://arxiv.org/abs/2512.16891), [DEPER](https://arxiv.org/abs/2512.06662), [PerTouch](https://arxiv.org/abs/2511.12998), [Online-PVLM](https://arxiv.org/abs/2511.20056), [SLC](https://arxiv.org/abs/2508.07260), [User-VLM 360](https://arxiv.org/abs/2502.10636), [RAP](https://arxiv.org/abs/2410.13360), [PVIT](https://arxiv.org/abs/2410.07113) |
| Once (RL) | [SMILE](https://rongpei.org/roxiv/abs/2612.00002), [VIMGer](https://rongpei.org/roxiv/abs/2612.00003), [Sync-R1](https://arxiv.org/abs/2605.10445), [Drive-My-Way](https://arxiv.org/abs/2603.25740), [PersonaVLM](https://arxiv.org/abs/2604.13074), [CoViP](https://arxiv.org/abs/2602.03454), [MM-R1](https://arxiv.org/abs/2508.11433), [VRAgent-R1](https://arxiv.org/abs/2507.02626), [RePIC](https://arxiv.org/abs/2506.18369), [User-VLM 360](https://arxiv.org/abs/2502.10636) |
| Training-free | [PR-Calibrator](https://rongpei.org/roxiv/abs/2612.00001), [EgoMemory](https://aclanthology.org/2026.findings-acl.362/), [LongMP-Bench](https://aclanthology.org/2026.findings-acl.1159/), [TAME-O](https://arxiv.org/abs/2611.14118), [VisualMem](https://arxiv.org/abs/2605.28806), [POLAR](https://arxiv.org/abs/2605.26256), [ACB](https://arxiv.org/abs/2605.10936), [MyEgo](https://arxiv.org/abs/2604.01966), [PEARL](https://arxiv.org/abs/2603.20422), [Ego](https://arxiv.org/abs/2603.09771), [ATM-Bench](https://arxiv.org/abs/2603.01990), [M2A](https://arxiv.org/abs/2602.07624), [VPTT](https://arxiv.org/abs/2601.22680), [TAME](https://arxiv.org/abs/2512.21616), [VAP](https://arxiv.org/abs/2512.20014), [MEMENTO](https://arxiv.org/abs/2505.16348), [PeKit](https://arxiv.org/abs/2502.02452), [Jarvis](https://arxiv.org/abs/2510.22765), [MMPB](https://arxiv.org/abs/2509.22820), [R2P](https://arxiv.org/abs/2503.18623), [MUSE](https://arxiv.org/abs/2412.18416) |
| Synthetic data | [MM-R1](https://arxiv.org/abs/2508.11433), [CaT](https://arxiv.org/abs/2503.12999), [PVChat](https://arxiv.org/abs/2503.17069), [PRPG](https://arxiv.org/abs/2412.16156), [RAP](https://arxiv.org/abs/2410.13360), [PVIT](https://arxiv.org/abs/2410.07113) |

**By capability**

Most systems cover recognition or answering, so only the rarer capabilities are indexed here.

| Capability | Systems |
|:--|:--|
| Image generation | [VIMGer](https://rongpei.org/roxiv/abs/2612.00003), [Sync-R1](https://arxiv.org/abs/2605.10445), [VPTT](https://arxiv.org/abs/2601.22680), [OmniPersona](https://arxiv.org/abs/2601.06965), [MM-R1](https://arxiv.org/abs/2508.11433), [UniCTokens](https://arxiv.org/abs/2505.14671), [Yo'Chameleon](https://arxiv.org/abs/2504.20998) |
| Editing | [VPTT](https://arxiv.org/abs/2601.22680), [OmniPersona](https://arxiv.org/abs/2601.06965), [PerTouch](https://arxiv.org/abs/2511.12998) |
| Action | [POLAR](https://arxiv.org/abs/2605.26256), [Drive-My-Way](https://arxiv.org/abs/2603.25740), [VAP](https://arxiv.org/abs/2512.20014), [MEMENTO](https://arxiv.org/abs/2505.16348) |

**By application**

| Application | Personal signal | Systems |
|:--|:--|:--|
| Driving | How a driver accelerates, brakes, merges, and yields | [Drive-My-Way](https://arxiv.org/abs/2603.25740) |
| Recommendation | Watch, click, and purchase histories | [LinkedOut](https://arxiv.org/abs/2512.16891), [MUSE](https://arxiv.org/abs/2412.18416), [ReasonRec](https://arxiv.org/abs/2606.28357), [VRAgent-R1](https://arxiv.org/abs/2507.02626) |
| Embodied agents | The user's own objects, routines, and profile | [MEMENTO](https://arxiv.org/abs/2505.16348), [POLAR](https://arxiv.org/abs/2605.26256), [User-VLM 360](https://arxiv.org/abs/2502.10636), [VAP](https://arxiv.org/abs/2512.20014) |
| Wearables and personal archives | Egocentric video, photos, and emails | [ACB](https://arxiv.org/abs/2605.10936), [ATM-Bench](https://arxiv.org/abs/2603.01990), [EgoMemory](https://aclanthology.org/2026.findings-acl.362/), [MyEgo](https://arxiv.org/abs/2604.01966), [PEARL](https://arxiv.org/abs/2603.20422) |

## Benchmarks

### Concept-centric benchmarks

These enroll a specific entity and test whether the model knows *it*.

**Static one-shot**

| Benchmark | Task | Modality | Scale | Metrics | Resources |
|:--|:--|:--|:--|:--|:--|
| **GDP Personal Dataset**<br>[CVPR'26 Findings](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ray_GDP_Graph-Based_Dynamic_Personalization_for_Multimodal_Large_Language_Models_CVPRF_2026_paper.pdf) | Recognition | Image | 42 users; 5-10 images each | Positive Acc, Negative Acc, Weighted Acc | – |
| **UnifyBench++**<br>[Sync-R1, NeurIPS'26](https://arxiv.org/abs/2605.10445) | Recognition, VQA, Image generation | Image, Text | 20 inherited concepts | Recall, BLEU, CLIP, DINO, GPT-score | [![Code](https://img.shields.io/github/stars/arctanxarc/UniCTokens?style=social&label=Code)](https://github.com/arctanxarc/UniCTokens/tree/main/sync_r1_grpo) |
| **OmniPBench**<br>[OmniPersona, CVPR'26](https://arxiv.org/abs/2601.06965) | Recognition, VQA, Image generation, Image editing | Image, Text | 20 concepts; 5 edit types | Recall, BLEU, GPT-score, SEMA-C, QUAL-I | – |
| **Personalized-SIMPLER / Personalized-VLABench / Real-World Tabletop**<br>[VAP, ICML'26](https://arxiv.org/abs/2512.20014) | Action | Simulation, Image | 2,031 simulated + 160 real-robot episodes | Success Rate, CMR | [![Code](https://img.shields.io/github/stars/Leesangoh/VAP?style=social&label=Code)](https://github.com/Leesangoh/VAP) |
| **This-Is-My-Img**<br>[PeKit, TMLR'26](https://arxiv.org/abs/2502.02452) | Recognition, VQA | Image, Video | 14 categories; ~2.3K images; 267 video QA pairs | Precision, Pos Acc, Neg Acc, Weighted Acc | – |
| **OP-Eval**<br>[Online-PVLM, arXiv'25](https://arxiv.org/abs/2511.20056) | Recognition, VQA, Captioning | Image | 1,292 concepts; ~3K images; ~30K test instances | Accuracy, Recall, Text Sim | – |
| **Yo'LLaVA++ / MC-LLaVA++**<br>[Jarvis, arXiv'25](https://arxiv.org/abs/2510.22765) | VQA | Text | 40/118 concepts; 480/1,416 QA pairs | Accuracy | – |
| **UnifyBench**<br>[UniCTokens, NeurIPS'25](https://arxiv.org/abs/2505.14671) | Recognition, VQA, Image generation | Image, Text | 20 concepts; 10-15 images each | Recall, BLEU, CLIP, DINO, GPT-score | [![Code](https://img.shields.io/github/stars/arctanxarc/UniCTokens?style=social&label=Code)](https://github.com/arctanxarc/UniCTokens)<br>[Data](https://huggingface.co/datasets/HankYang428/unictokens_data) |
| **PerVA**<br>[R2P, ICCV'25](https://arxiv.org/abs/2503.18623) | Recognition, Captioning | Image | 329 concepts; ~67K images | Pos Acc, Neg Acc, Weighted Acc | [![Code](https://img.shields.io/github/stars/Deepayan137/R2P?style=social&label=Code)](https://github.com/Deepayan137/R2P)<br>[Data](https://drive.google.com/file/d/1VntjTpEIW40hLMhvoIqjATzs1Tjiry31/view) |
| **PVChat eval set**<br>[ICCV'25](https://arxiv.org/abs/2503.17069) | Recognition, VQA | Video | 25 characters; 2,304 videos; 30K+ QA pairs | Accuracy, BLEU, BERTScore | [![Code](https://img.shields.io/github/stars/DavidYan2001/PVChat?style=social&label=Code)](https://github.com/DavidYan2001/PVChat) |
| **PODS / DeepFashion2-4P / DogFaceNet-4P**<br>[PRPG, ICLR'25](https://arxiv.org/abs/2412.16156) | Recognition, Retrieval, Grounding | Image | 100 objects / 169 shirts / 80 dogs | PR-AUC, NDCG, AP, F1 | [![Code](https://img.shields.io/github/stars/ssundaram21/personalized-rep?style=social&label=Code)](https://github.com/ssundaram21/personalized-rep)<br>[Data](https://huggingface.co/datasets/chaenayo/PODS) |
| **P-Bench**<br>[PVIT, ICLR'25](https://arxiv.org/abs/2410.07113) | Recognition, VQA, Captioning | Image, Text | 1,015 QA instances | Accuracy, LongCLIP, Reject Rate | [![Code](https://img.shields.io/github/stars/andyzworks/PVIT?style=social&label=Code)](https://github.com/andyzworks/PVIT) |
| **MC-LLaVA dataset**<br>[arXiv'24](https://arxiv.org/abs/2411.11706) | Recognition, Grounding, Captioning, VQA | Image, Text | 50 multi-concept scenarios; ~2K images; 16.7K QA pairs | Accuracy, BLEU, Recall | [![Code](https://img.shields.io/github/stars/arctanxarc/MC-LLaVA?style=social&label=Code)](https://github.com/arctanxarc/MC-LLaVA)<br>[Data](https://drive.google.com/file/d/1RgpLbNGaSYav0qVCw3gmVT1fRjyyk9VQ/view) |
| **Yo'LLaVA eval set**<br>[NeurIPS'24](https://arxiv.org/abs/2406.09400) | Recognition, VQA | Image, Text | 40 subjects; ~13.7K test images; 571 QA pairs | Accuracy | [![Code](https://img.shields.io/github/stars/WisconsinAIVision/YoLLaVA?style=social&label=Code)](https://github.com/WisconsinAIVision/YoLLaVA)<br>[Data](https://huggingface.co/datasets/thaoshibe/YoLLaVA) |
| **MyVLM eval set**<br>[ECCV'24](https://arxiv.org/abs/2403.14599) | Recognition, Captioning | Image, Text | 45 concepts; 680+ image-caption pairs | Recall, CLIP-Score, Sent Sim | [![Code](https://img.shields.io/github/stars/snap-research/MyVLM?style=social&label=Code)](https://github.com/snap-research/MyVLM) |

**Contextualized**

| Benchmark | Task | Modality | Scale | Metrics | Resources |
|:--|:--|:--|:--|:--|:--|
| **MMPB**<br>[NeurIPS'25](https://arxiv.org/abs/2509.22820) | Recognition, VQA | Image, Text, Dialogue | 111 concepts; 10,017 image-query pairs | Accuracy | [![Code](https://img.shields.io/github/stars/AIDASLab/MMPB?style=social&label=Code)](https://github.com/AIDASLab/MMPB)<br>[Data](https://huggingface.co/datasets/snu-aidas/MMPB) |

**Long-term**

| Benchmark | Task | Modality | Scale | Metrics | Resources |
|:--|:--|:--|:--|:--|:--|
| **PEARL-Bench** (now PSVU-Bench)<br>[arXiv'26](https://arxiv.org/abs/2603.20422) | Recognition, VQA | Streaming video | 132 videos; 2,173 QA pairs | Accuracy | [![Code](https://img.shields.io/github/stars/Yuanhong-Zheng/PEARL?style=social&label=Code)](https://github.com/Yuanhong-Zheng/PEARL)<br>[Data](https://huggingface.co/datasets/zyh200727/PSVU-Bench) |
| **LCMP**<br>[TAME, KDD'26](https://arxiv.org/abs/2512.21616) | Recognition, VQA | Image, Dialogue, Text | 30 concepts; 420 dialogues; 420 questions | ACC-C, ACC-F, SPR-L, SPR-S | [![Code](https://img.shields.io/github/stars/ronpay/TAME?style=social&label=Code)](https://github.com/ronpay/TAME) |

### User-centric benchmarks

These supply a long, mixed personal record and test whether the model knows *the user*.

**Contextualized**

| Benchmark | Task | Modality | Scale | Metrics | Resources |
|:--|:--|:--|:--|:--|:--|
| **Personal-VCL-Bench**<br>[ACB, arXiv'26](https://arxiv.org/abs/2605.10936) | Recognition, Grounding, VQA | Image, Egocentric video | 7 tasks; 2,255 context-query instances | Accuracy, Acc@IoU0.5 | [Project](https://vision.cs.utexas.edu/projects/PersonalVCL/) |
| **MyEgo**<br>[CVPR'26](https://arxiv.org/abs/2604.01966) | VQA, Recognition | Egocentric video | 541 videos (avg 9.2 min); 5,012 QA pairs | Accuracy, MatchScore | [![Code](https://img.shields.io/github/stars/Ryougetsu3606/MyEgo?style=social&label=Code)](https://github.com/Ryougetsu3606/MyEgo) |
| **CoViP diagnostics (LSD / LAR / ITR)**<br>[ICML'26](https://arxiv.org/abs/2602.03454) | Retrieval, VQA | Image, Dialogue, Text | 50 identities; 500 multi-dialogue contexts | Word-F1, LLM-Match, Trigger-Rate | [![Code](https://img.shields.io/github/stars/oyt9306/CoViP?style=social&label=Code)](https://github.com/oyt9306/CoViP) |
| **CoViP-Cap (CapEval-QAs)**<br>[ICML'26](https://arxiv.org/abs/2602.03454) | Captioning | Image, Dialogue, Text | 188 identities; 1.3K test instances | Acc+, Acc- | [![Code](https://img.shields.io/github/stars/oyt9306/CoViP?style=social&label=Code)](https://github.com/oyt9306/CoViP)<br>[Data](https://huggingface.co/datasets/Yeongtak/benchmark_CoViP_captioning) |
| **VPTT-Bench**<br>[CVPR'26](https://arxiv.org/abs/2601.22680) | Image generation, Image editing | Text, Image | 10,000 personas; 1,000 rendered galleries; 120K evaluations | VPTT Score, VLM judge, Human rating | [Project](https://snap-research.github.io/vptt/) |
| **Bias Evaluation Set (BiasVision-DPO)**<br>[User-VLM 360, ICMI'25](https://arxiv.org/abs/2502.10636) | Dialogue | Image, Text | 100 evaluation entries | Precision, Recall, F1 | [![Code](https://img.shields.io/github/stars/hamedR96/User-VLM?style=social&label=Code)](https://github.com/hamedR96/User-VLM) |
| **ElderlyTech-VQA Bench**<br>[User-VLM 360, ICMI'25](https://arxiv.org/abs/2502.10636) | VQA | Image, Text | 144 image-QA triplets | ROUGE-1, BERTScore | [![Code](https://img.shields.io/github/stars/hamedR96/User-VLM?style=social&label=Code)](https://github.com/hamedR96/User-VLM) |
| **Face Task Bench**<br>[User-VLM 360, ICMI'25](https://arxiv.org/abs/2502.10636) | Recognition | Image, Text | 6 tasks; 1,200 entries | Precision, Recall, F1 | [![Code](https://img.shields.io/github/stars/hamedR96/User-VLM?style=social&label=Code)](https://github.com/hamedR96/User-VLM) |
| **User-VQA Bench**<br>[User-VLM 360, ICMI'25](https://arxiv.org/abs/2502.10636) | VQA | Image, Text | 500 held-out QA samples | ROUGE-1, BERTScore | [![Code](https://img.shields.io/github/stars/hamedR96/User-VLM?style=social&label=Code)](https://github.com/hamedR96/User-VLM) |
| **MUSE**<br>[ACL'25 Findings](https://arxiv.org/abs/2412.18416) | Recommendation, Dialogue | Image, Dialogue | 7K conversations; 83K utterances; 13.7K items | Recall@10/20, MRR@10, NDCG | – |

**Long-term**

| Benchmark | Task | Modality | Scale | Metrics | Resources |
|:--|:--|:--|:--|:--|:--|
| **PersonaTrust**<br>[PR-Calibrator, ICLR'27](https://rongpei.org/roxiv/abs/2612.00001) | VQA, Dialogue | Image, Dialogue, Text | 150 personas + 44 concepts; 1,682 questions (3,298 instances) | ACC, F/P/A-ACC, PCA-ACC, GFP, FT | – |
| **LongPersona-MME**<br>[SMILE, ICLR'27](https://rongpei.org/roxiv/abs/2612.00002) | VQA, Dialogue | Image, Dialogue, Text | 256K context window; 50 personas; 621 MCQs; 124 alignment pairs | Accuracy | – |
| **VIMG-Bench**<br>[VIMGer, ICLR'27](https://rongpei.org/roxiv/abs/2612.00003) | Image generation | Image, Dialogue, Text | 100 users; 6 domains (30 subdomains); 3K T2I requests; 168K history/user | VScore-P, VScore-S | – |
| **EgoMemory**<br>[ACL'26 Findings](https://aclanthology.org/2026.findings-acl.362/) | Retrieval | Egocentric video | 45 participants; 245 videos; 639 queries | mR@1, mR@2, mR@3 | – |
| **GDP PQA Dataset**<br>[CVPR'26 Findings](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ray_GDP_Graph-Based_Dynamic_Personalization_for_Multimodal_Large_Language_Models_CVPRF_2026_paper.pdf) | VQA | Image, Dialogue, Text | 835 preference QA pairs | Consistency, Update, Weighted Acc | – |
| **LongMP-Bench**<br>[ACL'26 Findings](https://aclanthology.org/2026.findings-acl.1159/) | VQA, Recognition, Dialogue | Image, Dialogue, Text | 150 users; avg 14 sessions and 153 turns each | Accuracy, LLM-Score, BLEU-3 | – |
| **VisualMem eval set**<br>[NeurIPS'26](https://arxiv.org/abs/2605.28806) | Recognition, VQA | Image, Dialogue, Text | 10 personas; 1,717 events; 696 questions | Accuracy | [![Code](https://img.shields.io/github/stars/viettmab/VisualMem?style=social&label=Code)](https://github.com/viettmab/VisualMem)<br>[Data](https://huggingface.co/datasets/viettmab/visualmem) |
| **Personalized Driving Dataset (PDD)**<br>[Drive-My-Way, CVPR'26](https://arxiv.org/abs/2603.25740) | Action | Egocentric video, Simulation, Text | 30 drivers; 20 routes; 4 scenario types | AS, Ratings, DS | [![Code](https://img.shields.io/github/stars/tasl-lab/DMW?style=social&label=Code)](https://github.com/tasl-lab/DMW)<br>[Data](https://huggingface.co/datasets/tasl-lab/PDD) |
| **Persona-MME**<br>[PersonaVLM, CVPR'26 Highlight](https://arxiv.org/abs/2604.13074) | VQA, Dialogue | Image, Dialogue, Text | 200 personas; 2,000+ evaluation cases | Accuracy, Win-Rate | [![Code](https://img.shields.io/github/stars/MiG-NJU/PersonaVLM?style=social&label=Code)](https://github.com/MiG-NJU/PersonaVLM)<br>[Data](https://huggingface.co/datasets/ClareNie/Persona-MME) |
| **ATM-Bench / ATM-Bench-Hard**<br>[arXiv'26](https://arxiv.org/abs/2603.01990) | VQA, Retrieval | Image, Video, Text | ~4 years of personal memory (~11K items); 1,038 QA pairs | QS, R@10, Joint@10 | [![Code](https://img.shields.io/github/stars/JingbiaoMei/ATM-Bench?style=social&label=Code)](https://github.com/JingbiaoMei/ATM-Bench)<br>[Data](https://huggingface.co/datasets/Jingbiao/ATM-Bench) |
| **M2A eval set**<br>[arXiv'26](https://arxiv.org/abs/2602.07624) | VQA | Dialogue, Image, Text | 10 conversations; avg 621 turns; 214 images | Accuracy | [![Code](https://img.shields.io/github/stars/Little-Fridge/M2A?style=social&label=Code)](https://github.com/Little-Fridge/M2A) |
| **MEMENTO**<br>[ICLR'26](https://arxiv.org/abs/2505.16348) | Action | Simulation, Text | 438 episodes; 12 scenes | PC, SR | [![Code](https://img.shields.io/github/stars/Connoriginal/MEMENTO?style=social&label=Code)](https://github.com/Connoriginal/MEMENTO) |

## Surveys

| Paper | Venue | Focus |
|:--|:--|:--|
| [Personalizing Multimodal Large Language Models: Targets, Capabilities, and Mechanisms](https://arxiv.org/abs/2612.41901) | arXiv'26 | Personalized MLLM assistants (the paper behind this list) |
| [Personalized Generation In Large Model Era: A Survey](https://arxiv.org/abs/2503.02614) | ACL'25 | Personalized generation across modalities |
| [Personalized Multimodal Large Language Models: A Survey](https://arxiv.org/abs/2412.02142) | arXiv'24 | Personalized MLLMs, by downstream task |
| [A Survey of Personalized Large Language Models: Progress and Future Directions](https://arxiv.org/abs/2502.11528) · [List](https://github.com/JiahongLiu21/Awesome-Personalized-Large-Language-Models) | arXiv'25 | Personalized LLMs |
| [Personalization of Large Language Models: A Survey](https://arxiv.org/abs/2411.00027) | TMLR'25 | Personalized LLMs |
| [Two Tales of Persona in LLMs: A Survey of Role-Playing and Personalization](https://arxiv.org/abs/2406.01171) · [List](https://github.com/MiuLab/PersonaLLM-Survey) | EMNLP'24 Findings | Role-playing and personalization |
| [The benefits, risks and bounds of personalizing the alignment of large language models to individuals](https://doi.org/10.1038/s42256-024-00820-y) | Nat. Mach. Intell.'24 | Risks and limits of personalized alignment |

## Contributing

Missing a paper, or spotted a wrong link or label? Please open an issue or a pull request. The title and a link are enough for an issue.

**In scope:** work that involves a non-text modality (image, video, embodied action, and so on) *and* adapts an MLLM-based system to a specific user's concepts, identity, preferences, or history.

**Out of scope:** subject-driven generation with diffusion models alone, and personalization of text-only LLMs.

To add a system, copy this row into the matching table, newest first, and use the labels from the [taxonomy](#taxonomy):

```markdown
| **Name**<br>[Full paper title](https://arxiv.org/abs/XXXX.XXXXX) | CVPR'26 | Recognition<br>Answering | Retrieval<br>Memory | Training-free | [![Code](https://img.shields.io/github/stars/OWNER/REPO?style=social&label=Code)](https://github.com/OWNER/REPO)<br>[Project](https://example.com)<br>[Data](https://example.com) |
```

## Citation

```bibtex
@misc{hong2026personalizing,
  title         = {Personalizing Multimodal Large Language Models: Targets, Capabilities, and Mechanisms},
  author        = {Hong, Rongpei and Lang, Jian and Zhou, Fan},
  year          = {2026},
  eprint        = {2612.41901},
  archivePrefix = {arXiv}
}
```

## License

Released under the [MIT License](LICENSE). Papers, code, and datasets linked here keep their own licenses.
