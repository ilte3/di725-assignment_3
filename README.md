# DI725 Assignment 3

This repository contains my work for DI 725 Assignment 3 on QLoRA fine-tuning of PaliGemma for remote-sensing image captioning.

## Project Links
- GitHub: https://github.com/ilte3/di725-assignment_3
- W&B: https://wandb.ai/ilte-metu/di725-assignment_3
- Kaggle run record: https://www.kaggle.com/code/ilte05/di725-a3-final-run-record

The original full-epoch Kaggle training kernel is kept private because long-running training notebooks depend on private Hugging Face/W&B credentials. The sanitized Kaggle run record is private for now and can be made visible to the TA or instructor if they ask for it.

## Main Files
- `di725-assignment_3.ipynb`: main executed notebook
- `di725-assignment_3-report.pdf`: compiled IEEE-format report
- `KAGGLE_PRIVATE_RUN_EVIDENCE.md`: sanitized evidence for the private final Kaggle run
- `report/`: report source, references, figures, and compact CSV summaries
- `requirements.txt`: pinned package list used for the final notebook workflow
- `LOCAL_WORK_INDEX.md`: notes on tracked files and local-only generated artifacts

## Model and Dataset
- Base model: `google/paligemma-3b-pt-224`
- Dataset: `caglarmert/full_riscm`
- Target caption: `caption_1`
- Prompt: `caption en\n`
- PEFT method: QLoRA with LoRA adapters on the PaliGemma/Gemma language decoder

## Key Results
- Final selected run: Kaggle P100 batch-4 full epoch
- Full training pass: `44,521` images, `2,783` optimizer steps, `10.73` hours
- Trainable parameters: `9.81M / 1.74B`, or `0.565%`
- Final fixed 128-image subset:
  - Baseline PaliGemma: `0.1041` METEOR, `0.0178` BLEU-4, `0.1475` ROUGE-L
  - QLoRA full epoch: `0.5562` METEOR, `0.3267` BLEU-4, `0.5579` ROUGE-L
  - QLoRA full epoch scored against `caption_2`: `0.2868` METEOR, `0.0802` BLEU-4, `0.2704` ROUGE-L
- Later 512-image evaluation-only check:
  - Baseline PaliGemma: `0.1034` METEOR, `0.0178` BLEU-4, `0.1614` ROUGE-L
  - QLoRA full epoch: `0.5613` METEOR, `0.3432` BLEU-4, `0.5577` ROUGE-L
  - Baseline+PEFT generation took `19.9` minutes, projecting to about `29` hours for all `44,521` images

## Run History
- Local RTX 3060 Ti: reached checkpoint 1000 in `11.71` hours, kept as a local control
- Kaggle T4: timed out, checkpoint 500 recovered
- Kaggle P100 batch 2: reached checkpoint 1000 in `2.23` hours
- Kaggle P100 batch 4: completed the final full epoch

## Reproducibility
- Install the packages in `requirements.txt`
- Keep Hugging Face access configured for PaliGemma and the RISC dataset
- Run `di725-assignment_3.ipynb` from top to bottom for the main workflow
- Compile the report from `report/main.tex`

Once cached run folders exist, the notebook reloads saved summaries and predictions instead of repeating the expensive training and generation work.
