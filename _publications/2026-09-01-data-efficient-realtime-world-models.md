---
title: "Towards Data-Efficient and Real-Time World Models"
collection: publications
category: manuscripts
permalink: /publication/data-efficient-realtime-world-models
date: 2026-09-01
venue: 'arXiv preprint'
authors: 'Raluca Stevenson, David Bignell, Jennifer C. White, Tabish Rashid, Emanuele Aiello, Mariya Hendriksen, <u>Junha Hyung</u>, Sadegh Aliakbarian, Abdelhak Lemkhenter, Marko Tot, Katja Hofmann, Sarah Parisot (Microsoft Research)'
video: /images/papers/dertwm.mp4
header:
  teaser: papers/dertwm_poster.png
links:
  - name: 'paper'
    url: 'https://arxiv.org/abs/2611.22497'
---

<video autoplay loop muted playsinline style="width:100%">
  <source src="/images/papers/dertwm.mp4" type="video/mp4">
</video>

A two-stage discrete diffusion-based approach to world modelling: replacing the
next-token prediction paradigm with a lightweight refinement transformer that
carries out iterative masked predictions. Achieves a 79x speed-up over an
autoregressive world model with limited deterioration in output quality, and
can be trained to reproduce high-quality, consistent gameplay from roughly one
day (28 hours) of gameplay data.
