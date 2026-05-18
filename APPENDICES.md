# Supplementary Material

**Paper:** A Systematic Literature Review of Text- and Image-Based Fake News Detection Methods

**Authors:** Dinh Tuan Long, Le Ngoc An*, Dinh Thai Duong

**Corresponding author:** anln@hou.edu.vn

---

## Appendix A — Quality Assessment of Reviewed Studies

Table A1 presents quality scores for all 70 accepted studies across the seven criteria described in Section 3.3. Each study was assessed independently by two reviewers (Cohen's Kappa = 0.82). Of the 70 studies, 49 (70.0%) achieved high quality (10–14 points) and 21 (30.0%) achieved medium quality (6–9 points).

**Table A1. Quality distribution by criterion (PRISMA-modified, n = 70)**

| No. | Assessment Criterion | High (%) | Medium (%) | Not met (%) |
|-----|----------------------|----------|------------|-------------|
| 1 | Clarity of research objective | 94.3 | 5.7 | 0.0 |
| 2 | Appropriateness and scale of data | 78.6 | 20.0 | 1.4 |
| 3 | Methodological rigor | 85.7 | 12.9 | 1.4 |
| 4 | Completeness of empirical evaluation | 82.9 | 15.7 | 1.4 |
| 5 | Comparison with baseline/SOTA | 71.4 | 22.9 | 5.7 |
| 6 | Clarity of results reporting | 88.6 | 10.0 | 1.4 |
| 7 | Reproducibility (public code/data) | 44.3 | 37.1 | 18.6 |

> Criterion 7 shows the highest "not met" rate because many studies do not publicly release source code or training data.

---

## Appendix B — Catalogue of 70 Reviewed Studies

Studies are classified by dominant method. Foundational works (baseline architectures, standard datasets, surveys) are labelled *[foundation]*.

**Summary:** 48 core experimental studies (2021–2025) + 22 foundational/survey/benchmark works.

| Category | Core studies | % |
|----------|-------------|---|
| Transformer/BERT | 24 | 50.0% |
| Multimodal | 12 | 25.0% |
| GNN | 5 | 10.4% |
| LLMs | 7 | 14.6% |
| **Total** | **48** | **100%** |

---

### B.I — Transformer/BERT-Based Methods
*(32 reviewed; 24 core experimental studies 2021–2025)*

| No. | Author (Year) | Method / Model | Dataset | Main Results |
|-----|---------------|----------------|---------|--------------|
| 1 | Al-alshaqi et al. (2025) | BERT + OCR multimodal | TRUTHSEEKER, ISOT, WELFAKE | Acc 99.97%; F1 0.98 |
| 2 | Al-alshaqi et al. (2024) | Ensemble: BERT + DistilBERT + SVM + LightGBM | FakeNewsNet, ISOT | Acc 98.5% |
| 3 | Alghamdi et al. (2022) | BERT vs. traditional ML/DL | ISOT, COVID-19 | Acc 96.0% |
| 4 | Alghamdi et al. (2023) | CT-BERT + BiGRU | COVID-19 Twitter | F1 0.98 |
| 5 | Azizah et al. (2023) | ALBERT vs. BERT, RoBERTa | Bahasa Indonesia FN | Acc 87.6% |
| 6 | Essa et al. (2023) | BERT + LightGBM hybrid | FakeNewsNet, ISOT | Acc 97.3% |
| 7 | Farokhian et al. (2024) | Dual BERT | ISOT, FakeNewsNet | Acc 98.2% |
| 8 | Goldani et al. (2021) | CNN with margin loss | LIAR, ISOT | Acc 93.1% |
| 9 | Gundapu & Mamidi (2021) | Ensemble BERT + ALBERT + XLNet | Constraint-AI COVID-19 | F1 0.986 |
| 10 | Hashmi et al. (2024) | FastText + DL + XAI | ISOT, WELFake | Acc 97.4% |
| 11 | Hieu et al. (2020) | PhoBERT + Ensemble (Vietnamese) | ReINTEL | Acc 88% |
| 12 | Kaliyar et al. (2021) | FakeBERT (BERT + CNN) | Kaggle Real-World FN | Acc 98.9% |
| 13 | Khan et al. (2021) | ML/DL/BERT benchmark study | 5 datasets | Multiple results |
| 14 | Le et al. (2024) | LGBM + NLP (Vietnamese) | Facebook VN (5K) | Acc 88.21% |
| 15 | Pham H.T. et al. (2021) | PhoBERT + TF-IDF + CNN (Vietnamese) | ReINTEL (4K) | Acc 85%; F1 0.84 |
| 16 | Pham K.D. et al. (2023) | vELECTRA + handcrafted features (Vietnamese) | ReINTEL | AUC 0.9575 |
| 17 | Raza & Ding (2022) | Transformer + social context | FakeNewsNet, NELA-GT | Acc 92.8% |
| 18 | Sahoo & Gupta (2021) | Multi-feature DL | Facebook fake news | Acc 99.4% |
| 19 | Szczepański et al. (2021) | BERT + XAI (explainability) | ISOT | Acc 97.1% |
| 20 | Tran et al. (2025) | Transformer + PhoBERT (Vietnamese) | Facebook VN | Acc 87% |
| 21 | Trinh et al. (2021) | vELECTRA hybrid (Vietnamese) | ReINTEL | Acc 87%; F1 0.86 |
| 22 | Vo et al. (2022) | CNN + RNN (Vietnamese) | Facebook VN (4K) | Acc 85% |
| 23 | Wu et al. (2024) | BERT robust against LLM-style attacks | FakeNewsNet, GossipCop | F1 +5.8% |
| 24 | Zhang et al. (2023) | CT-BERT + BiGRU | COVID-19 | F1 0.98 |
| 25 | Zhu et al. (2022) | BERT with entity debiasing | FakeNewsNet, Weibo | Acc 94.1% |
| 26 | Allcott & Gentzkow (2017) *[foundation]* | ML analysis of electoral fake news | Facebook 2016 | Conceptual reference |
| 27 | D'Ulizia et al. (2021) *[foundation]* | Dataset evaluation for ML/BERT | 15 standard datasets | Benchmark synthesis |
| 28 | Devlin et al. (2019) *[foundation]* | BERT pre-training | GLUE, SQuAD | Foundational reference |
| 29 | Liu Y. et al. (2019) *[foundation]* | RoBERTa pre-training | GLUE | Foundational reference |
| 30 | Vaswani et al. (2017) *[foundation]* | Original Transformer | WMT 2014 | Foundational reference |
| 31 | Wang W.Y. (2017) *[foundation]* | Hybrid CNN on LIAR | LIAR (12.8K) | Acc 27.4% (6-class) |
| 32 | Shu et al. (2017) *[foundation]* | Data mining for FND | Multiple | Conceptual reference |

---

### B.II — Multimodal Methods
*(18 reviewed; 12 core experimental studies 2021–2025)*

| No. | Author (Year) | Method / Model | Dataset | Main Results |
|-----|---------------|----------------|---------|--------------|
| 33 | Abdali et al. (2024) *[survey]* | Survey: multimodal misinformation | Multiple | Trend synthesis |
| 34 | Chen Y. et al. (2023) | Image-caption bridged fusion | Weibo, Twitter | Acc 88.7% |
| 35 | Khattar et al. (2019) *[foundation]* | MVAE (multimodal BiVAE) | Weibo, Twitter | Acc 82.4% |
| 36 | Kumari & Ekbal (2021) | AMFB (BERT + VGG-19, Bilinear) | FakeNewsNet, MediaEval | Acc 93.2% |
| 37 | Li J. et al. (2023) | Cross-modal consistency learning | Weibo, Twitter | Acc 91.3% |
| 38 | Luvembe et al. (2024) | CAF-ODNN attention fusion | Weibo, GossipCop | Acc 92.9% |
| 39 | Mohawesh et al. (2025) | Multimodal ensemble (text + image) | Multiple | Acc 96% |
| 40 | Nakamura et al. (2020) *[foundation]* | Hybrid text + image on Fakeddit | Fakeddit (1M+) | Acc 92.5% |
| 41 | Nguyen T.C. et al. (2022) | v3MFND (multi-domain multimodal, Vietnamese) | Vietnamese dataset | Multiple results |
| 42 | Qi et al. (2021) | Entity-enhanced multimodal | Weibo, Twitter | F1 0.855 |
| 43 | Qian et al. (2021) | HMCAN hierarchical attention | Weibo, PHEME | Acc 88.5% |
| 44 | Segura-Bedmar & Alonso-Bartolome (2022) | BERT + ResNet | Fakeddit | Acc 91.8% |
| 45 | Singhal et al. (2019) *[foundation]* | SpotFake (BERT + VGG-19) | Weibo, Twitter | Acc 85.8% |
| 46 | Wang J. et al. (2024) | FND-LLM (BERT + CLIP + LLM) | Weibo, GossipCop, PolitiFact | Acc 94.3% |
| 47 | Wang L. et al. (2023) | COOLANT contrastive learning | Weibo, PolitiFact | Acc 92.7% |
| 48 | Wang Y. et al. (2018) *[foundation]* | EANN adversarial event | Weibo, Twitter | Acc 82.7% |
| 49 | Yuan et al. (2023) | BERT-CLIP with domain-adversarial GAT | Fakeddit | Acc 92.5% |
| 50 | Zhou X. et al. (2020) *[foundation]* | SAFE (multimodal similarity) | FakeNewsNet | Acc 87.4% |

---

### B.III — Graph Neural Network (GNN)-Based Methods
*(12 reviewed; 5 core experimental studies 2021–2025)*

| No. | Author (Year) | Method / Model | Dataset | Main Results |
|-----|---------------|----------------|---------|--------------|
| 51 | Bian et al. (2020) *[foundation]* | BiGCN (top-down + bottom-up) | Twitter15/16, Weibo | Acc 89.5% |
| 52 | Chen Q. et al. (2023) | GNN + Transformer hybrid | PolitiFact, Weibo | Acc 92.1% |
| 53 | Dou et al. (2021) | UPFD (user preference + GAT) | PolitiFact, GossipCop | Acc 91.3% |
| 54 | Gong et al. (2023) *[survey]* | Survey: GNN for FND | Multiple | Taxonomy synthesis |
| 55 | Han et al. (2020) *[foundation]* | GNN + Continual Learning | FakeNewsNet | Acc 90.8% |
| 56 | Hu L. et al. (2022) *[survey]* | Survey: DL for FND | Multiple | Trend synthesis |
| 57 | Mehta et al. (2022) | GNN with continuous social context | FakeNewsNet, PolitiFact | F1 0.924 |
| 58 | Monti et al. (2019) *[foundation]* | Geometric deep learning (GCNFN) | Twitter | Acc 92.7% |
| 59 | Capuano et al. (2023) *[survey]* | SLR: content-based + GNN | Multiple | Taxonomy synthesis |
| 60 | Xie et al. (2024) | Multi-knowledge LLM-GNN heterogeneous | Weibo, GossipCop | Acc 92.5% |
| 61 | Yang et al. (2022) | Reinforcement subgraph reasoning | PolitiFact, GossipCop | Acc 91.9% |
| 62 | Shu K. et al. (2020) *[foundation]* | FakeNewsNet (text + graph dataset) | PolitiFact, GossipCop | Standard benchmark |

---

### B.IV — Large Language Model (LLM)-Based Methods
*(8 reviewed; 7 core experimental studies 2021–2025)*

| No. | Author (Year) | Method / Model | Dataset | Main Results |
|-----|---------------|----------------|---------|--------------|
| 63 | Huang et al. (2024) | ChatGPT reason-aware prompt | 9 datasets | Acc 76–92% |
| 64 | Hu B. et al. (2024) | LLM as advisor for FN detector | Weibo, GossipCop | Acc 84.2% |
| 65 | Jin et al. (2025) | CAPE-FND prompt optimization | Multiple (GPT-3.5/4) | Outperforms GPT-4 baseline |
| 66 | Koka et al. (2024) | Comparison: GPT-4, Claude 3, Gemini, Mistral | Kaggle fake news | GPT-4 achieves highest |
| 67 | Leite et al. (2024) | LLM credibility signals + weak supervision | PolitiFact, GossipCop | F1 0.854 |
| 68 | Liu Y. et al. (2024) | DAFND: few-shot LLM framework | PolitiFact, GossipCop | F1 +3.28% |
| 69 | Nan et al. (2024) | LLM-generated comments augmentation | PolitiFact, GossipCop | Acc 88.7% |
| 70 | Pelrine et al. (2023) | GPT-4 zero-shot/few-shot benchmark | LIAR, FakeNewsNet, Multiple | Acc 95.3% (LIAR binary) |

---

*Classification follows the dominant method in each paper. Studies using multiple methods are classified by their primary contribution.*
