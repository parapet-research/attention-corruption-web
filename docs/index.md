---
highlights:
  - title: "The attention is the target"
    text: "The objective is defined on the encoder's attention logits, with no detection loss. The attack never looks at the detector's output while it optimises."
  - title: "No patch, no sink token"
    text: "Prior attention attacks rely on a visible patch that introduces an attacker-owned token. Ours is an imperceptible, full-image ℓ∞ perturbation that corrupts the model's own attention."
  - title: "Three targets, one weakness"
    text: "Dispersion, re-ranking and peak-suppression each break the attention in a different way, and all three push DETR-R50 below 3 mAP."
  - title: "Dense and deformable attention"
    text: "The targets act on the attention weights, not on how they are computed, so the same attack carries over to DINO's deformable attention."

stats:
  - value: "0.97"
    label: "mAP on DETR-R50"
    note: "from 42.1 clean"
  - value: "1.44"
    label: "mAP on DINO-Swin-L"
    note: "from 56.8 clean"
  - value: "~4×"
    label: "lower mAP than the strongest prior attack"
    note: "same budget and iteration count"
  - value: "8"
    label: "detection transformers evaluated"
    note: "dense and deformable attention"
---

## Abstract {#overview}

Adversarial vulnerability remains a major concern when vision models are
deployed in safety-critical systems, where object detection is a core
downstream task. Detection transformers have emerged as leading object
detectors, yet their adversarial robustness is underexplored relative to their
CNN-based counterparts. These models pass backbone features through an
attention-based encoder, and the decoder queries attend to the encoder output to
localise and classify objects. Most existing attacks target the detection
output, while those that target attention either act on backbone attention or
rely on a visible patch that introduces an attacker-owned sink token.

In this paper, we introduce the first attack on detection transformers that
optimises an encoder-attention objective under an imperceptible, full-image
perturbation. This drives the model's global attention toward a corrupted
target, and the attack extends to deformable attention as well. We show that
across three qualitatively distinct corruption objectives (dispersion,
re-ranking and peak-suppression), detection consistently drops, suggesting that
the weakness arises from disrupting the attention structure. The attack
establishes state-of-the-art results on COCO, collapsing DETR-R50 (dense
attention based) from 42.1 to 0.97 mAP and DINO-Swin-L (deformable attention
based) from 56.8 to 1.44 mAP.

{% include stats.html %}

## Contributions {#contributions}

{% include highlights.html %}

## Method {#method}

Every decoder query in a detection transformer reads the memory produced by the
encoder. If that memory is corrupted, the decoder inherits degraded
representations and detection collapses, however capable the backbone or
decoder. So instead of attacking the detection output, we attack the encoder
attention directly.

A clean forward pass gives the detected objects and the encoder tokens that
fall inside them. For each of those tokens, a corruption operator turns its
clean final-layer attention logits into a fixed target, and PGD optimises an
$$\ell_\infty$$-bounded perturbation that drives the attention toward it.

{% include figure.html
   src="figures/pipeline.png"
   alt="The attack framework. Top: a clean pass produces detections, the tokens inside the detected boxes are selected, and their final-layer encoder attention is turned into a fixed target. Bottom: the perturbed image passes through the frozen backbone and encoder, the layer-6 attention is compared to the target with an MSE loss, and the perturbation is updated over ten PGD steps."
   caption="**Attack framework.** The corruption objective turns the clean final-layer encoder attention into a fixed target, and PGD optimises an $\\ell_\\infty$ bounded perturbation against it. The model is frozen throughout."
   width="text" %}

### Corruption targets {#targets}

Each target destroys a different property of an attention row:

- **Dispersion** sets every logit equal, spreading attention uniformly so every
  object token receives the same pooled context.
- **Re-ranking** reverses the order of the logits, so the most-attended key
  becomes the least-attended.
- **Peak-suppression** moves the dominant peak onto the least-attended key and
  flattens the rest.

{% include figure.html
   src="figures/targets.svg"
   alt="A clean attention row and the three corruption targets: dispersion (a flat row), re-ranking (the row's order reversed) and peak-suppression (a single peak at the previously least-attended key)."
   caption="**A clean logit row and its three corruption targets**, which remove its concentration, its ordering and its dominant mode."
   width="text"
   pad="true" %}

**Deformable attention.** In DINO, each query attends to a small set of learned
sampling locations instead of every token, but the weights over those locations
are still a normalised distribution. The targets act on that distribution, so
the same objective and optimisation apply unchanged.

