# RGDR Dataset

This task library is compiled from PRISM-Bench and SciIR-Bench for image generation and rectification research. It contains 1,500 tasks: 700 from PRISM-Bench and 800 from SciIR-Bench. Each task is stored in a separate JSON file.

Original repositories and papers:

- **PRISM-Bench**: [Repository](https://github.com/rongyaofang/prism-bench) · [Paper](https://arxiv.org/abs/2509.09680).
- **SciIR-Bench**: [Repository](https://github.com/MAIR-Lab-HUST/SciIR) · [Paper](https://arxiv.org/abs/2606.30124).

The tasks are organized into three categories:

- **Human**: 176 tasks in `Human/`, covering human poses, hand gestures, and interactions.
- **Open**: 384 tasks in `Open/`, covering objects, attributes, spatial relationships, and environmental conditions in general scenes.
- **Scientific & Text**: 940 tasks in `Scientific_and_Text/`, covering scientific diagrams, structures and processes, diagram labels, and text rendering.

Each JSON file contains four fields:

- `sample_id`: Task identifier.
- `category`: Task category.
- `prompt`: Complete image generation task description.
- `checklist`: A list of questions for evaluating the generated image.

Use `prompt` as the generation input, and provide the prompt, generated image, and corresponding checklist to an evaluator or vision-language model (VLM). The evaluator assesses fulfillment using the task requirements, visual evidence, and question semantics, and returns judgments and scores according to the evaluation protocol.
