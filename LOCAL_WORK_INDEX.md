# Local Work Index

This repository tracks the final notebook, report source, report-ready figures, compact result tables, and project notes. Large generated artifacts stay local because they are machine-specific, bulky, or recoverable from Kaggle/W&B.

## Tracked Core Files
- `di725-assignment_3.ipynb`: main notebook with executed outputs
- `di725-assignment_3-report.pdf`: compiled assignment report
- `README.md`: repository overview and key results
- `KAGGLE_PRIVATE_RUN_EVIDENCE.md`: sanitized evidence that the private Kaggle full-epoch run completed
- `requirements.txt`: pinned package list for the final notebook workflow
- `report/main.tex`: IEEE report source
- `report/references.bib`: report bibliography
- `report/assets/`: report figures and compact CSV summaries

## Important Local-Only Artifacts
- `local_reference_materials/`: assignment brief, lab notebook, slides, and PEFT reference PDFs
- `local_runs/`: local checkpoints, Kaggle pulls, recovered outputs, metric rows, logs, and helper scripts
- `kaggle_public/`: sanitized Kaggle run-record source, private for now
- `wandb/`: local W&B cache
- checkpoint folders and adapter weights are local artifacts unless explicitly packaged later

## Main Remote Records
- W&B project: `ilte-metu/di725-assignment_3`
- Final W&B run: `2a98pkky`
- Kaggle sanitized run record: `ilte05/di725-a3-final-run-record` (private for now)
- Kaggle private full training notebook: `ilte05/di725-a3-p100-risc-qlora-full-epoch-b4`
- Earlier kept Kaggle notebooks: T4 timeout attempt and P100 1000-step control

## Why This Split Was Used
The notebook and report show the full experiment record, while generated checkpoints and downloaded run outputs remain outside Git. This keeps the repository readable and avoids storing large model files in version control.

The full Kaggle training kernel stays private because the training path depends on private Hugging Face/W&B credentials and took 10.73 hours on P100. The sanitized Kaggle run record is also private for now; it can be made visible to the TA or instructor if they ask to inspect the remote-run evidence.

## Larger Evaluation Note
The final model is evaluated on a fixed 128-image subset for the main automatic caption table, with an additional `caption_2` scoring check on the same images. A later 512-image evaluation-only pass reuses the saved final adapter, keeps `caption_1`, and does not retrain the model. It gives nearly the same conclusion as the 128-image table, but its 19.9-minute generation time projects to about 29 hours for all 44,521 images on the same P100 path.
