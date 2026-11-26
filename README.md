# Automatic Segmentation of EEG patterns

## Overview
repository contains:
- app to label EEG recordings based on patterns.
- neural networks models trained with supervised learning to automatically segment EEG patterns.

Within the app, trained model are loaded to propose via inference a first segmentation. This proposal can be refined manually or directly accepted, allowing for faster labelling or large datasets.

## Inputs
Based on the model, inputs can be different:
- 1D time-series of the EEG.
- 2D spectrogram of the EEG
- {EEG + spectrogram}
- {spectrogram + PSD + handmade 1D features}

The different inputs can also intervene and be fused later in the model architecture rather that directly at the start. 

## Architectures

More details provided in upcoming publication.

The tested model must be lightweigth and trained on a relatively little datasets due to the difficulty in annotating EEG data. Most consist of modified 1D/2D Unet backbones with gated attention or standard attention (transformer one) based connections and blocks.
Dedicated branch to analyse PSD, handmade feature and to focus on specific EEG bands are implemented and fused to the backbones.



  

## Train
Edit a config in `experiments/` then run:

```bash
python train.py --config experiments/focal_hier_linear.yaml
```

Outputs a HF-like folder:

- `config.json` (architecture name + kwargs)
- `stats.json` (mean/std)
- `model.pt` (state_dict)
- `loss_curve.png`

## Add a new architecture
1. Create `src/models/my_model.py` and decorate the class with `@register_model("my_name")`
2. Import it once in `train.py` (or add an auto-import mechanism)
3. Point your experiment config `model.name` to `my_name`

## App

The app allows for automatic segmentation of EEG patterns. For visualisation, both the EEG time-series and spectrogram are provided. Each segment is of T seconds (generally between 30s to 1 min). 

To select a pattern, one can directly frame it on the time-series or adjust points of the labelling mask.
