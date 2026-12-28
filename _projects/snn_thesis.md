---
layout: page
title: Low-Power SNN Hardware for Neural Signal Compression
description: MSc thesis work. Ongoing.
img: assets/img/snn_thesis.png
importance: 1
category: work
---

An implantable neural recording device samples hundreds of electrodes at tens of
kilohertz. Sending that raw stream off the body is not an option: the radio would
dominate the power budget, and in an implant the power budget is limited.

{% include figure.liquid path="assets/img/snn_thesis.png" title="Implanted neural recording system" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    Neural sensors placed across the brain report to a central hub, which receives many channels of neural signals at once.
</div>

So the data has to be reduced inside the device, before the radio ever sees it.
That puts hard limits on whatever does the reducing. It has to be small, it has to
be cheap in power, and it cannot throw away the parts of the signal that
downstream decoding actually needs.

Spiking neural networks suit this problem well. They are event-driven, so channels
that are quiet cost almost nothing, and on a neural probe most channels are quiet
most of the time. SNNs while cheap in principle, still
have to be built out of real silicon, and area on an implant is scarce.

I am working on implementing an SNN under those area constraints.

Supervised by Dr. Yuming He, Dr. Yao-Hong Liu and Dr. Rajendra Bishnoi.
