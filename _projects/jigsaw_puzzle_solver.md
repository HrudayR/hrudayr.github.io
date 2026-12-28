---
layout: page
title: Automated Jigsaw Puzzle Solver
description:
img: assets/img/puzzle_pieces.png
importance: 4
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

This is not just a gap in one paper. Most research on automatic puzzle solving works with square pieces, because they are much easier to handle. **Very little work tackles real jigsaw pieces with uneven, curved edges**, even though those are the puzzles people actually solve. That is the gap we set out to explore.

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
    From outline to numbers: the four steps of turning a piece's shape into a shape description.
</div>

The figure shows the four steps, from left to right:

1. **Binary shape.** We start with a black-and-white mask of the piece: white is the piece, black is empty space. This is easy to make, but it changes completely if the piece moves or rotates, so it can't be compared directly.
2. **Boundary signal.** We trace the edge of the mask and record each point on the outline in order. The shape becomes a single loop of points, a "signal" that travels once around the piece.
3. **Shape reconstruction.** We break this signal into simple waves and keep only the 20 most important ones. Rebuilding the outline from just those 20 waves already gives a smooth, accurate copy of the piece, knobs and holes included. So 20 numbers are enough to capture the shape.
4. **Final descriptors.** We keep only the strength of each wave and scale them so the first one equals 1. This throws away where the piece is, which way it faces and how big it is. The result is a short list of numbers that **stays the same whether the piece is moved, rotated or resized**. This is the shape description the model uses.

**Describing texture.** Shape alone is not enough. Many pieces have very similar knobs and holes, so two pieces can look like a perfect fit by outline and still belong in completely different places. To tell them apart, we also look at what is _printed_ on the piece: its colours, edges and patterns. We tried two ways of capturing this.

- **Fixed filters (Gabor).** A Gabor filter is a small pattern detector that responds to stripes and edges at one angle and one size. We built a bank of these filters covering **8 angles and 4 sizes**, and ran a second, smaller bank on top of the first to pick up more complex patterns. Their responses are averaged over the piece and squeezed into a short list of numbers. Nothing here is trained: the filters are fixed by hand. This option is fast and simple, but it can only find the patterns we chose in advance.
- **A learnable network (CNN).** Instead of choosing the filters ourselves, we let a small convolutional neural network learn its own. It looks at the piece's colours **plus its transparency mask**, so it always knows exactly where the piece ends and the empty background begins. Over training, it works out which visual details are most useful for telling pieces apart.

In both cases, shape is handled separately by the Fourier descriptors. The texture part never has to work out the outline, so it can focus entirely on the image. This split of jobs is a key difference from Heck et al., where one network had to learn shape and texture together.

**Combining shape and texture.** For every piece, we put the shape numbers and the texture numbers side by side to form one longer list: **128 numbers for shape and 128 for texture**. (The figure above uses 20 shape numbers to show the idea. In the model we keep 128 to hold on to finer detail.) This combined list is the piece's "fingerprint". Everything the solver knows about a piece comes from this fingerprint.

**Teaching the network what "fits" means.** The learnable network needs a goal to train towards. During training, it is shown **three edges at a time**:

- an **anchor**: the edge we start from,
- a **match**: the edge that truly connects to it in the original image,
- a **mismatch**: an edge from somewhere else that does not belong next to it.

The network turns each edge into a fingerprint and is rewarded when the anchor's fingerprint is **closer to the match than to the mismatch**, by at least a set safety gap. If the wrong edge ends up closer, or only barely further away, the network is corrected. Over many thousands of these trios, edges that fit together end up near each other, and edges that don't are pushed apart. After training, the network is frozen and used only to produce fingerprints. With the fixed Gabor filters there is nothing to train at this stage, so only the solver learns.

**Putting the puzzle together.** All 20 fingerprints of a puzzle are handed to the solver in a random order. The solver has to work out where each piece belongs in the original image.

