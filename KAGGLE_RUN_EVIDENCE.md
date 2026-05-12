# Kaggle Run Evidence

This note records the final Kaggle training run without exposing the private full-training notebook source. The public submission links are the GitHub repository, the W&B run, and the sanitized Kaggle run record. The original full-training Kaggle kernel stays private because that long-running route used private Hugging Face and W&B credentials.

Checked locally on `2026-05-11 23:49:35 +03:00`.

## Kaggle CLI Status for Full Training Kernel

```text
kaggle kernels status ilte05/di725-a3-p100-risc-qlora-full-epoch-b4
ilte05/di725-a3-p100-risc-qlora-full-epoch-b4 has status "KernelWorkerStatus.COMPLETE"
```

## Sanitized Kernel Metadata

```text
id: ilte05/di725-a3-p100-risc-qlora-full-epoch-b4
title: DI725 A3 P100 RISC QLoRA Full Epoch B4
kernel_type: notebook
is_private: true
enable_gpu: true
machine_shape: Gpu
```

## Recovered Training Summary

These rows come from the pulled Kaggle output file `training_summary.csv`, not from the notebook source.

| Item | Value |
| --- | --- |
| run_name | kaggle_p100_cu126_risc_caption1_e1_b4 |
| train_rows | 44521 |
| epochs | 1 |
| expected_optimizer_steps | 2783 |
| actual_global_step | 2783 |
| elapsed_hours | 10.73 |
| first_logged_loss | 4.123676452636719 |
| last_logged_loss | 0.8855278778076172 |
| wandb | True |

## Final Metric Output

The same full training run produced the fixed 128-image metric table used in the report.

| Model | Target | Eval Examples | METEOR | BLEU-4 | ROUGE-L |
| --- | --- | ---: | ---: | ---: | ---: |
| baseline | caption_1 | 128 | 0.104120 | 0.017802 | 0.147511 |
| qlora_full_epoch | caption_1 | 128 | 0.556156 | 0.326718 | 0.557942 |

## Public/Private Handling

- The GitHub repository, W&B run, and sanitized Kaggle run record are the public submission links.
- The original full-training kernel stays private.
- The sanitized run-record notebook is included as the public Kaggle record.
- The private full-training notebook is not included in the submission zip.
- This note contains only status, sanitized metadata, and output summaries.
