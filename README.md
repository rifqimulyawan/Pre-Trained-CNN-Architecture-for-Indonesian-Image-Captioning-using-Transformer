# Pre-Trained CNN Architecture for Indonesian Image Captioning using Transformer

> A comprehensive analysis of pre-trained CNN architectures for image captioning, using a Transformer model as the decoder. Experimentation uses the Flickr8k dataset with Indonesian captions, with key findings on encoder fine-tuning performance.

<div align="center">

<img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/PyTorch-1.11-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/Transformer-Decoder-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="Transformer" />
<img src="https://img.shields.io/badge/Dataset-Flickr8k-FF6B6B?style=flat-square&logo=flickr&logoColor=white" alt="Dataset" />
<img src="https://img.shields.io/badge/License-GPL--3.0-22B14C?style=flat-square&logo=opensourceinitiative&logoColor=white" alt="License" />
<img src="https://img.shields.io/badge/Platform-Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=black" alt="Platform" />

</div>

---

## Contributions

- **Transformer-based captioning for Indonesian** — to our knowledge, the first published Indonesian image captioning model with a Transformer decoder; prior Indonesian work relied on RNN decoders (LSTM, GRU, adaptive-attention LSTM).
- **Two new benchmark resources** — Flickr8k Bahasa (40,460 captions) and Flickr30k Bahasa (158,915 captions): Indonesian annotations produced by translating the official captions and manually cross-checking them, publicly shared via the Drive links below.
- **Systematic encoder study** — a controlled comparison of 8 pre-trained CNN encoders plus an encoder fine-tuning analysis, extending the upstream scope (ResNet-only) to the full torchvision family.
- **Peer-reviewed and reproduced** — results published in ICOIACT 2022 (IEEE Xplore) and JOIV 7(2), 2023; experiment notebooks preserved on Colab.

---

## Features

| Feature | Description |
|---------|-------------|
| **8-CNN Benchmark Harness** | One generic encoder interface over torchvision models — ResNet18/34/50/101, VGG16, GoogLeNet, InceptionV3, EfficientNet-B0/B1 |
| **Transformer-only Decoder** | Multi-head attention with configurable layers, heads, and beam width |
| **Indonesian Captioning** | Trained on Flickr8k Bahasa and Flickr30k Bahasa — Indonesian annotations translated and manually cross-checked |
| **Pre-built Indonesian Vocabulary** | Ships `vocab.txt` (6,727 tokens) — the exact vocabulary used for the reported runs |
| **Full Metric Suite** | BLEU-1..4, METEOR, ROUGE-L, CIDEr via NLTK + pycocoevalcap |
| **Encoder Fine-tuning** | Per-layer fine-tuning controls (`--fine-tune`) for the CNN encoder |
| **Google Colab Ready** | Designed to run seamlessly in Google Colab with GPU support |

---

## Tech Stack

