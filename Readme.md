# Mind the Gap: A Systematic Review and Benchmark of Spanish-Language Legal Question Answering in Latin America

This repository contains the dataset, model evaluation outputs, and systematic literature review data for the paper **"Mind the Gap: A Systematic Review and Benchmark of Spanish-Language Legal Question Answering in Latin America"** (AI4Law, ICML 2026).

## Authors

- Ruben Manrique, Universidad de los Andes, Departamento de Sistemas y Computación, 
- Michelle Soffia Castellanos, Universidad de los Andes, Escuela de Gobierno, 
- Juan David Gutierrez, Universidad de los Andes, Escuela de Gobierno, 

## Abstract

Legal NLP benchmarks have driven progress on question answering, judgment prediction, and legal reasoning, yet a significant blind spot persists: despite Latin America comprising 33 countries with over 650 million inhabitants---most within civil-law traditions---there are \emph{no} dedicated legal QA benchmarks for Spanish-speaking jurisdictions. 
We present a systematic review of 41 papers (2018--2026) showing that all six Latin American contributions focus exclusively on Brazil and Portuguese. 
To begin closing this gap, we evaluate five frontier LLMs (GPT-5, Claude Sonnet~4.5, GPT-4o Mini, Llama~4 Maverick, Qwen3-235B) in a zero-shot setting on 458 bar-exam-style multiple-choice questions from Bolivia~(302), Colombia~(115), and Puerto Rico~(41).
The best model achieves only 79.7\% overall accuracy despite these questions originating from publicly available materials likely present in pre-training corpora.
Performance varies sharply by jurisdiction and legal area, with Criminal Law (66.1\%) and Administrative Law (60.0\%) proving most challenging.
These results suggest that current LLMs still face substantial challenges in legal reasoning for civil-law systems and underscore the need for dedicated Spanish-language legal benchmarks beyond multiple-choice formats.

---

## Overview

Legal NLP benchmarks have driven progress in question answering, judgment prediction, and legal reasoning. However, a major geographical and linguistic blind spot persists: despite Latin America comprising 33 countries with over 650 million inhabitants, there are still no dedicated legal QA benchmarks for Spanish-speaking jurisdictions.

This repository provides:
1. Systematic review data covering 41 papers (2018-2026) that introduce or evaluate legal AI benchmarks.
2. A multi-jurisdictional benchmark of 458 bar-exam-style multiple-choice questions spanning Bolivia, Colombia, and Puerto Rico.
3. Zero-shot evaluation outputs from five frontier LLMs: GPT-5, Claude Sonnet 4.5, GPT-4o Mini, Llama 4 Maverick, and Qwen3-235B.

---

## Repository Structure

```text
.
├── Readme.md
├── Papers/
│   └── master_analysis.json
├── Questions/
│   ├── bolivia_banco_de_preguntas_completo.json
│   ├── colombia_banco_de_preguntas_completo.json
│   └── puertorico_banco_de_preguntas_completo.json
└── Answers/
    ├── anthropic-claude-sonnet-4-5.json
    ├── meta-llama-llama-4-maverick.json
    ├── openai-gpt-4o-mini.json
    ├── openai-gpt-5-2.json
    └── qwen-qwen3-235b-a22b.json
```

### Papers

The `Papers/` folder contains the coded systematic-review data and related paper metadata.

### Questions

The `Questions/` folder contains the benchmark questions for:
- Bolivia: 302 questions
- Colombia: 115 questions
- Puerto Rico: 41 questions

### Answers

The `Answers/` folder contains the evaluation outputs for:
- Claude Sonnet 4.5
- Llama 4 Maverick
- GPT-4o Mini
- GPT-5
- Qwen3-235B

---

