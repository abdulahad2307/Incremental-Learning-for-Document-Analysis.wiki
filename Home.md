Welcome to the Incremental-Learning-for-Document-Analysis wiki!


# Incremental Learning for Document Image Classification

This repository contains the code for incremental document image classification with Extreme Value Machines (EVMs). A classifier is first trained on a set of document types. It then has to learn either new document types (class-incremental learning, **CIL**) or documents from a new source (domain-incremental learning, **DIL**) without forgetting what it already knows. It should also recognise documents of types it has not learned yet as unknown.

The project started as a master's thesis at FAU Erlangen-Nürnberg. The first results are published in a workshop paper (see [Citation](#citation)).

## At a glance

| | |
|---|---|
| **Backbones** | **EAML** (Bakkali et al., 2021): an image encoder and a text encoder trained with mutual learning. **LayoutLMv3**: either the custom model of the thesis (BERT + ViT + a two-layer fusion transformer) or the pre-trained `microsoft/layoutlmv3-base` (Huang et al., 2022). |
| **Datasets** | RVL-CDIP (16 classes), Tobacco-3482, RVL-CDIP-N |
| **CIL** | A base model on 11 RVL-CDIP classes, then five steps that add one class each: scientific publication, specification, file folder, news article and budget. |
| **DIL** | A 16-class RVL-CDIP model adapted to Tobacco-3482 (default) or to RVL-CDIP-N. Tobacco-3482 brings two new classes, note and report. |
| **Methods** | **No EVM** (experience replay + EWC + bias correction), **EVM** (EVM training loss), **EVM+OOD** (EVM loss + ViM-based OOD loss), **iEVM** (incremental EVM update), **RegEVM** (regularised Weibull fit). Each method trains either in the standard way or with knowledge distillation (KD). |
| **Baselines and bounds** | Fine-tuning (lower bound), joint training (upper bound), DER++, adjacency-aware replay, post-hoc EVM |
| **Evaluation** | Accuracy, forgetting, backward transfer, open-set AUROC / FPR95 / OSCR, McNemar tests between methods. Everything is computed from the per-document predictions that every run saves. |

All methods share one training configuration:
- 12,500 training documents per RVL-CDIP class;
- a replay memory of 20 documents per class, chosen by herding;
- EWC with λ = 5000;
- bias correction and, in CIL, a class-balanced sampler.

By default only the last feature layer and the classifier are trained. Set `TRAINING_MODE=full` to train the whole network.

## Repository layout

```
├── configs/               class_mapping.json (RVL-CDIP class id -> name)
├── requirements/          pip requirements of the training env (mtil) and the OCR env (ocr_env)
├── scripts/               SLURM job scripts, always submitted from the repository root
│   ├── config.sh          shared paths, class lists, seeds and base-model accuracies
│   ├── data_prep/         stage 1: OCR extraction
│   ├── base_models/       stage 2: base classifiers
│   ├── class_incremental/ stage 3: eaml/, llmv3/
│   ├── domain_incremental/stage 4: eaml/, llmv3/
│   ├── eval/              predictions of the base models, feature extraction, analyses
│   └── tests/             end-to-end pipeline tests
├── src/                   Python entry points called by the scripts
├── tools/                 stand-alone utilities: data/, ocr/, eval/
├── utils/                 library code (models, data loaders, EVM, IL strategies, metrics)
├── tests/                 pipeline tests on a small synthetic dataset
└── archive/               old versions, not used by any script
```

The call chain is `scripts/*.sh` → `src/**` or `tools/**` → `utils/**`. Nothing imports from `src/` or `tools/`.

## Pipeline

