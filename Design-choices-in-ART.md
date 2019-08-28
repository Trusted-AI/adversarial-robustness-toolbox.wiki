This page documents some of the various design choices made in ART.

## Machine learning frameworks independence
ART provides wrappers for classifier models in Tensorflow, Keras, PyTorch and MXNet (Gluon), Scikit-learn, XGBoost, LightGBM, CatBoost, and GPy. All computations in the library (attacks, defenses, metrics, etc.) are framework independent and performed with Numpy.

## Types of machine learning models
ART supports classifier models with any input shape format (e.g. images, tabular data (rows and columns), etc.).

## Supported Python versions
ART is tested for Python 3. We currently test it for Python 3.6, with Tensorflow {1.12, 1.13, 1.14, 2.0} and the latest versions of Keras, PyTorch and MXNet.