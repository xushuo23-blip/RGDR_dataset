# RGDR Dataset

This repository provides 400 tasks for image generation and fine-grained rectification research. They are curated from a pool of 1,500 tasks compiled from PRISM-Bench and SciIR-Bench, comprising 700 and 800 tasks, respectively. The set is intended to study tasks with scope for correcting errors in generated images.

The tasks are grouped into Human (100), Open (100), and Scientific & Text (200).

Each category contains `prompts.jsonl` and `checklists.jsonl`. Match records by `task_id`, use the prompt with your chosen image generation or editing model, and evaluate the resulting image against the corresponding checklist.

Original sources

- **PRISM-Bench** — [Repository](https://github.com/rongyaofang/prism-bench) · [Paper](https://arxiv.org/abs/2509.09680).
- **SciIR-Bench** — [Repository](https://github.com/MAIR-Lab-HUST/SciIR) · [Paper](https://arxiv.org/abs/2606.30124).
