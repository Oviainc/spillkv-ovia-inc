![Ovia Inc — l'architecture mémoire à quatre niveaux de SpillKV, tirée du dépôt en amont](assets/fig1_paradigm.png)

# Ovia Inc — Fork SpillKV

**Note de fork.** Ce dépôt est un fork de [Yingming-Mao/SpillKV](https://github.com/Yingming-Mao/SpillKV), conservé dans la collection Ovia Inc pour le volet de l'inférence à long contexte. Le crédit en amont revient à Yingming Mao et Siyuan Feng (Université Xi'an Jiaotong et Shanghai Innovation Institute). Licence : Apache License 2.0, préservée depuis le dépôt en amont ; le fichier LICENSE en amont est la forme courte qui incorpore les conditions Apache 2.0 par référence, avec la ligne de copyright au nom des deux auteurs.

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des systèmes qui répondent, apprennent, créent, immergent, sécurisent et durent, le tout géré de bout en bout.

## Ce que c'est

SpillKV est le dépôt de code de l'article « Forgetting Is Affordable When Information Is Recoverable: Unbounded-Context Hybrid LLMs with O(1) GPU Memory » (arXiv 2612.24831). La conception divise la mémoire de long contexte en quatre niveaux : L0, une petite fenêtre récente avec jetons puits épinglés ; L1, un résumé récurrent de taille fixe porté par les couches Gated DeltaNet d'un squelette hybride ; L2, un stock borné de passages verbatim en pages de huit jetons ; et L3, la transcription complète conservée en texte brut sur la machine hôte, cherchée et relue à la demande. L'état GPU reste constant quand le contexte grandit : l'article rapporte 73.5 à 76.9 MiB par requête au préremplissage et 17.03 GiB constants par appareil de 1M à 4M de jetons sur Qwen3.5-9B. Au moment du fork, le dépôt en amont est une page de présentation : README, licence et deux figures, le code d'entraînement et d'inférence, les adaptateurs et le noyau étant annoncés comme à venir dans la liste de publication en amont, et aucun poids encore dans le dépôt Hugging Face compagnon.

## Histoire

Le motif que ce fork consigne est celui de l'oubli récupérable : un système de long contexte qui reste dans un budget mémoire fixe en gardant le texte verbatim hors du GPU et en le relisant seulement quand une question l'exige. Cette forme compte partout où le travail OVIA traite de longs documents, de longues transcriptions ou de longs historiques d'agents sur du matériel modeste. Nous avons forké SpillKV le 22 décembre 2026, sur l'ordre de développement de Ja, quelques jours après la parution du préprint et du dépôt. Le fork ne revendique rien au-delà de la conservation : la méthode, les chiffres et le calendrier de publication sont le travail des auteurs, et la publication du code en amont n'avait pas encore eu lieu au moment du fork. Un premier prototype OVIA de la logique des niveaux, construit localement à partir de la description de l'article et signalant clairement où des substituts remplacent les composants entraînés, est consigné dans nos notes de développement.

## Ce que nous en gardons

- La conception en niveaux : état GPU constant, mémoire verbatim hors du GPU, et relecture comme opération de premier plan.
- La conception de la mesure : rappel de clés d'accès apparié à des profondeurs fixées, noté exact aux bornes et strict, comme test honnête de toute affirmation de long contexte.
- Une veille sur la liste de publication en amont : l'arrivée du code, des adaptateurs et du noyau changerait ce sur quoi un développement peut s'appuyer.
- Une base de référence pour le prototype local de la logique des niveaux et son harnais de rappel dans le volet OVIA de l'inférence à long contexte.

# SpillKV: Forgetting Is Affordable When Information Is Recoverable

<p align="center">
  <strong>Forgetting Is Affordable When Information Is Recoverable:<br/>Unbounded-Context Hybrid LLMs with <em>O</em>(1) GPU Memory</strong>
</p>

<p align="center">
  <a href="https://github.com/Yingming-Mao">Yingming Mao</a><sup>1,2</sup> &nbsp;&middot;&nbsp;
  Siyuan Feng<sup>2</sup>
</p>

<p align="center">
  <sup>1</sup>Xi'an Jiaotong University &nbsp;&nbsp;&nbsp; <sup>2</sup>Shanghai Innovation Institute
</p>

<p align="center">
  <a href="https://huggingface.co/SII-YmMao/SpillKV"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Models%20%26%20Adapters-yellow" alt="Hugging Face"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/arXiv-Preprint%20(Coming%20Soon)-b31b1b.svg" alt="arXiv">
</p>

---

> **Remember what matters. Forget what can be recovered. Know when and where to read again.**

<p align="center">
  <img src="assets/fig1_paradigm.png" width="100%" alt="SpillKV Four-Tier Memory Architecture"/>
</p>

## Overview

Conventional long-context language models treat unbounded context as *never forgetting*, retaining a linearly growing $O(T)$ KV cache inside GPU HBM. **SpillKV** builds on a complementary principle: **forgetting is affordable when information is recoverable**.

SpillKV organizes hybrid recurrent–attention LLMs (e.g., Qwen3.5-9B and sparse MoE Qwen3.6-35B-A3B) into four cooperating memory tiers separating constant **$O(1)$ GPU HBM (L0–L2, 73.5–76.9 MiB/req at prefill)** from inexpensive **$O(T)$ external host text (L3, ~4–8 MB per 1M tokens)**:

- **L0 — Working Memory:** Fixed local attention window ($W=256$) with pinned prompt sinks.
- **L1 — Continuous Associative Memory:** Gated DeltaNet (GDN) recurrent states adapted via **Dual-Mode Identity Anchoring**, preserving general capabilities while restoring long-range associative gist.
- **L2 — Selective Verbatim Memory:** A lightweight shared eight-token page router guided by GDN write/decay signals and trained with **annealed continuous-sigmoid gating**, paired with **compact pre-RoPE position re-indexing** for non-contiguous memory pages at native RoPE frequencies.
- **L3 — External Memory:** Read-only host transcript queried via index-free file search and calibrated via **frozen-prefill group-normalized RL**, appending retrieved excerpts into L0 and naturally updating L1 with zero prefix KV recomputation ($\text{L3} \to \text{L0} \to \text{L1}$).

---

## Key Empirical Highlights

### 1. Pillar I — Forgetting Is Affordable (Five-Benchmark Conservation, $n=64$/task)

| Model | Configuration | MMLU-Pro | IFEval | HumanEval | MATH-500 | GPQA-D | **Mean** |
|---|---|---:|---:|---:|---:|---:|---:|
| **Qwen3.5-9B** | Stock Full | 76.56 | **89.06** | 96.88 | 73.44 | 76.56 | 82.50 |
| **Qwen3.5-9B** | **Dual-Mode Full** | **81.25** | 85.94 | **98.44** | **78.13** | **78.13** | **84.38** |
| **Qwen3.5-9B** | Dual-Mode ($KV{=}2048$) | 75.00 | 85.94 | 96.88 | 71.88 | 71.88 | 80.31 |
| **Qwen3.6-35B-A3B** | Stock Full | 75.00 | 79.69 | **98.44** | 71.88 | 79.69 | 80.94 |
| **Qwen3.6-35B-A3B** | **Dual-Mode Full** | **75.00** | 79.69 | **98.44** | **78.13** | **84.38** | **83.13** |
| **Qwen3.6-35B-A3B** | Dual-Mode ($KV{=}2048$) | 68.75 | 81.25 | 98.44 | 71.88 | 82.81 | 80.63 |

### 2. Pillar II — Information Is Recoverable (4M Selective Recall & 1M Adaptive S-Curve)

- **128K Retrieval ($n=10$/task, 9B, $KV\le 768$):** **100.0%** S-NIAH, **90.0%** MK-NIAH-4, **100.0%** four-assignment single-chain Variable Tracking ($0/3$ question-only control on every task).
- **Paired 9-Depth 4M Passkey Recall ($5{,}461\times$ GQA Compression):** On identical 4,194,304-token Qwen3.5-9B streams across 10%–90% depth, compact pre-RoPE achieves **8/9 (88.9%)** numeric-boundary recall (**5/9** strict clean, flat **17.06 GiB**, **17.9K tok/s**) where $16\times$ YaRN collapses to **1/9 (11.1%)**. On Qwen3.6-35B-A3B, compact pre-RoPE reaches **3/3 (100%)** across 1M, 2M, and 4M (flat **34.17 GiB/dev**, **10.1K tok/s**).
- **1M Density Phase Diagram & Adaptive Switching ($\approx 1\text{M}$ tokens, $KV\le 768$, $K=1 \to 10^4$):** Direct L0+L1+L2 ($S=4$) answers **100%** through $K=10$ with **0 lookups** before saturating at $K=100$; telemetry-aware **SpillKV L0–L3 (Adaptive RL)** sustains **100%** through **$K=10{,}000$** while shifting external tool calls smoothly from **0%** ($0.00\times$) at $K=1$ to **70%** ($0.70\times$) at $K=10$ and **100%** ($1.00\times$) for $K\ge 100$ (vs. always-100% lookups at $1.12\times$–$2.19\times$ for matched Frozen SlidingWin+L3), and achieves **100/100/100%** on 1M Hot/Cold/Overwrite with **0% tools on Hot**.

<p align="center">
  <img src="assets/fig_phase_diagram.png" width="100%" alt="1M Memory Hierarchy Phase Diagram"/>
</p>

### 3. External Recovery Across 1M and Public Long-Context / Code Suites ($KV\le 768$)

| Model | Benchmark | SlidingWin + L3 (Frozen) | SpillKV + L3 (ZS) | **SpillKV + L3 (RL)** |
|---|---|---:|---:|---:|
| **Qwen3.5-9B** | 1M Hot / Cold / Overwrite | 66.7 / 33.3 / 66.7 | 66.7 / 66.7 / 0.0 | **100.0 / 100.0 / 100.0** |
| **Qwen3.5-9B** | AA-LCR 100K ($n=24$) | 9.3 | 6.5 | **16.7** |
| **Qwen3.5-9B** | LongBench-v2 CodeRepo ($n=3$) | 0.0 (0/3) | 0.0 (0/3) | **66.7 (2/3)** |
| **Qwen3.5-9B** | $\infty$Bench Code.Debug ($n=8$) | 25.0 (2/8) | 0.0 (0/8) | **37.5 (3/8)** |
| **Qwen3.5-9B** | LongMemEval ($n=24$, calls) | **46.1** (2.21) | 26.0 (1.04) | 45.0 (2.46, +19.0 vs. ZS) |
| **Qwen3.6-35B-A3B** | 1M Hot / Cold / Overwrite | 100 / 100 / 100 | 100 / 67 / 100 | **100.0 / 100.0 / 100.0** |
| **Qwen3.6-35B-A3B** | AA-LCR 100K ($n=24$) | 10.5 | 6.7 | **13.4** |
| **Qwen3.6-35B-A3B** | LongBench-v2 All / Code | 25.0 / **33.3** | 20.8 / 0.0 | **29.2 / 33.3** |
| **Qwen3.6-35B-A3B** | $\infty$Bench Code.Debug ($n=8$) | **37.5** | 0.0 | 12.5 |
| **Qwen3.6-35B-A3B** | LongMemEval ($n=24$, calls) | 20.5 (1.62) | 38.3 (1.79) | **45.3** (1.88, +24.8 pts; 56.7 Full-GQA ref) |

---

## Release Checklist

We are packaging the clean open-source release and lightweight adapters for public release within 48 hours of arXiv posting:

- [x] Preprint & core empirical evaluation (Qwen3.5-9B & Qwen3.6-35B-A3B)
- [ ] Clean training & inference code (Dual-Mode L1 Awakening, Continuous-Sigmoid L2 Router, Compact Pre-RoPE, Frozen-Prefill RL) — *coming soon*
- [ ] Lightweight adapters & router weights on [Hugging Face (`SII-YmMao/SpillKV`)](https://huggingface.co/SII-YmMao/SpillKV) — *coming soon*
- [ ] Single-H100 Triton Paged-Ring kernel & vLLM V1 single-block allocator prototype — *coming soon*

---

## Citation

```bibtex
@article{mao2026spillkv,
  title   = {Forgetting Is Affordable When Information Is Recoverable: Unbounded-Context Hybrid LLMs with O(1) GPU Memory},
  author  = {Mao, Yingming and Feng, Siyuan},
  journal = {arXiv preprint},
  year    = {2026}
}
```
