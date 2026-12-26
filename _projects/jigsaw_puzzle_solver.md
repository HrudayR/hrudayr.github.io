---
layout: page
title: Automated Jigsaw Puzzle Solver
description:
img: assets/img/puzzle_pieces.png
importance: 3
category: work
---

**Tools:** Python · PyTorch · NumPy · OpenCV  
**Focus:** Computer vision, shape analysis, deep learning, Transformers  
**Team:** Hruday Ramachandra, Mateusz Rębacz, Vishnu Karthik Ramesh Selvam · [GitHub repository](https://github.com/HrudayR/Puzzle-solver)

---

{% include figure.liquid path="assets/img/puzzle_pieces.png" title="Curved jigsaw pieces" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    One image cut into jigsaw pieces. The goal is to put them back together without seeing the original.
</div>

### The Problem

Imagine solving a 1000-piece jigsaw puzzle without the picture on the box. You would look at two things: the **shape** of each piece's edge and the **colours and patterns** near that edge. Then you would try pieces until they click.

A computer has to learn both of those skills from scratch. It also faces a huge search problem: with N pieces there are N! possible arrangements, far too many to try one by one. Solving this well is useful in real life, for example when restoring broken frescoes, rebuilding archaeological finds or piecing together shredded documents.

The best recent method (Heck et al., 2025) handles the search part well. It uses a Transformer, a type of neural network that looks at all the pieces at once instead of placing them one at a time. But it assumes every piece is a **plain square**, and real jigsaw pieces are not. Their knobs and holes are exactly what tells you which pieces belong together.

So we asked a simple question: **what if we give the computer the shape of each piece back?**

---

### Our Approach

We kept the overall design of Heck et al. and changed only the first step, the part that describes each piece. Our version describes every piece in two separate ways:

1. **Its shape**, using Fourier descriptors.
2. **Its look near the edges**, using either fixed image filters or a small neural network that learns.

These two descriptions are joined into one summary per piece. A Transformer then compares every piece against every other piece and decides where each one goes.

<div class="row justify-content-center">
    <div class="col-md-7">
        {% include figure.liquid path="assets/img/puzzle_pipeline.png" title="Pipeline architecture" class="img-fluid rounded z-depth-1" %}
        <div class="caption">The full pipeline: describe each piece by shape and texture, combine the two, and let a Transformer work out the arrangement.</div>
    </div>
</div>

**Describing shape.** We trace the outline of each piece and break it into a set of simple waves, much like splitting a sound into its notes. Smooth curves become slow waves, and sharp knobs become fast ones. A small set of these numbers is enough to describe the shape, and they stay the same however the piece is rotated.

{% include figure.liquid path="assets/img/puzzle_fourier.png" title="Fourier descriptor pipeline" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    From outline to numbers: the piece's edge is traced, broken into waves, and rebuilt from just 20 of them.
</div>

**Describing texture.** Shape alone cannot tell apart two pieces with similar knobs, so we also look at the colours and patterns along each edge. We tried two options:

- **Fixed filters (Gabor):** a ready-made set of pattern detectors that need no training.
- **A learnable network (CNN):** a small neural network that learns which visual details matter most.

Because shape is already covered, the network only has to focus on texture, which makes its job easier.

**Teaching it what "fits" means.** During training, the model sees three edges at a time: one edge, a matching edge and a non-matching edge. It learns to place the matching pair close together and push the wrong one away. Over many examples, edges that fit end up near each other.

**Putting the puzzle together.** Finally, the Transformer looks at all the pieces together and gives a score for every piece in every position. A final step turns these scores into a clean one-to-one assignment, with each piece in exactly one spot. To keep the comparison fair, this solver is identical to the one in Heck et al., so any improvement comes from how we describe the pieces.

---

### Building the Dataset

We could not find a dataset with realistic jigsaw-shaped pieces, so we built our own from **ImageNet**, a large collection of everyday photos covering 1,000 kinds of objects.

- Each photo is resized and cropped to the same size.
- The photo is then cut into pieces with smooth, curved knobs and holes, made from a few joined curves.
- The cut pattern is random but repeatable: the same photo always gets the same cuts.
- Every piece is placed on a transparent background of the same size, so the model can tell the piece apart from empty space.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/puzzle_source.png" title="Source image" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/puzzle_pieces.png" title="Generated pieces" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Left: the original photo. Right: the same photo cut into jigsaw pieces.
</div>

---

### Experiments

We tested five setups. Each one changes a single thing, so we can see what makes the difference.

| Exp. | Shape info      | Texture info         | Solver      | Pieces placed correctly |
| ---- | --------------- | -------------------- | ----------- | :---------------------: |
| 1    | None (baseline) | Raw edge pixels      | Transformer |           53%           |
| 2    | Fourier         | Fixed filters        | Simple      |           32%           |
| 3    | Fourier         | Fixed filters        | Transformer |           60%           |
| 4    | Fourier         | Learnable network    | Simple      |           44%           |
| 5    | Fourier         | Learnable network    | Transformer |         **70%**         |

---

### What We Learned

**Shape matters, even when the model ignores it.** On plain square pieces, the original method places 47% of pieces correctly. On our curved pieces, the same model reaches 53%. The knobs and holes give it extra clues, even though it was never designed to use them.

**Using shape on purpose helps even more.** With shape descriptors and simple fixed filters, and no training of the descriptors at all, accuracy rises to 60%. That already beats the original method.

**Learning the texture adds a further boost.** Swapping the fixed filters for a learnable network lifts accuracy from 60% to **70%**. The network picks up small details, such as colour changes along an edge, that fixed filters miss.

**The Transformer is essential.** With a simple solver, accuracy drops by 26 to 28 points no matter how good the piece descriptions are. A puzzle is a global problem: a piece only makes sense in relation to all the others, and the Transformer is what lets the model see the whole picture.

---

### Results

Our full method, combining shape, learned texture and a Transformer, places **70% of pieces correctly**. That is **17 points better** than the original method on the same curved pieces.

There is still room to grow. Next steps we would like to try:

- Describe the shape of **each edge separately** instead of the whole outline at once.
- Train with **harder examples**, such as wrong edges that look very similar to the right one.
- Test on puzzles of **different sizes and shapes**.
- Try more **broken or irregular pieces** that do not follow the usual knob-and-hole pattern.
