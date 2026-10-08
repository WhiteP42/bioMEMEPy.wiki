## Introduction to bioMEMEPy

BioMEMEPy is a Python package for motif discovery that uses the MEME algorithm for motif discovery in a series of
sequences, be it DNA, RNA or protein. It is designed to be easy to use and add to existing Python scripts and pipelines,
requiring very little integration on the user's end.

Please keep in mind that this package is still in early alpha and many of the features are not yet implemented. You can
check out the [roadmap](Roadmap.md) to see the expected features, models and what is currently implemented.

bioMEMEPy is pip-installable and can be installed with:
```
pip install git+https://github.com/WhiteP42/bioMEMEPy.git
```
Check out the use manual by clicking [here](Manual.md).

### BioMEMEPy MEME modes
BioMEMEPy supports the following MEME modes:
- OOPS

### How does MEME work?
The MEME algorithm implemented in this package is based on the [paper].