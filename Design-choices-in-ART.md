This page documents some of the various design choices made in ART.

## Machine learning frameworks independence
ART provides wrappers for models in Tensorflow, Keras, PyTorch and MXNet (Gluon). These frameworks are supported under a unified API (the `Classifier`). An implication of this choice is that most computations in the library (attacks, defenses, metrics, etc.) are performed in Numpy, and results are provided as Numpy arrays.

## Types of machine learning models
Currently, ART supports neural network classifiers on images. We are looking into extending it to more general classifiers and other types of data.

## Supported Python versions
ART aims to run on Python {>=2.7,>=3.4}. We currently test it for Python 2.7 and 3.5, with Tensorflow {1.5, 1.7, 1.10} and the latest versions of Keras, PyTorch and MXNet. As a consequence, code contributions to ART should be compatible with the mentioned Python versions.