# Provenance Note

## Timeline

- 2021–2022 — experiments conducted on Google Colab Pro (training, validation, and test runs for both publications).
- 2022 — ICOIACT conference paper published on IEEE Xplore: [doi:10.1109/ICOIACT55506.2022.9971855](https://doi.org/10.1109/ICOIACT55506.2022.9971855)
- 2023 — JOIV journal article published: [doi:10.30630/joiv.7.2.1387](https://doi.org/10.30630/joiv.7.2.1387)
- 2023-10 — this codebase released publicly under GPL-3.0.

## Code basis

Adapted from [aravindvarier/Image-Captioning-Pytorch](https://github.com/aravindvarier/Image-Captioning-Pytorch) (GPL-3.0). All borrowed code traces to that single upstream; the modifications are listed in README § Acknowledgements. Third-party libraries (torchvision pre-trained models, NLTK, pycocoevalcap) are used unmodified.

## Data provenance

Flickr8k Bahasa and Flickr30k Bahasa were produced by translating the official English annotations with Google Translate, followed by manual cross-checking. Train/dev/test splits follow the original benchmark image lists.

## Experiment records

Training and evaluation notebooks are preserved on [Google Colab](https://colab.research.google.com/drive/11jZAiZuLmOEq1VusyvAB0_7-XIgxQ-dg?usp=sharing). The `vocab.txt` in this repository is the exact vocabulary used for the reported runs.

## Reported metrics

BLEU-1..4 computed via NLTK `corpus_bleu`; METEOR, ROUGE-L, and CIDEr via pycocoevalcap (the COCO evaluation toolkit). The BLEU equations printed in the ICOIACT paper follow the standard Papineni et al. (2002) formulation.
