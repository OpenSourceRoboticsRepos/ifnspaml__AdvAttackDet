# AdvAttackDet

Code of "Detecting Adversarial Perturbations in Multi-Task Perception" (IROS 2022, arXiv 2203.01177).
A two-task network (SGDepth: segmentation and depth, ResNet-18) is evaluated on perturbed images. The
detector compares edges of the image, the segmentation and the depth by SSIM; an image is flagged when
two of the three consistencies fall below thresholds set at the 5th percentile of the clean images.

## Architecture
- `eval_joint.py` entry point; `harness.py` validation loop; `attack.py` perturbations; `detection.py` detector.
- `evaluate_attacks_kitti.sh`, `evaluate_attacks_cs.sh`: the paper's grids (SLURM `srun`).
- `dataloader/`, `loaders/`: IFN data loader (`IFN_DIR_DATASET`, `IFN_DIR_CHECKPOINT` must be set).
- Weights are read from `pretrained/` in the current directory; there is no training script.

## Docker
- `docker/fetch_data.py` (runs inside the image, data in `/data`) gets KITTI 2015, the json files and the model (about 2.1 GB).
- Build and run commands are in the header of `Dockerfile`.
- `docker/run_demo.sh`: clean images, then the rows in `ROWS`, then `docker/compare.py` (paper comparison).
- `docker/run_eval.py TYPE STRENGTH` runs one cell and saves per-image values to `<out>/per_image/`.
- `docker/device.py` tests the GPU and falls back to the CPU. `--build-arg CUDA=cu102` for Pascal cards.
- `docker/opgd_step.patch`: possible change of the O-PGD step, not applied in the image.
- Six GB of GPU memory are enough. Gaussian, salt-and-pepper and FGSM cells take about 50 s each on a
  Quadro P3000; one PGD cell (40 steps, 200 images) takes 17 minutes.
