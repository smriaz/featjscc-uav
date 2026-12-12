# Feat-JSCC: feature-domain JSCC of DINOv3 patch tokens for UAV scene understanding

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/smriaz/featjscc-uav/blob/main/FeatJSCC_DINOv3_UAV.ipynb)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25124537.svg)](https://doi.org/10.5281/zenodo.25124537)

Code for the paper:

> "Feature-domain joint source-channel coding of DINOv3 patch tokens for UAV scene understanding".

A UAV runs a frozen DINOv3 ViT-S/16 backbone and sends its patch tokens, not the image, through a small learned joint source-channel codec (Feat-JSCC). The codec is trained without labels, only to reconstruct the tokens, so task heads trained once on clean tokens can be applied to the received ones. One codec adapts to the SNR and to the number of channel symbols per token (1 to 16).

The notebook compares Feat-JSCC with pixel-domain DeepJSCC (with and without a DINOv3 feature loss), JPEG at channel capacity and separate coding of the same tokens, on LoveDA land-cover segmentation and UC Merced scene classification, over AWGN, Rayleigh fading and erasure channels.

## Quick start

1. Accept the DINOv3 licence on the Hugging Face page of `facebook/dinov3-vits16-pretrain-lvd1689m` and create a Hugging Face access token.
2. **Google Colab:** click the badge above, choose *Runtime > Change runtime type > GPU*, add the token as a Colab secret named `HF_TOKEN` (with *Notebook access* on), then *Runtime > Run all*.
3. **Own machine or cloud GPU:**
   ```bash
   pip install -r requirements.txt
   export HF_TOKEN=hf_...        # never commit this token
   jupyter notebook FeatJSCC_DINOv3_UAV.ipynb
   ```
   Keep `USE_DRIVE = False` and set `ROOT` in the configuration cell to a folder on a persistent disk.

The notebook downloads both datasets, trains all models and writes every table and figure of the paper to `results/` and `figures/`. Finished models and evaluated points are saved as they complete, so a rerun skips finished work. All results in the paper were produced on one NVIDIA L4 (24 GB); a full run takes several hours.

## Repository contents

| File | Purpose |
|---|---|
| `FeatJSCC_DINOv3_UAV.ipynb` | Complete pipeline: data, backbone, codecs, baselines, experiments, tables and figures |
| `requirements.txt` | Python packages for running outside Colab |

## Data and model weights

* **LoveDA** (Wang et al., 2021), Zenodo record 5706578, checked against its MD5 sums.
* **UC Merced Land Use** (Yang and Newsam, 2010), standard split from the Hugging Face dataset `torchgeo/ucmerced`.
* **DINOv3** ViT-S/16 weights (Meta), loaded through `timm`, with the Hugging Face model as a fallback.

This repository does not redistribute any data or weights. Check the licence of each dataset and of DINOv3 before reuse.

## Citation

If you use this code, please cite the paper (the reference will be updated after publication):

```bibtex
@article{islam2026featjscc,
  title   = {Feature-domain joint source-channel coding of {DINOv3} patch tokens for {UAV} scene understanding},
  author  = {Islam, S. M. Riazul, Mumtaz, Shahzad, and Kwak, Kyung-Sup},
  journal = {ICT Express},
  year    = {2026},
  note    = {Submitted}
}
```

## License

The code is released under the MIT License (see `LICENSE`).
