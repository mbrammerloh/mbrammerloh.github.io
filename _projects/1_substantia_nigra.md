---
layout: page
title: Iron-induced transverse relaxation in the substantia nigra
description: Toward an MRI biomarker of dopaminergic neurons for an earlier diagnosis of Parkinson's disease
img: assets/img/projects/sn_mri_neuron_microscopy.jpg
importance: 1
related_publications: true
_styles: >
  .post-description { font-size: 1.35rem; font-weight: 300; }
---

In Parkinson's disease, iron-rich dopaminergic neurons in a small midbrain region, the substantia nigra, die off — most strongly in its subregion nigrosome 1.
By the time Parkinson's is diagnosed, about half of these neurons are already irreversibly lost.
Detecting their loss with MRI could enable an earlier diagnosis and better treatment options.
In my PhD, I aimed to use MRI as a microscope for these neurons.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/sn_mri_neuron_microscopy.jpg" title="MRI and histological iron quantification of dopaminergic neurons" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    MRI as microscopy of dopaminergic neurons. We aim to use MRI of the substantia nigra (A) to measure iron-rich dopaminergic neurons.
    Usually, this is only possible invasively, for example with X-ray fluorescence microscopy of the cellular iron distribution (B), where the iron-rich somata of dopaminergic neurons appear as yellow structures.
    Adapted from Brammerloh et al., 2024 (CC BY 4.0).
</div>

## Neurons as miniature magnets

MRI cannot resolve single cells in the living human brain: a voxel at the highest currently achievable resolution contains more than 1000 neurons, and dopaminergic neurons make up only 5% of the tissue.
To bridge this gap, we developed a biophysical model of the contribution of different cells to the MRI signal.
It showed that the iron in the neuromelanin of dopaminergic neurons dominates the effective transverse relaxation rate R2\* in nigrosome 1, and that this contribution reflects the product of the neurons' density and iron concentration {% cite brammerloh2021measuring %}.

To characterize how iron-rich neurons respond to a magnetic field, we used ultra-high-resolution MRI of post mortem brain tissue to detect single neurons for the first time and quantified the iron content of the same neurons with ion-beam and X-ray fluorescence microscopy {% cite brammerloh2024insitu %}.
Iron-rich dopaminergic neurons turned out to be much more strongly magnetic than other iron-rich cells.
This explains their unexpectedly high impact on the MRI signal and makes it possible to measure them with a standard clinical MRI scanner.

## Swallow tail sign revisited

The swallow tail sign is a well-known radiological sign in MR images that disappears in Parkinson's disease, which was interpreted as the loss of dopaminergic neurons in nigrosome 1.
However, our model predicts that nigrosome 1 appears dark in such images, whereas the swallow tail sign appears bright.
By mapping the nigrosomes precisely in 3D histology, we showed that nigrosome 1 only partially overlaps with the swallow tail sign and is not identical to it {% cite brammerloh2022swallow %}.
The disappearance of the swallow tail sign therefore does not mean the loss of nigrosome 1.
[Radiopaedia](https://radiopaedia.org/articles/swallow-tail-sign-substantia-nigra) has taken up these results to make the corrected interpretation available in clinical practice.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/sn_swallow_tail_nigrosome1.jpg" title="Swallow tail sign versus nigrosome 1" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Swallow tail sign versus nigrosome 1. On in vivo MRI (A, B), the swallow tail sign appears as a dark–bright–dark contrast resembling the tail of a swallow; its bright part (STh, blue arrow) was interpreted as nigrosome 1.
    In 3D block-face images (C, D), nigrosome 1 (N1, red arrow) appears as a dark stripe.
    Their comparison after registration (E) shows that both structures only partially overlap.
    From Brammerloh et al., 2022 (CC BY 4.0).
</div>

## An open nigrosome atlas

We made our 3D histological atlas of the five nigrosomes, co-aligned to the MNI152 2009b space, openly available to enable nigrosome-specific MRI studies {% cite brammerloh2026nigrosome %}.
The atlas, the scripts to generate it, and usage examples are in the [nigrosome atlas repository on OSF](https://osf.io/gsphy/).
The atlas was used to demonstrate the [differential involvement of the nigrosomes in Parkinson's disease](https://www.biorxiv.org/content/10.64898/2026.09.24.754224v1) in vivo for the first time {% cite li2026selective %}.
It also helped to examine [nigrosome-like structures in chimpanzees](https://www.biorxiv.org/content/10.64898/2026.05.08.721830v1) {% cite buttner2026single %}.

## Toward an earlier diagnosis

Based on these results, the international [IronSleep](https://www.cbs.mpg.de/neurophysics/third-party-funding/ironsleep) project, which combined sleep diagnostics with MRI and ended in 2025, tested whether iron-rich dopaminergic neurons can be measured in the living human brain and whether this enables an earlier diagnosis of Parkinson's disease.

Together, our results explain how iron-rich dopaminergic neurons shape the MRI signal in the substantia nigra, improve the clinical interpretation of MR images in this region, and represent an important step toward an earlier MRI-based diagnosis of Parkinson's disease.
Such an early diagnosis could allow novel treatments, which are currently being tested, to slow down the loss of dopaminergic neurons at an early stage.
