[wiki work in progress]

# Default Summary Writer

ART 1.9 introduces a Summary Writer API which collects metrics about losses, gradients, adversarial patches and textures, etc. at strategic locations in the supported attacks. ART 1.9 provides a default implementation `art.summary_writer.SummaryWriterDefault` and allows users to implement custom summary writers by implementing base class `art.summary_writer.SummaryWriter`.

## Attacks supporting Summary Writer

- `art.attacks.evasion.ProjectedGradientDescent*`
- `art.attacks.evasion.AdversarialPatch*`
- `art.attacks.evasion.AdversrialTexture*`

The attack’s Summary Writer is activated with argument `summary_writer`:

* Boolean: Default writer and output in current location
* String: Default writer and output in defined path
* SummaryWriter: Custom writer in custom location

## Default Metrics (so far)

* All metrics as function of iteration step

### 1. Total Loss and available loss components per sample
### 2. Norms of gradients per mini-batch
### 3. Adversarial Patch and Texture

### 4. Indicators of Attack Failure per sample ([Pintor et al., 2021](https://arxiv.org/abs/2106.09947))

 - #### Silent Success (I<sub>1</sub>)

_Tracks if adversarial example switches back to benign._

 - #### Break-point Angle (I<sub>2</sub>)

_Quantifies attack convergence._

 - #### Increasing Loss (I<sub>3</sub>)

_Quantifies attack convergence rate._

 - #### Zero Gradients (I<sub>4</sub>)

_Checks quality of loss gradients._

## TensorBoard Analysis of Scalar Values

![](https://github.com/Trusted-AI/adversarial-robustness-toolbox/blob/development_maintenance_190/docs/images/summary_writer_scalar.png)

## TensorBoard Analysis of Adversarial Patches

![](https://github.com/Trusted-AI/adversarial-robustness-toolbox/blob/development_maintenance_190/docs/images/summary_writer_patch.png)

# Custom Summary Writer

Users can create custom summary writers to collect custom metrics by implementing `art.summary_writer.SummaryWriter` and adding custom metrics in method `update`:

```python
def update(self, batch_id, global_step, grad=None, patch=None, estimator=None, x=None, y=None, **kwargs):
```

providing access to current batch ID and global step, gradients, patches, estimator, input and label data.
