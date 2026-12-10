---
title: "MutaBench"
subtitle: "General-purpose language models predict variant effects across molecular systems."
kind: "Benchmark"
year: "2026"
role: "Co-first author"
status: "Nature Biotechnology (Submitted)"
order: 9
image: "/assets/works/mutabench/zero-shot-prediction.png"
tags:
  - Benchmark
links:
  - label: "Paper (arXiv)"
    url: "https://arxiv.org/abs/2612.07874"
  - label: "Project website"
    url: "https://kevinhyj.github.io/MutaBench-web/"
  - label: "GitHub"
    url: "https://github.com/kevinhyj/MutaBench"
  - label: "Hugging Face"
    url: "https://huggingface.co/datasets/yanjiehuang/MutaBench"
---

MutaBench benchmarks general-purpose language models on variant-effect and molecular property prediction across proteins, RNA, small molecules, and biomolecular complexes. It evaluates zero-shot prediction, few-shot prediction with experimental measurements, and candidate selection over multiple rounds of feedback.

## Findings

General-purpose language models matched or outperformed the specialized models evaluated in the study across multiple benchmarks. The paper also examines how biological knowledge and reasoning contribute to these predictions and how models use measurements from earlier rounds to select subsequent candidates in retrospective evaluations.

## My Role

I built the benchmark to test how general-purpose language models make predictions and use experimental feedback across molecular systems. I am the first-listed co-first author.

## Reproducible Evaluation

MutaBench includes the model-agnostic `mutabench` CLI (supporting OpenAI-compatible LLMs, custom Python BioFMs, and the 40-assay calibrated `MutaBench-Core` split), containerized Docker and Harbor sandbox exports (`mutabench export-harbor`), and open PR-based community leaderboard submissions.

## Citation

Huang, Y. et al. General-purpose language models predict variant effects across molecular systems. arXiv:2612.07874 (2026).

<p><a href="https://doi.org/10.48550/arXiv.2612.07874">DOI</a> · <a href="https://arxiv.org/bibtex/2612.07874">BibTeX</a></p>
