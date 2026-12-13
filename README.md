# Bloch-channels-interactive

Interactive visualization of single-qubit channels on the Bloch ball, accompanying the poster
*Affine Geometry & Complete Positivity of Single-Qubit Channels*.

Every qubit channel acts on Bloch vectors as an affine map **r ↦ Tr + t**, which turns the
Bloch ball into an ellipsoid.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/95719/Bloch-channels-interactive/blob/main/bloch_channels_interactive.ipynb)

## Contents
- **Part 1:** sliders for the bit-flip, depolarizing, amplitude-damping and phase-damping
  channels; the image ellipsoid and (T, t) update live.
- **Part 2:** the SVD T = O₁ diag(s) O₂ᵀ shown as four steps (rotate, stretch, rotate, shift),
  with sliders for γ, p and the two rotation angles.

## How to run
Click **Open in Colab** above and run all cells (the first cell installs the packages).
Locally: `pip install numpy matplotlib ipywidgets`, then open the notebook in Jupyter.
