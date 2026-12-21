# Shapeleter

**Shapelet Enhancer** for time series classification and extrinsic regression. The notebook in this repository demonstrates univariate classification.

Changchun He, Xin Huo, Baohan Mi, and Chentao Liu. *Knowledge-Based Systems*, 352, article 117035, 2026. [Paper](https://doi.org/10.1016/j.knosys.2026.117035)

## Method

1. Shapeleter selects informative, low-redundancy shapelets from a candidate pool using a hypergraph and a Jaccard similarity criterion.
2. Absolute and ordinal position encodings complement the shapelet matching features. The classifier constructs feature views from the raw series, its first difference, the Hilbert transform and the difference of the Hilbert transform.
3. Four ridge classifiers fit on different combinations of the shapelet features and combine their predictions by hard voting.

## Repository files

| File | Purpose |
| --- | --- |
| [Shapeleter.ipynb](Shapeleter.ipynb) | Reference `ShapeleterClassifier` implementation and a ten-seed ArrowHead example. |

## Quick start

Clone the repository and install these dependencies in the Python 3.10 environment used by Jupyter. The pins pair aeon 1.1.0 with compatible pandas and SciPy versions. The PyTorch command below installs CPU wheels on Linux and Windows.

~~~bash
git clone https://github.com/CCHe64/Shapeleter.git
cd Shapeleter
python -m pip install notebook "numpy==1.24.4" "scipy==1.10.1" "pandas==2.2.3" "scikit-learn==1.5.0" "numba==0.58.1" "aeon==1.1.0" "hypergraphx==1.7.8"
python -m pip install "torch==2.2.0" --index-url https://download.pytorch.org/whl/cpu
jupyter notebook Shapeleter.ipynb
~~~

On macOS, install `torch==2.2.0` from PyPI.

Run the notebook in order. It uses the predefined ArrowHead split, prints test accuracy for seeds `0` through `9` and reports the mean. For one run, fit `ShapeleterClassifier(random_state=0)` after executing the definition cells. Pass equal-length univariate series of shape `(n_cases, 1, n_timepoints)` and integer training labels.

### Use with aeon

aeon 1.7.0 provides `aeon.classification.shapelet_based.ShapeleterClassifier`. Use a separate environment for that implementation and consult the API for its parameter names and dependencies. [aeon API](https://www.aeon-toolkit.org/en/latest/api_reference/auto_generated/aeon.classification.shapelet_based.ShapeleterClassifier.html)

## Benchmark results

The figure summarizes the classification ranks of Shapeleter and the shapelet-based comparators on 112 UCR datasets.

![Critical difference diagram comparing Shapeleter with four shapelet-based classifiers](https://github.com/user-attachments/assets/9e69c124-3c3e-49b6-85c7-390abb6888d2)

## Citation

~~~bibtex
@article{he2026shapeleter,
  author  = {He, Changchun and Huo, Xin and Mi, Baohan and Liu, Chentao},
  title   = {Shapeleter: Shapelet enhancer via multiview positional embedding for time series classification and extrinsic regression},
  journal = {Knowledge-Based Systems},
  year    = {2026},
  volume  = {352},
  pages   = {117035},
  doi     = {10.1016/j.knosys.2026.117035}
}
~~~
