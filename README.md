# ML model explorer

Interactive, in-browser explanations of common machine learning models, plus Latin hypercube sampling (LHS) with a small neural network surrogate.

**Live page:** https://kwan-s.github.io/ml-model-explorer/

## What is in it
- Supervised: linear and logistic regression, K-nearest neighbours, decision tree, random forest, gradient boosting, support vector machine, neural network, Gaussian process regression
- Unsupervised: K-means, principal component analysis
- LHS compared with simple random sampling, and a deliberately poor (diagonal) LHS
- A rule-of-thumb comparison table

## Run it
Open `index.html` in a browser. It is one file with no build step, server or external libraries.

## Limits
- Teaching tool only. The models are small implementations written for illustration, not for analysis or design.
- All data are synthetic. The LHS "simulator" is a made-up function, not building physics.
- Comparison table entries are generalizations.
- Check references, including chapter and section numbers, before citing them.

Built with AI assistance (Claude).