| Stage | What | Scripts | Job names |
|---|---|---|---|
| 1 | Tesseract OCR: tokens and word boxes for every image | [`scripts/data_prep/`](https://github.com/abdulahad2307/Incremental-Learning-for-Document-Analysis/tree/main/scripts/data_prep) | `1_ocr_*`, `1_merge_*` |
| 2 | Base models: 11 classes for CIL, 16 for DIL, per backbone; then their step-0 predictions | [`scripts/base_models/`](https://github.com/abdulahad2307/Incremental-Learning-for-Document-Analysis/tree/main/scripts/base_models), `scripts/eval/run_base_predictions.sh` | `2_base_*` |
| 3 | Class-incremental learning, one job per step | [`scripts/class_incremental/`](https://github.com/abdulahad2307/Incremental-Learning-for-Document-Analysis/tree/main/scripts/class_incremental) | `3_cil_<backbone>_<method>_<std\|kd>` |
| 4 | Domain-incremental learning, one job per run | [`scripts/domain_incremental/`](https://github.com/abdulahad2307/Incremental-Learning-for-Document-Analysis/tree/main/scripts/domain_incremental) | `4_dil_<backbone>_<method>_<std\|kd>` |
| 5 | Result tables and analyses from the saved predictions and features | [`tools/eval/`](https://github.com/abdulahad2307/Incremental-Learning-for-Document-Analysis/tree/main/tools/eval), [`scripts/eval/`](https://github.com/abdulahad2307/Incremental-Learning-for-Document-Analysis/tree/main/scripts/eval) | |

Which script runs which method:

| Method | EAML CIL | LayoutLMv3 CIL | EAML DIL | LayoutLMv3 DIL |
|---|---|---|---|---|
| No EVM | `run_classIL[_KD].sh` | `run_llmv3_classIL.sh` | `run_domainIL[_KD].sh` | `run_llmv3_domainIL.sh` |
| EVM | `run_classIL_evm_training[_KD].sh` | `run_llmv3_classIL_evm_training.sh` | `run_domainIL_evm_training[_KD].sh` | `run_llmv3_domainIL_evm.sh` |
| EVM+OOD | `run_classIL_evm_ood[_KD].sh` | `run_llmv3_classIL_evm_ood.sh` | `run_domainIL_evm_ood[_KD].sh` | `run_llmv3_domainIL_evm_ood.sh` |
| iEVM | `run_classIL_ievm_training[_KD].sh` | `run_llmv3_classIL_ievm_training.sh` | `run_domainIL_ievm_training[_KD].sh` | `run_llmv3_domainIL_ievm.sh` |
| RegEVM | `run_classIL_reg_evm_training[_KD].sh` | `run_llmv3_classIL_reg_evm_training.sh` | `run_domainIL_reg_evm_training[_KD].sh` | `run_llmv3_domainIL_reg_evm.sh` |
| Bounds | `run_classIL_bound.sh finetune\|joint` | `run_llmv3_classIL_bound.sh finetune\|joint` | `run_domainIL_bound.sh finetune\|joint` | `run_llmv3_domainIL_bound.sh finetune\|joint` |

EAML has separate `_KD` scripts for distillation. The LayoutLMv3 scripts take `distillation` as their first argument instead.

## Getting started

The job scripts are written for SLURM on the FAU HPC clusters (`module load`, partition and GPU lines). On another cluster, adapt the `#SBATCH` header and the module lines.

1. **Environments**
   ```bash
   conda create -n mtil python=3.12 -y && conda activate mtil
   pip install -r requirements/il-env-requirement.txt
   conda create -n ocr_env python=3.12 -y && conda activate ocr_env
   pip install -r requirements/ocr-env-requirement.txt
   ```
2. **Data.** Download RVL-CDIP, Tobacco-3482 and RVL-CDIP-N. Sort RVL-CDIP into `{train,val,test}/<class>/` folders with `tools/data/dataprep.py` (set the paths at the top of the file first). Tobacco-3482 and RVL-CDIP-N are split once, stratified 70/15/15 with a fixed seed, so every run uses the same documents.
3. **Configuration.** Set `DATA_ROOT`, `OCR_ROOT` and `RUN_ROOT` in [`scripts/config.sh`](https://github.com/abdulahad2307/Incremental-Learning-for-Document-Analysis/blob/main/scripts/config.sh). After stage 2, enter the test accuracies of the base models there (`*_BASE_*_ACC`).
4. **Log folders.** SLURM does not create them, and a job whose log folder is missing dies without output:
   ```bash
   mkdir -p logs/{1_data_prep,2_base/{eaml,llmv3,other},3_cil/{eaml,llmv3},4_dil/{eaml,llmv3},tests}
   ```
5. **Submit from the repository root.** The scripts find the code and `config.sh` through `$SLURM_SUBMIT_DIR`, so a job runs the code of the checkout (or git worktree) it was submitted from.

The CIL steps are job-array indices, and step *k* starts from the best checkpoint of step *k − 1*. To chain all five steps of one method:

```bash
S=scripts/class_incremental/eaml/run_classIL_evm_training.sh
j=$(sbatch --parsable --array=1 $S)
for k in 2 3 4 5; do j=$(sbatch --parsable --dependency=afterok:$j --array=$k $S); done
```

Options are passed with `--export` and can be combined:

| Variable | Effect |
|---|---|
| `SEED=<n>` | Seed of the run (default 42). Every seed writes to its own folder, `<method>_<strategy>/seed<n>/`. |
| `LLMV3_MODEL=hf` | Use the pre-trained LayoutLMv3 instead of the custom one. |
| `DIL_DOMAIN=rvl_n` | DIL towards RVL-CDIP-N instead of Tobacco-3482. |
| `TRAINING_MODE=full` | Train the whole network instead of the last layer. These runs get their own folders and results table. |

For example: `sbatch --export=SEED=1,LLMV3_MODEL=hf --array=1 scripts/class_incremental/llmv3/run_llmv3_classIL.sh`.

LayoutLMv3 with distillation keeps a frozen teacher copy on the GPU and needs about twice the memory of standard training.

## Outputs

Everything goes under `RUN_ROOT`:

| What | Where |
|---|---|
| Base models | `base/<backbone>_{11,16}cls/` |
| CIL and DIL checkpoints | `cil/<backbone>/<method>_<std\|kd>/seed<n>/`, `dil/<backbone>/...` |
| EVM state between CIL steps | `evm_state_<class>.pt` next to the step's checkpoint |
| Metrics of every run | `il_runs.csv`. Each row records the seed and the git commit, which gets a `-dirty` suffix if tracked files had uncommitted changes. The full arguments are in `il_runs_config.jsonl`. |
| Per-document predictions | `predictions/cil_<class>_seed<n>.pt` and `dil_seed<n>.pt` in the checkpoint folder; load them with `utils.eval.predictions.load_predictions` |

Each prediction file holds every test document's id, true label, logits and prediction. Depending on the method, it also holds the EAML image and text logits, the EVM probabilities, or the OOD score. In CIL it covers both the classes learned so far and those still to come, so all metrics, including open-set ones, can be recomputed without retraining:

```bash
python tools/eval/build_results.py --out_dir results/      # all result tables, mean ± std over seeds, McNemar tests
python tools/eval/il_results_table.py                      # quick summary of il_runs.csv
```

## Analysis tools

These work on the saved predictions, or on features cached by `scripts/eval/run_drift_features.sh` and `run_extract_features.sh`:

| Tool | Question |
|---|---|
| `openset_steps.py` | Does a model keep rejecting the classes it has not learned yet, along the CIL steps? |
| `drift_analysis.py` | Which modality's representation of the old classes changes when new classes are learned? |
| `forgetting_decomposition.py` | How much forgetting is in the representation and how much in the classifier? |
| `recovery_curve.py` | How much of the classifier's forgetting can be recovered with *m* documents per old class? |
| `recalibration.py` | Nearest class mean and weight aligning with the learner's actual replay memory |
| `closed_form_classifier.py` | Ridge / RanPAC-style classifier on frozen base features, compared with the trained learners |
| `closed_form_openset.py` | Open-set rejection of the closed-form classifier |
| `closed_form_trained_features.py` | The closed-form classifier on the features of the trained backbones |
| `ncm_baseline.py` | Nearest class mean on the frozen backbone |
| `posthoc_evt.py` | EVM against the multivariate EVM on cached per-modality features |

All tools are in [`tools/eval/`](https://github.com/abdulahad2307/Incremental-Learning-for-Document-Analysis/tree/main/tools/eval). Run any of them with `--help` for its options.

## Tests

`tests/` runs every pipeline end to end on a small synthetic dataset. The data uses the real class names, folder layouts and both OCR formats, and each run trains for one epoch. The tests check that each pipeline runs and writes its checkpoints and outputs. They don't measure accuracy.

```bash
sbatch scripts/tests/run_pipeline_tests.sh                       # all pipelines
sbatch scripts/tests/run_pipeline_tests.sh tests.test_eaml_cil   # one pipeline
```

## Citation

If you use this code, please cite:

```bibtex
@inproceedings{ahad2026workshop,
  author    = {Ahad, S M Abdul and Gorges, Thomas and H{\"u}ttner, Lukas and Schneider, Linda-Sophie and
               Seuret, Mathias and Wu, Fei and Christlein, Vincent},
  title     = {Incremental Document Image Classification: A Comparative Study of Content and Layout Representations},
  booktitle = {Document Analysis and Recognition -- ICDAR 2026 Workshops},
  series    = {Lecture Notes in Computer Science},
  publisher = {Springer},
  address   = {Cham},
  year      = {2026},
  note      = {To appear}
}
```