## Results {#results}

All results are on the 5,000 images of COCO 2017 val, reporting mAP@[.5:.95];
**lower is better**. Following AFOG, the perturbation budget is
$$\epsilon = 8/255$$ with 10 iterations.

<table>
  <thead>
    <tr>
      <th rowspan="2">Attack</th>
      <th rowspan="2">Type</th>
      <th rowspan="2" style="text-align:right">Pert. budget</th>
      <th rowspan="2" style="text-align:right">Iters.</th>
      <th colspan="2" style="text-align:center">Adversarial mAP ↓</th>
    </tr>
    <tr>
      <th style="text-align:right">DETR-R50</th>
      <th style="text-align:right">DINO-Swin-L</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>GARSDC</td><td>Sur.</td><td style="text-align:right">0.05</td><td style="text-align:right">3000+</td><td style="text-align:right">6.0</td><td style="text-align:right">—</td></tr>
    <tr><td>GALD</td><td>Sur.</td><td style="text-align:right">0.063</td><td style="text-align:right">10</td><td style="text-align:right">20.6</td><td style="text-align:right">—</td></tr>
    <tr><td>RAD</td><td>Sur.</td><td style="text-align:right">0.063</td><td style="text-align:right">10</td><td style="text-align:right">27.2</td><td style="text-align:right">47.2</td></tr>
    <tr><td>GHFD</td><td>Sur.</td><td style="text-align:right">0.063</td><td style="text-align:right">50</td><td style="text-align:right">12.7</td><td style="text-align:right">42.3</td></tr>
    <tr><td>UEA</td><td>Sur.</td><td style="text-align:right">0.063</td><td style="text-align:right">50</td><td style="text-align:right">28.5</td><td style="text-align:right">50.7</td></tr>
    <tr><td>DAG</td><td>Sur.</td><td style="text-align:right">0.063</td><td style="text-align:right">50</td><td style="text-align:right">28.6</td><td style="text-align:right">50.7</td></tr>
    <tr><td>RAP</td><td>Sur.</td><td style="text-align:right">0.063</td><td style="text-align:right">50</td><td style="text-align:right">24.7</td><td style="text-align:right">49.5</td></tr>
    <tr class="t-sep"><td>EBAD</td><td>Vic.</td><td style="text-align:right">0.039</td><td style="text-align:right">10</td><td style="text-align:right">34.9</td><td style="text-align:right">—</td></tr>
    <tr><td>AttentionFool</td><td>Vic.</td><td style="text-align:right">—</td><td style="text-align:right">10–150</td><td style="text-align:right">21.0</td><td style="text-align:right">—</td></tr>
    <tr><td>OATB</td><td>Vic.</td><td style="text-align:right">0.078</td><td style="text-align:right">20</td><td style="text-align:right">26.6</td><td style="text-align:right">—</td></tr>
    <tr><td>AFOG</td><td>Vic.</td><td style="text-align:right">0.031</td><td style="text-align:right">10</td><td style="text-align:right">4.1</td><td style="text-align:right">7.3</td></tr>
    <tr class="t-ours"><td><strong>Ours</strong></td><td><strong>Vic.</strong></td><td style="text-align:right"><strong>0.031</strong></td><td style="text-align:right"><strong>10</strong></td><td style="text-align:right"><strong>0.97</strong></td><td style="text-align:right"><strong>1.44</strong></td></tr>
  </tbody>
</table>

**Table 1.** Comparison with state-of-the-art detection attacks. Sur./Vic.: surrogate and victim-model attacks. Ours uses dispersion on DETR and re-ranking on DINO. Baseline numbers as reported by Yahn et al. (AFOG).
{: .caption}

AFOG is the only prior attack that brings DETR-R50 near collapse. Under exactly
its budget and iteration count, our attack reaches **0.97 mAP**, about 4× lower
than AFOG's 4.1. On DINO-Swin-L it reaches **1.44** against AFOG's 7.3.

{% include figure.html
   src="figures/qualitative.jpg"
   alt="Two example images, a dog with a frisbee and a bus, each shown for DETR-R50 and DINO-Swin-L. Left: detections for benign, AFOG and ours. Right: the corresponding final-layer encoder attention. Under AFOG objects are still detected and the attention keeps its structure; under our attack the detections disappear and the attention is flattened."
   caption="**Detections (left) and final-layer encoder attention (right).** AFOG optimises a detection loss, so attention collapse is only a by-product and the attention often survives. Our attack targets the attention itself, and detection collapses with it."
   width="wide" %}

