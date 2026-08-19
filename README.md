# LightMultiEmbed

**The protocol is the performance: evaluation choices outweigh model architecture in spatial domain identification.**

LightMultiEmbed is a lightweight single-modality framework for **spatial domain identification** in spatial transcriptomics. It uses a one-layer residual graph attention network (~1.3M parameters) with a dynamic-graph rewiring mechanism, and is trained purely with self-supervised objectives (expression reconstruction + neighborhood contrastive learning).

The paper accompanying this repository argues that **evaluation-protocol choices (HVG selection, clustering algorithm, cluster count, preprocessing) change reported ARI more than model architecture does** — e.g. GraphST drops from its published 0.535 (mclust protocol) to 0.387 under a unified spectral protocol, while our 1.3M-parameter model reaches 0.422 on the same 12 DLPFC sections and transfers to HER2ST with zero code modification.

## Features

- 🪶 **Lightweight**: ~1.3M parameters, trains in tens of minutes per section on a consumer GPU.
- 🔁 **Dynamic graph rewiring**: every 20 epochs the spatial kNN graph is rewired from a GMM clustering of current embeddings — connects spatially distant same-domain spots, prunes cross-domain noise edges.
- 🧪 **Protocol audit framework**: run any model under a *fixed* protocol (Seurat v3 VST 3000 HVG, spectral clustering, per-section K) so rankings reflect model differences, not evaluation choices.
- 🔬 **Interpretable**: identified domains align with known anatomy (white-matter MBP/PLP1/GFAP, upper-layer CUX2/SATB2); latent space separates cortical layers (silhouette 0.133 vs −0.015 for shuffled labels).
- 🌍 **Zero-code cross-tissue transfer**: DLPFC, BRCA1, MOB, HER2ST — only the data directory changes.

## Installation

```bash
conda create -n lightmultiembed python=3.9
conda activate lightmultiembed
pip install torch --index-url https://download.pytorch.org/whl/cu118   # or your CUDA build
pip install -r requirements.txt
# Baselines (optional, for re-running comparisons):
pip install git+https://github.com/jianhuupenn/SpaGCN.git
pip install git+https://github.com/JinmiaoChenLab/GraphST.git
pip install git+https://github.com/QiaojunYin/STAGATE.git
```

## Data

The `data/` and `results/` directories are **not** committed (reproducible from scripts). Raw data sources:

| Dataset | Tissue / platform | Spots | K | Labels | Source |
|---|---|---|---|---|---|
| DLPFC (12 sections) | Human DLPFC / 10x Visium | ~3.4–4.8k | per-section 7/5/7 | cortical layers | [spatialLIBD](https://github.com/LieberInstitute/spatialLIBD) / 10x h5 |
| BRCA1 | Breast cancer / 10x Visium | 3,798 | 20 | fine annotations | [10x Genomics](https://www.10xgenomics.com/datasets) |
| MOB | Mouse olfactory bulb / Stereo-seq | 19,527 | — | unlabeled | [GSA](https://ngdc.cncb.ac.cn/gsa/) |
| HER2ST | Breast cancer / ST | 176–691/section | 4–7 | annotations | [Andersson et al. 2021](https://github.com/almaan/her2st) |

Prepare a dataset:

```bash
python scripts/prepare_dlpfc_seurat3.py      # DLPFC: Seurat v3 VST → data/dlpfc_s3/
python scripts/prepare_mob.py                # MOB
python scripts/prepare_brca1.py              # BRCA1
python scripts/prepare_her2st.py             # HER2ST
```

## Quick start

```bash
# Train on all 12 DLPFC sections (per-section models, unified protocol)
bash scripts/run_perslice_all.sh

# Evaluate / reproduce results
python scripts/marker_gene_analysis.py --samples 151507
python scripts/run_baselines.py --dataset dlpfc --method all
```

*The manuscript and publication figures are not part of this repository; please contact the authors for the paper.*

## Repository layout

```
configs/            experiment configurations (JSON)
scripts/            data preparation, training, baselines, figure generation
stx/                core engine (config/data/models/graph/losses/metrics/train/...)
run_experiments.py  unified entry point
```

## Citation

If you use this code or the protocol-audit idea in your work, please cite the paper (to be updated with DOI):

```bibtex
@article{lightmultiembed,
  title={The protocol is the performance: evaluation choices outweigh model architecture in spatial domain identification},
  author={Author One and Author Two},
  journal={Displays},
  year={2026}
}
```

## License

Released under the MIT License. See `LICENSE`.