| Category | Technology |
|----------|-----------|
| Deep Learning | PyTorch 1.11.0 + Torchvision 0.12.0 |
| NLP | NLTK 3.10.0 (tokenization) |
| Visualization | Matplotlib 3.2.1 |
| Image Processing | Pillow 12.3.0 |
| Numerical | NumPy 1.18.2 |
| Progress | tqdm 4.45.0 |
| Evaluation | [pycocoevalcap](https://github.com/salaniz/pycocoevalcap) (COCO metrics) |

---

## Dataset

Download the Flickr8k dataset with Indonesian captions:

- **Images:** [Google Drive Folder](https://drive.google.com/drive/folders/10JDnoTQK-ZnE93lgp8D6iJajIPRLL5gq?usp=sharing)
- **Annotations:** [Google Drive Folder](https://drive.google.com/drive/folders/1QgSdzriDrvpKcUcooebmKl603qubkBbe?usp=share_link) — contains `Flickr8k.token.indonesia.txt`, produced by translating the official English annotations and manually cross-checking them.

The JOIV study additionally used **Flickr30k Bahasa** (158,915 captions), prepared with the same translation procedure and the original train/dev/test splits.

---

## Installation

### Prerequisites

- Python 3.8+
- Google Colab (recommended) or local GPU environment

### Setup

```bash
pip install -r requirements.txt
pip install "git+https://github.com/salaniz/pycocoevalcap.git"
```

### Vocabulary Generation

```bash
python vocab_builder.py
```

---

## Usage

### Training

Run inside Google Colab cells after vocabulary is generated (replace `x` with desired parameter values):

```bash
python train.py \
  --encoder-type vgg16 \
  --decoder-type transformer \
  --num-heads 1 \
  --num-tf-layers 3 \
  --beam-width 3 \
  --batch-size 64 \
  --batch-size-val 16 \
  --num-epochs 50 \
  --experiment-name nv_vgg16_tf_h1_l3_bs64_16_ep50
```

### Captioning

```bash
python caption.py --encoder-type vgg16 --experiment-name nv_vgg16_tf_h1_l3_bs64_16_ep50
```

### Evaluation

```bash
python eval.py --encoder-type vgg16 --experiment-name nv_vgg16_tf_h1_l3_bs64_16_ep50
```

---

## Project Structure

```
├── models.py           # Encoder (pre-trained CNN) + Transformer decoder
├── train.py            # Training pipeline with Flickr8k dataset
├── caption.py          # Image captioning inference
├── eval.py             # Evaluation metrics (BLEU, CIDEr, etc.)
├── bleu.py             # BLEU score computation
├── utils.py            # Utility functions
├── vocab_builder.py    # Vocabulary file generator
├── vocab.txt           # Pre-built vocabulary
├── requirements.txt    # Python dependencies
└── LICENSE             # License file
```

---

## Results

Results notebooks are available on [Google Colab](https://colab.research.google.com/drive/11jZAiZuLmOEq1VusyvAB0_7-XIgxQ-dg?usp=sharing).

---

## Security

| Package | Issue | Fix |
|---------|-------|-----|
| Pillow | [CVE-2026-59200](https://nvd.nist.gov/vuln/detail/cve-2026-59200) — Decompression Bomb DoS | Upgraded to 12.3.0 |
| NLTK | [CVE-2024-39705](https://nvd.nist.gov/vuln/detail/CVE-2024-39705) — Unsafe deserialization, SSRF, path traversal, ReDoS | Upgraded to 3.10.0 |

---

## Publications

This repository accompanies the following publications:

1. R. Mulyawan, A. Sunyoto, and A. H. Muhammad, "Automatic Indonesian Image Captioning using CNN and Transformer-Based Model Approach," *2022 5th International Conference on Information and Communications Technology (ICOIACT)*, pp. 355–360, 2022. [doi:10.1109/ICOIACT55506.2022.9971855](https://doi.org/10.1109/ICOIACT55506.2022.9971855)
2. R. Mulyawan, A. Sunyoto, and A. H. Muhammad, "Pre-Trained CNN Architecture Analysis for Transformer-Based Indonesian Image Caption Generation Model," *JOIV: International Journal on Informatics Visualization*, vol. 7, no. 2, pp. 487–493, 2023. [doi:10.30630/joiv.7.2.1387](https://doi.org/10.30630/joiv.7.2.1387)

---

## Acknowledgements

This codebase is adapted from **[aravindvarier/Image-Captioning-Pytorch](https://github.com/aravindvarier/Image-Captioning-Pytorch)** (GPL-3.0) — a hyperparameter analysis framework for image captioning with CNN+LSTM and CNN+Transformer architectures.

Modifications made in this derivative work (2022–2023):

- **Generalized the encoder** from a ResNet-only wrapper (`self.resnet`) to any torchvision pre-trained CNN via `getattr(models, model_type)` with per-architecture tail trimming (GoogLeNet/InceptionV3 drop the last three modules instead of two) — this is what enables the 8-encoder benchmark.
- **Streamlined to a Transformer-only decoder** — removed the upstream LSTM decoder path (`AdditiveAttention`, `MLP_init`, `Decoder`) so the codebase focuses on the CNN + Transformer variant reported in the papers.
- **Indonesian datasets**: wired training, evaluation, and `vocab_builder.py` to `Flickr8k.token.indonesia.txt`, and shipped a pre-built Indonesian `vocab.txt` (6,727 tokens).
- Added **`caption.py`** for standalone single-image inference (self-contained vocabulary loading and a `predict()` helper used for the papers' qualitative figures).
- Experiment result CSVs renamed to `*Paper-*.csv` to record the per-run metrics reported in the publications.
- **Encoder fine-tuning** controls exercised for the JOIV experiments (`--fine-tune`).

---

## Notes on the published versions

A small number of reference records resolve to unintended works due to citation-manager lookups (ICOIACT refs [3], [10], [29]; JOIV refs [28], [29]). The intended sources are Papineni et al. 2002 for BLEU and Hodosh et al. 2013 for the Flickr8k dataset. All reported results are unaffected.

---

## License

This project is licensed under the **GNU General Public License v3.0**, inherited from the upstream codebase it is adapted from. See [LICENSE](LICENSE) for details.

## Developer

**Rifqi Mulyawan** — [rifqimulyawan.com](https://rifqimulyawan.com)
