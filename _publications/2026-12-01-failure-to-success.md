---
title: "CutStitch: Offline Generative Trajectory Stitching for Robot Learning"
collection: publications
category: manuscripts
permalink: /publication/failure-to-success
date: 2026-12-01
venue: 'Under Review'
authors: '<u>Junha Hyung</u>*, Hyojin Jang*, Jaegul Choo (* equal contribution)'
video: /images/papers/cutstitch.mp4
header:
  teaser: papers/cutstitch_poster.jpg
links:
  - name: 'project page'
    url: 'https://junhahyung.github.io/FailureToSuccess/'
---

<video autoplay loop muted playsinline poster="/images/papers/cutstitch_poster.jpg" style="width:100%">
  <source src="/images/papers/cutstitch.mp4" type="video/mp4">
</video>

CutStitch joins a failed robot rollout to a successful one of the same environment by generating the span between them. A Goal-Conditioned World Model generates the frames, an inverse dynamics model infers the actions, and a verifier keeps the spans that reach the successful state. Retraining π<sub>0.5</sub> on this data raises its task success on eight RoboCasa tasks from 53.8 to 65.0% and on a Franka FR3 from 28.0 to 49.0%.