### Across eight detection transformers

<table>
  <thead>
    <tr>
      <th rowspan="2">Model</th>
      <th rowspan="2" style="text-align:right">Benign ↑</th>
      <th rowspan="2" style="text-align:right">AFOG ↓</th>
      <th colspan="3" style="text-align:center">Ours ↓</th>
    </tr>
    <tr>
      <th style="text-align:right">Dispersion</th>
      <th style="text-align:right">Re-ranking</th>
      <th style="text-align:right">Peak-supp.</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>DETR-R50*</td><td style="text-align:right">42.1</td><td style="text-align:right">4.1</td><td style="text-align:right"><strong>0.97</strong></td><td style="text-align:right">1.28</td><td style="text-align:right">2.48</td></tr>
    <tr><td>DETR-R101*</td><td style="text-align:right">43.5</td><td style="text-align:right">5.2</td><td style="text-align:right"><strong>0.93</strong></td><td style="text-align:right">1.77</td><td style="text-align:right">3.06</td></tr>
    <tr class="t-sep"><td>DINO-R50</td><td style="text-align:right">49.2</td><td style="text-align:right">5.3</td><td style="text-align:right">4.18</td><td style="text-align:right"><strong>1.38</strong></td><td style="text-align:right">1.66</td></tr>
    <tr><td>DINO-ConvNeXt</td><td style="text-align:right">55.4</td><td style="text-align:right">3.9</td><td style="text-align:right">3.98</td><td style="text-align:right">1.03</td><td style="text-align:right"><strong>1.01</strong></td></tr>
    <tr><td>DINO-Swin-L</td><td style="text-align:right">56.8</td><td style="text-align:right">7.3</td><td style="text-align:right">4.73</td><td style="text-align:right"><strong>1.44</strong></td><td style="text-align:right">1.59</td></tr>
    <tr><td>DINO-InternImage</td><td style="text-align:right">56.9</td><td style="text-align:right">7.3</td><td style="text-align:right">5.75</td><td style="text-align:right"><strong>1.10</strong></td><td style="text-align:right">1.91</td></tr>
    <tr><td>DINO-FocalNet</td><td style="text-align:right">58.5</td><td style="text-align:right">7.3</td><td style="text-align:right">4.12</td><td style="text-align:right"><strong>0.97</strong></td><td style="text-align:right">1.46</td></tr>
    <tr><td>DINO-EVA</td><td style="text-align:right">62.1</td><td style="text-align:right">12.2</td><td style="text-align:right">11.56</td><td style="text-align:right"><strong>6.64</strong></td><td style="text-align:right">12.35</td></tr>
  </tbody>
</table>

**Table 2.** Adversarial mAP across detection transformers. \*Global self-attention; the DINO models use deformable attention. Bold marks the strongest corruption target per model. AFOG numbers as reported by Yahn et al.
{: .caption}

All three targets cut detection sharply on every model, and the strongest beats
AFOG on all eight. Even EVA, at over a billion parameters and 62.1 clean mAP, loses 89% of
its accuracy.

### Attention collapse over iterations

{% include figure.html
   src="figures/attention_iterations.jpg"
   alt="A benign image with its detections, its benign encoder attention map, and the attention after 1, 2, 4 and 10 attack iterations. The structure of the benign map fades progressively until the map is nearly uniform."
   caption="**Last-layer encoder attention on DETR-R50 over attack iterations $k$**, at $\\epsilon = 8/255$. The attention degrades steadily and is flattened within a few iterations."
   width="text" %}

<div class="callout" markdown="1">
**More in the paper:** results on Pascal VOC, which component of the detector is
most vulnerable, cross-model transferability, robustness to JPEG, noise and blur
defences, and ablations over the target, optimisation space and encoder layer.
</div>

## Conclusion {#conclusion}

We introduced an evasion attack that corrupts a detection transformer's encoder
attention with an imperceptible perturbation, with no patch and no reliance on
the detection loss. It reduces DETR-R50 to 0.97 mAP, about four times lower than
the strongest prior attack under the same budget, and degrades all eight
detectors we tested, across both dense and deformable attention. To our
knowledge, this is the first work to expose encoder attention as a direct,
imperceptible attack surface in detection transformers. Future work could
investigate why it is so vulnerable and design defences that make it robust.
