---
layout: default
title: Incentivizing Truthfulness and Collaborative Fairness in Bayesian Learning
parent: Research
nav_exclude: true
---

# Incentivizing Truthfulness and Collaborative Fairness in Bayesian Learning
{: .fs-9 }

R.H.L. Sim, J. Fan, X. Tian, X. Xu, P. Jaillet, & B.K.H. Low. 2026.
{: .fs-6 .fw-300 }

<a href="https://openreview.net/forum?id=YgzbofmRr6" class="btn-whole">View Source</a>

---

## Abstract

Collaborative machine learning involves training high-quality models using datasets from a number of sources. To incentivize sources to share data, existing data valuation methods fairly reward each source based on its data submitted as is. However, as these methods do not verify nor incentivize data truthfulness, the sources can manipulate their data (e.g., by submitting duplicated or noisy data) to artificially increase their valuations and rewards or prevent others from benefiting. This paper presents the first mechanism that provably ensures (**F**) collaborative fairness and incentivizes (**T**) truthfulness at equilibrium for Bayesian models. Our mechanism combines semivalues (e.g., Shapley value), which ensure fairness, and a truthful data valuation function (DVF) based on a validation set that is unknown to the sources. As semivalues are influenced by others' data, we introduce an additional condition to prove that a source can maximize its expected data values in coalitions and semivalues by submitting a dataset that captures its true knowledge. Additionally, we discuss the implications and suitable relaxations of (**F**) and (**T**) when the mediator has a limited budget for rewards or lacks a validation set. Our theoretical findings are validated on synthetic and real-world datasets.

## Gallery

<div class="gallery-wrapper">
  <figure class="gallery">
    <div class="gallery-image-frame">
      <img src="../img/thumbnails/thumbnail-dvf.png" class="gallery-image">
    </div>
    <figcaption>Poster <span class="gallery-flag" aria-label="South Korea">🇰🇷</span></figcaption>
  </figure>
  <figure class="gallery">
    <div class="gallery-image-frame">
      <img src="../img/thumbnails/thumbnail-dvf.gif" class="gallery-image">
    </div>
    <figcaption>Overview <span class="gallery-flag" aria-label="South Korea">🇰🇷</span></figcaption>
  </figure>
</div>

## Cite

```
@inproceedings{sim2026incentivizing,
  title={Incentivizing Truthfulness and Collaborative Fairness in {B}ayesian Learning},
  author={Sim, Rachael Hwee Ling and Fan, Jue and Tian, Xiao and Xu, Xinyi and Jaillet, Patrick and Low, Bryan Kian Hsiang},
  booktitle={Proc. ICML},
  pages={113150--113187},
  year={2026},
  editor={Zhang, Tong and Dudik, Miroslav and Jaggi, Martin and Agarwal, Alekh and Li, Sharon and Schuurmans, Dale and Zhu, Jerry and Berkenkamp, Felix and Dong, Hanze and Bietti, Alberto},
  volume={306},
  series={Proceedings of Machine Learning Research},
  month={06--11 Jul},
  publisher={PMLR}
}
```
