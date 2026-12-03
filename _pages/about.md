---
permalink: /
title: "Hui Huang"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am Hui Huang (黄晖). I received my Ph.D. in Computer Science from [Université Lumière Lyon 2](https://www.univ-lyon2.fr/) ([ERIC Lab](https://eric.univ-lyon2.fr/)) in September 2026, conducted through a three-year CIFRE industry-academia joint program in collaboration with [Worldline](https://worldline.com/) (Worldline AI Lab), supervised by Prof. Julien Velcin and Dr. Yacine Kessaci. My doctoral dissertation is titled *"Structure-Aware Representation Learning for Complex Question Answering"*. Prior to my Ph.D., I earned my Diplôme d'Ingénieur (Master's-level degree) in Telecommunications from [INSA Lyon](https://www.insa-lyon.fr/).

My research focuses on **Natural Language Processing (NLP)**, **Information Retrieval (IR)**, **Retrieval-Augmented Generation (RAG)**, **long-/multi-document question answering**, and **structure-aware representation learning**, with an emphasis on improving evidence completeness, retrieval efficiency, and offline evaluation for knowledge-intensive QA and AI Agent workflows.

My curriculum vitae is available [here]({{ site.baseurl }}/files/CV_Hui_HUANG_en.pdf).

[[GitHub](https://github.com/YeloDriver)] [[Hugging Face](https://huggingface.co/datasets/YeloDriver/MDAQA)] [[Email](mailto:shds21@outlook.com)]

# Publications

1. **Structure-Aware Quantized Retrieval for Long-Document Question Answering** <br />
   **Hui Huang**, Julien Velcin, and Yacine Kessaci <br />
   **Findings of ACL 2026**: Findings of the Association for Computational Linguistics: ACL 2026, pp. 4291–4304 <br />
   [[paper](https://aclanthology.org/2026.findings-acl.209/)] [[pdf](https://aclanthology.org/2026.findings-acl.209.pdf)]

2. **Towards Multi-Document Question Answering in Scientific Literature: Pipeline, Dataset, and Evaluation** <br />
   **Hui Huang**, Julien Velcin, and Yacine Kessaci <br />
   **Findings of EMNLP 2025**: Findings of the Association for Computational Linguistics: EMNLP 2025, pp. 10867–10881 <br />
   [[paper](https://aclanthology.org/2025.findings-emnlp.576/)] [[pdf](https://aclanthology.org/2025.findings-emnlp.576.pdf)] [[code](https://github.com/YeloDriver/MDAQA)] [[dataset](https://huggingface.co/datasets/YeloDriver/MDAQA)]

3. **Approche méthodologique pour la génération de question-réponse portant sur plusieurs documents** <br />
   **Hui Huang**, Julien Velcin, and Yacine Kessaci <br />
   **CORIA 2025**: Actes de la 20e Conférence en Recherche d'Information et Applications (CORIA-TALN 2025) <br />
   [[paper](https://aclanthology.org/2025.jeptalnrecital-coria.3/)]

# Research Projects

* **HQDR: Hierarchical Quantized Document Retriever** (Sep 2025 – Apr 2026) <br />
  Models long documents as hierarchical graphs and combines pre-trained language model semantics with GNN structural representations via a fixed Token Codebook for self-supervised structural quantization and hybrid semantic–structural scoring. Improved Hit@10 on QASPER by 8.3 and 2.5 percentage points over MPNet and BGE-base, respectively, at ~277 ms total retrieval latency (20% of ColBERT's). Core retrieval technology has been filed for an invention patent application by Worldline.

* **MDA-QA: Multi-Document Scientific QA Benchmark & Pipeline** (Sep 2024 – Apr 2025) <br />
  Built an automated multi-document QA construction and evaluation pipeline over scientific citation networks using LLM-based generation, single-document answerability verification, and quality filtering (6,804 QA pairs across 4,172 citation communities and 14,698 papers). Delivered the pipeline to business teams as an offline complex-QA evaluation foundation for internal chatbots.

* **Lightweight Supplemental Retrieval for Multi-Hop / Agentic RAG** (Jul 2026 – Present) <br />
  Ongoing collaborative research on lightweight two-pass selective feedback retrieval over frozen encoders and indexes to improve multi-hop evidence completeness under tight latency budgets (< 42 ms per query across HotpotQA, 2WikiMultiHopQA, and MuSiQue).

# Resources

Representative open-source code and datasets I have released:

* [MDAQA Code Repository](https://github.com/YeloDriver/MDAQA): Modular Python toolkit for multi-document QA dataset construction and offline RAG/Agent evaluation, supporting paper loading, QA generation, single-document answerability verification, quality filtering, and standardized export.
* [MDAQA Dataset (Hugging Face)](https://huggingface.co/datasets/YeloDriver/MDAQA): Public multi-document scientific QA benchmark containing 6,804 cross-document QA pairs over 14,698 scientific papers.

# Education

* April 2023 – September 2026
  * Ph.D. in Computer Science, Université Lumière Lyon 2 (ERIC Lab), Lyon, France
  * Three-year full-time CIFRE industry-academia joint program with Worldline
  * Supervisors: Prof. Julien Velcin and Dr. Yacine Kessaci
  * Dissertation: *"Structure-Aware Representation Learning for Complex Question Answering"*
* September 2017 – July 2022
  * Diplôme d'Ingénieur in Telecommunications (French Grande École; Master's-level degree), INSA Lyon, Lyon, France

# Work Experience

* April 2023 – April 2026
  * Doctoral Researcher at Worldline AI Lab, Lyon, France
  * Researched long-/multi-document retrieval and RAG for enterprise QA; developed LangChain RAG prototypes and end-to-end retrieval, indexing, inference, and evaluation pipelines; delivered reusable retrieval components, technical reports, and prototype demonstrations; contributed to patent technical disclosures and LLM/Agent technology selection.
* January 2022 – July 2022
  * Algorithm Intern at Worldline AI Lab, Lyon, France
  * Built a FaceForensics++ video deepfake detection pipeline with EfficientNet (92.3% video-level accuracy), multi-face dynamic voting, model quantization, and Android mobile integration.
* May 2021 – August 2021
  * Algorithm Intern at SDIC Intelligence (Meiya Pico) AI Lab, Xiamen, China
  * Benchmarked and tuned Faiss and Milvus vector retrieval (IVF_FLAT, HNSW) at million-to-ten-million vector scales and concurrent workloads, improving retrieval speed by ~5% while maintaining recall.

# Contact

* Email: shds21 AT outlook.com
* GitHub: [https://github.com/YeloDriver](https://github.com/YeloDriver)
