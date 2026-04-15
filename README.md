# ICPC
ICPC RUNNR
# ICPC Experiments

This repository contains simple, reproducible empirical illustrations for the
ICPC framework ("Information-Constrained Predictive Convergence").

## What these experiments show

Under the **same optimization objective** (logistic loss) and the **same SGD-based
training procedure**, different model classes can converge toward different
empirical predictive limits.

This is consistent with the ICPC interpretation that predictive systems
converge toward a **model-class-dependent floor** rather than, in general,
to perfect prediction.

## Included experiments

- `breast_cancer_experiment.py`
  - Wisconsin Breast Cancer dataset
  - Restricted model: logistic classifier on 2 PCA features
  - Richer model: logistic classifier on all features

- `wine_experiment.py`
  - UCI Wine dataset (binary task: class 0 vs 1)
  - Restricted model: logistic classifier on 2 PCA features
  - Richer model: logistic classifier on all features

## Installation

## License & Usage

Copyright (c) 2026 [Howard Brown Jr.]

All rights reserved.

This repository contains research code accompanying the paper:

**"Information-Constrained Predictive Convergence (ICPC)"**

Permission is granted to use, reproduce, and modify this code for
**academic, research, and non-commercial purposes**, provided that
proper attribution is given to the original author.

Commercial use, redistribution, or incorporation into proprietary
systems requires explicit written permission.

This code is provided "as is", without warranty of any kind, express or implied.

## Citation

If you use this work, please cite:
```bash
pip install -r requirements.txt
