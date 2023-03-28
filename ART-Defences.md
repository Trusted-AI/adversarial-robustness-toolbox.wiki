1. [Preprocessor](#1-preprocessor)
2. [Postprocessor](#2-postprocessor)
3. [Trainer](#3-trainer)
4. [Transformer](#4-transformer)
4. [Detector](#5-detector)
​
# 1. Preprocessor
* InverseGAN ([An Lin et al. 2019](https://arxiv.org/abs/1911.10291))
* DefenseGAN ([Samangouei et al. 2018](https://arxiv.org/abs/1805.06605))
* Video Compression ([Carlini et al., 2019](https://arxiv.org/abs/1902.06705))
* Resampling ([Yang et al., 2019](https://arxiv.org/abs/1809.10875))
* Thermometer Encoding ([Buckman et al., 2018](https://openreview.net/forum?id=S18Su--CW))
* MP3 Compression ([Carlini, N. & Wagner, D., 2018](https://arxiv.org/abs/1801.01944))
* Total Variance Minimization ([Guo et al., 2018](https://openreview.net/forum?id=SyJ7ClWCb))
* PixelDefend ([Song et al., 2017](https://arxiv.org/abs/1710.10766))
* Gaussian Data Augmentation ([Zantedeschi et al., 2017](https://arxiv.org/abs/1707.06728))
* Feature Squeezing ([Xu et al., 2017](http://arxiv.org/abs/1704.01155))
* Spatial Smoothing ([Xu et al., 2017](http://arxiv.org/abs/1704.01155))
  * Spatial Smoothing PyTorch
  * Spatial Smoothing TensorFlow v2
* JPEG Compression ([Dziugaite et al., 2016](https://arxiv.org/abs/1608.00853))
* Label Smoothing ([Warde-Farley and Goodfellow, 2016](https://pdfs.semanticscholar.org/b5ec/486044c6218dd41b17d8bba502b32a12b91a.pdf))
* Virtual adversarial training ([Miyato et al., 2015](https://arxiv.org/abs/1507.00677))
* Cutout ([DeVries et al., 2017](https://arxiv.org/abs/1708.04552))
  * Cutout PyTorch
  * Cutout TensorFlow v2
* Mixup ([Zhang et al., 2017](https://arxiv.org/abs/1710.09412))
  * Mixup PyTorch
  * Mixup TensorFlow v2
* CutMix ([Yun et al., 2019](https://arxiv.org/abs/1905.04899))
  * CutMix PyTorch
  * CutMix TensorFlow v2
​
# 2. Postprocessor
* Reverse Sigmoid ([Lee et al., 2018](https://arxiv.org/abs/1806.00054))
* Random Noise ([Chandrasekaranet al., 2018](https://arxiv.org/abs/1811.02054))
* Class Labels ([Tramer et al., 2016](https://arxiv.org/abs/1609.02943), [Chandrasekaranet al., 2018](https://arxiv.org/abs/1811.02054))
* High Confidence ([Tramer et al., 2016](https://arxiv.org/abs/1609.02943))
* Rounding ([Tramer et al., 2016](https://arxiv.org/abs/1609.02943))
​
# 3. Trainer
* General Adversarial Training ([Szegedy et al., 2013](http://arxiv.org/abs/1312.6199))
* Madry's Protocol ([Madry et al., 2017](https://arxiv.org/abs/1706.06083))
* Fast Is Better Than Free ([Wong et al., 2020](https://arxiv.org/abs/2001.03994))
​* Certified Adversarial Training ([Mirman et al., 2018](http://proceedings.mlr.press/v80/mirman18b/mirman18b.pdf))
* Interval Bound Propagation ([Gowal et al., 2018](https://arxiv.org/abs/1810.12715))
* DP-InstaHide ([Borgnia et al., 2021](https://arxiv.org/abs/2103.02079))

# 4. Transformer
​
## 4.1 Evasion
* Defensive Distillation ([Papernot et al., 2015](https://arxiv.org/abs/1511.04508))
​
## 4.2 Poisoning
* Neural Cleanse ([Wang et al., 2019](http://people.cs.uchicago.edu/~ravenben/publications/abstracts/backdoor-sp19.html))
* STRong Intentional Perturbation (STRIP) ([Gao et al., 2019](https://arxiv.org/abs/1902.06531))
​
# 5. Detector
​
## 5.1 Evasion
* Basic detector based on inputs
* Detector trained on the activations of a specific layer
* Detector based on Fast Generalized Subset Scan ([Speakman et al., 2018](https://arxiv.org/pdf/1810.08676))
​
## 5.2 Poisoning
* Detection based on activations analysis ([Chen et al., 2018](https://arxiv.org/abs/1811.03728))
* Detection based on data provenance ([Baracaldo et al., 2018](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8473440))
* Detection based on spectral signatures ([Tran et al., 2018](https://papers.nips.cc/paper/8024-spectral-signatures-in-backdoor-attacks.pdf))
* Reject on Negative Impact (RONI) ([Nelson et al., 2019](https://people.eecs.berkeley.edu/~tygar/papers/SML/misleading.learners.pdf))