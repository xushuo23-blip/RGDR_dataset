# RGDR Rectification Dataset

This repository provides 400 tasks for fine-grained rectification research. The evaluation set is curated from a pool of 1,500 tasks compiled from PRISM-Bench and SciIR-Bench. The source pool contains 700 PRISM-Bench tasks and 800 SciIR-Bench tasks.

The 400-task set focuses on fine-grained rectification of residual errors after initial image generation or editing. Each task is paired with a prompt, a checklist, and starting configurations for selected text-to-image and image-editing models.

| Category | Main experiment tasks | Ablation subset tasks |
|---|---:|---:|
| Human | 100 | 50 |
| Open | 100 | 50 |
| Scientific & Text | 200 | 100 |
| Total | 400 | 200 |

```text
Human/
Open/
Scientific_and_Text/
Ablation_Study/
    task_ids.txt
```

Each category directory contains `prompts.jsonl`, `checklists.jsonl`, and `starting_points/`.

- `prompts.jsonl` pairs each task ID with its prompt.
- `checklists.jsonl` pairs each task ID with its evaluation checklist.
- `starting_points/` contains model-specific configuration files for SD3.5 Medium, SANA, FLUX.1-dev, and Qwen Image Edit. Each record includes the task ID, selected candidate number, model, random seed, and generation parameters. Qwen records also include the SD3.5 input-generation configuration and the editing instruction.

Use `task_id` to match records across files. `task_number` is the position within the category. Task IDs are retained from the curated task list and may have gaps.

`Ablation_Study/task_ids.txt` lists the 200 tasks used for the direction ablation, with one task ID per line. These tasks are a subset of the 400 main experiment tasks and use the same prompts, checklists, and starting configurations.

The files provide the settings for generating the designated starting images and applying subsequent rectification methods.

Original sources and papers

- **PRISM-Bench** — [Repository](https://github.com/rongyaofang/prism-bench) · [Paper](https://arxiv.org/abs/2509.09680).
- **SciIR-Bench** — [Repository](https://github.com/MAIR-Lab-HUST/SciIR) · [Paper](https://arxiv.org/abs/2606.30124).
