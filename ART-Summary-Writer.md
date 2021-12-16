[wiki work in progress]

# Default Summary Writer

## Attacks supporting Summary Writer

- `art.attacks.evasion.ProjectedGradientDescent*`
- `art.attacks.evasion.AdversarialPatch*`
- `art.attacks.evasion.AdversrialTexture*`

## Default Metrics (so far)

* All metrics as function of iteration step

### 1. Total Loss and available loss components per sample
### 2. Norms of gradients per mini-batch
### 3. Adversarial Patch and Texture

### 4. Indicators of Attack Failure per sample (Pintor et al., 2021)

 - #### Silent Success (I<sub>1</sub>)

Tracks if adversarial example switches back to benign.

 - #### Break-point Angle (I<sub>2</sub>)

Quantifies attack convergence.

 - #### Increasing Loss (I<sub>3</sub>)

Quantifies attack convergence rate.

 - #### Zero Gradients (I<sub>4</sub>)

Checks quality of loss gradients.

# Custom Summary Writer