1. **Looking at everything at once.** The solver is a Transformer, the same kind of model behind modern language tools. Its key ability, called _attention_, lets every piece "look at" every other piece and ask: how well do we fit together? We deliberately give it no information about the order the pieces arrived in, because in a real puzzle that order is meaningless.
2. **Scoring every option.** After several rounds of this comparison (6 layers), the solver gives a score for every piece in every possible position. For a 20-piece puzzle, that is a 20 × 20 grid of scores.
3. **Making a fair assignment.** Raw scores can contradict each other. For example, two pieces might both claim the same spot. A balancing step called **Sinkhorn normalisation** fixes this by repeatedly adjusting the grid (20 times) until every row and every column adds up to one. In plain terms, no position is claimed twice and no piece is left out. At the end, the most likely one-to-one match is picked, so each piece lands in exactly one spot.

Every step in this process can be trained, so the solver learns directly from whether it put the pieces in the right place. To keep the comparison fair, we used the same solver design as Heck et al. Any improvement in the results therefore comes from how we describe the pieces, not from a stronger solver.

We also tested a much simpler solver: a small standard network that looks at the whole list of fingerprints in one go, without attention. Comparing the two shows how much of the work the Transformer is really doing.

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

**How we tested.** Every puzzle in our dataset has **20 pieces**. For each puzzle, the pieces are shuffled into a random order and handed to the model, which has to say where each one belongs. We trained on 80% of the puzzles and kept the other 20% aside. The model never saw those during training, so the scores below show how well it handles puzzles it has never seen before.

**How we scored it.** The score is the share of pieces put back in exactly the right spot. If the model places 14 of the 20 pieces correctly, it scores 70% on that puzzle. The numbers in the table are averages over all the test puzzles. For comparison, guessing at random would place only about 1 piece in 20 (5%) correctly.

**What the table columns mean.** Each setup combines three building blocks. To see what each block contributes, we changed one at a time:

- **Shape info:** how the outline of each piece is described.
  - _None:_ the original method from Heck et al. does not describe shape at all. It treats every piece as if it were a square.
  - _Fourier:_ our shape description, explained above. It is the same list of numbers whichever way the piece is turned.
- **Texture info:** how the picture on each piece is described.
  - _Raw edge pixels:_ the original method cuts a thin strip of pixels along each of the four sides and feeds them to its own network.
  - _Fixed filters:_ our hand-built bank of Gabor pattern detectors. Nothing is learned.
  - _Learnable network:_ our small CNN, which learns for itself which visual details matter, trained with triplet loss.
- **Solver:** the part that takes the piece descriptions and decides where each piece goes.
  - _Simple:_ a small standard network that looks at all the descriptions in one go, but cannot compare pieces with each other directly.
  - _Transformer:_ the solver from Heck et al., which uses attention to compare every piece with every other piece before deciding.

| Exp. | Shape info      | Texture info      | Solver      | Pieces placed correctly |
| ---- | --------------- | ----------------- | ----------- | :---------------------: |
| 1    | None (baseline) | Raw edge pixels   | Transformer |           53%           |
| 2    | Fourier         | Fixed filters     | Simple      |           32%           |
| 3    | Fourier         | Fixed filters     | Transformer |           60%           |
| 4    | Fourier         | Learnable network | Simple      |           44%           |
| 5    | Fourier         | Learnable network | Transformer |         **70%**         |

**What each experiment tests.**

1. **The baseline.** We take the original Heck et al. method as it is and run it on our curved pieces. This is the score to beat. As a reference, the same method places 47% of pieces correctly on plain square pieces.
2. **Our shape and fixed texture, simple solver.** Does our piece description work on its own, without a powerful solver to help it?
3. **Our shape and fixed texture, Transformer.** The same description as experiment 2, now with the Transformer. Comparing 2 and 3 shows how much the solver matters.
4. **Our shape and learned texture, simple solver.** We swap the fixed filters for the learnable network. Comparing 2 and 4 shows whether learning the texture beats hand-built filters.
5. **Our full method.** Our shape, learned texture and the Transformer, all together. Comparing 1 and 5 shows how much our approach improves on the original.

---

### What We Inferred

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
