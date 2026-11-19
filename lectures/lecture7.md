---
theme: neversink
layout: cover
colorSchema: light
routerMode: hash
transition: slide-left
title: Speech (DSAI 456)
author: Mohamed Ghalwash
year: Fall 2026-2027
venue: Zewail City
class: 'text-center'
mdc: true
lecture: 7 - CTC
slide:
  disableSlideNumbers: true
  slide_info: false
---

# Speech Recognition <br> (DSAI 456)
## Lecture 7: Connectionist Temporal Classification (CTC)

**Prof. Mohamed Ghalwash**
<Email v="mghalwash@zewailcity.edu.eg" />
_Zewail City University_

:: note ::

Lecture 7, Monday 16 November 2026.

---
layout: top-title
color: sky-light
align: lt
title: Today
---

:: title ::

# Agenda

:: content ::

**Objectives**: by the end of this lecture you should be able to collapse a CTC alignment, compute ${P(y \mid X)}$ by listing the alignments and with the forward recursion, explain how CTC relates to the GMM-HMM, and decode with greedy search and a language model.

- **Part 1, Alignments**: why merging repeats is not enough, the blank ε, the collapse rule
- **Part 2, The Loss**: summing over alignments, CTC as an HMM, the forward recursion
- **Part 3, Decoding**: greedy, best path vs. best transcript, a language model, and what CTC cannot do

<AdmonitionType type='important'>
Keep a calculator ready. Every part has a tab in <a href="./ctc.html" target="_blank"><strong>CTC Lab</strong></a>, which we use live; it is in the course repository (lectures/public/ctc.html), so you can open it in your browser after class.
</AdmonitionType>

---
layout: top-title
color: light
align: lt
title: Recap
---

:: title ::

# Recap: Where Did the Alignment Come From?

:: content ::

<v-switch>
<template #0>

<img src="./images/lec7_gmm_hmm.png" class="w-full" style="max-height: 230px; object-fit: contain;" />

<div class="text-sm">

Lectures 4–6 in one line: $\;P(X \mid \text{word}) = \sum_Q \prod_{t} a_{q_{t-1}q_t}\, b_{q_t}(x_t)$, with $a_{q_0 q_1} = \pi_{q_1}$.

- The **HMM** gives the order and the duration of the sounds ($\pi$, $A$). A **GMM** per state scores one frame ($b_j$).
- **Forward** sums over every alignment $Q$. **Viterbi** finds the best one: forced alignment.

</div>

</template>
<template #1>

<img src="./images/lec7_pipeline.png" class="w-full" style="max-height: 190px; object-fit: contain;" />

<div class="text-sm">

- The **hybrid** replaces the GMMs with one network. A network is a **frame classifier**: it needs the right state for every frame, so a GMM-HMM and a lexicon come first, just to make the labels.
- **CTC** trains the network on (audio, transcript) pairs and sums over the alignments **itself**. Today: how.

</div>

</template>
</v-switch>

---
layout: section
title: Alignments
---

# Part 1

## Alignments

Why merging repeats is not enough, the blank ε, the collapse rule

---
layout: top-title
color: amber-light
align: lt
title: Activity - read the word
---

:: title ::

# Activity 1: Read the Word Off the Frames (4 min)

:: content ::

Give **every 10 ms frame one letter**, then read the word by merging repeats. The speaker said *salaam* after a short silence:

<img src="./images/lec7_silence.png" class="w-full" style="max-height: 150px; object-fit: contain;" />

<div class="text-sm">

<ul>
<li> Which letter should go on the three <strong>?</strong> frames? <span v-click="1" class="text-sky-600 font-bold">None: s, a, l and m are all wrong for silence, yet every frame needs a symbol.</span></li>
<li> Merge the neighbours that repeat. Which word do you get? <span v-click="1" class="text-sky-600 font-bold">salam</span></li>
<li>Can <strong>any</strong> choice of one letter per frame give <em>salaam</em> after merging? <span v-click="1" class="text-sky-600 font-bold">No. Merging never produces a double letter, so the two a's always become one.</span></li>
</ul>

</div>

<v-click at="2">

<AdmonitionType type='important'>
Two problems, one fix: a symbol that means <strong>"no letter at this frame"</strong>. It fills the silence, and it can sit between the two a's.
</AdmonitionType>

</v-click>

<!--
This is the naive alignment of Hannun (2017): one output per frame, then merge repeats. It fails for exactly these two reasons (Distill's English example: h h e l l l o gives helo, not hello).
If a student points out that سلام has no double letter in Arabic script: true, the double a is in the Latin spelling we use for the outputs. Arabic has double letters too, e.g. the two lams of اللغة.
-->

---
layout: top-title
color: light
align: lt
title: Blank and collapse
---

:: title ::

# The Blank ε and the Collapse Rule $\mathcal{B}$

:: content ::

An **alignment** $\pi$ has one symbol per frame, and one extra symbol is allowed: the **blank ε**, "no new letter here". The collapse $\mathcal{B}$ reads the transcript off an alignment in two steps, **in this order**:

<img src="./images/lec7_collapse.png" class="w-full" style="max-height: 165px; object-fit: contain;" />

<div class="text-sm">

<v-clicks>

- Merge repeats then remove ε. The order matters: a ε a → **aa**, so the ε keeps the double letter of *salaam*.
- ε is not a sound: it has no GMM and no lexicon entry. It covers silence and the gaps between letters, inside a word too.
- Paint your own alignment in <a href="./ctc.html#collapse" target="_blank"><strong>CTC Lab: Collapse</strong></a> and watch it collapse.

</v-clicks>

</div>

---
layout: top-title
color: light
align: lt
title: Where the scores come from
---

:: title ::

# Where the Scores Come From

:: content ::

<img src="./images/lec7_rnn.png" class="w-full" style="max-height: 255px; object-fit: contain;" />

<div class="text-sm">

- An **RNN** reads the audio $X$ one frame at a time. At every frame $t$ it outputs a **softmax** $p_t(k)$ over the letters and ε: one column in the drawing.
- It is trained with the **transcript only**, never with a label per frame. How: Part 2.

</div>

<div class="text-xs mt-2 opacity-80">

Note: today the RNN is usually a Transformer or a Conformer (next lecture). CTC does not care: any network that outputs one column per frame works.

</div>

<!--
The columns in the drawing are made up for illustration (most of the mass on the frame's symbol). A trained CTC model is peakier: see the Greedy slide.
-->

---
layout: top-title
color: amber-light
align: lt
title: Activity - collapse
---

:: title ::

# Activity 2: Collapse These Paths (4 min)

:: content ::

**Stand up** when your answer is ready. Then one person reads it out.

<div class="text-sm">

<ol>
<li v-click="1">s s a ε <span v-click="2" class="font-bold text-sky-600">→ sa</span></li>
<li v-click="3">a ε a <span v-click="4" class="font-bold text-sky-600">→ aa</span></li>
<li v-click="5">ε s ε a l ε a a m ε <span v-click="6" class="font-bold text-red-500">→ salam: there is no ε between the two a's after l, so they merge</span></li>
<li v-click="7">Write a 10-frame alignment of <strong>salaam</strong> that starts with two silent frames. <span v-click="8" class="font-bold text-green-600">One answer: ε ε s a l a ε a m m</span></li>
<li v-click="9">What is the <strong>shortest</strong> alignment of <strong>salaam</strong>? <span v-click="10" class="font-bold text-green-600">s a l a ε a m: 7 frames</span></li>
</ol>

</div>

<v-click at="11">

<AdmonitionType type='important'>
A transcript of <i>U</i> letters with <i>R</i> double letters needs <strong><i>T</i> ≥ <i>U</i> + <i>R</i></strong> frames: <i>salaam</i> needs 6 + 1 = 7. With one output every 40 ms (next lecture), that is 280 ms of audio. If the audio is shorter, no alignment fits and <i>P</i>(<i>y</i> | <i>X</i>) = 0.
</AdmonitionType>

</v-click>

<!--
Item 3 is the trap: students who remove ε first get salaam.
When no alignment fits, PyTorch's CTCLoss returns an infinite loss; zero_infinity=True sets it to zero. It happens with too much subsampling, or with a clip whose transcript is wrong.
-->

---
layout: section
title: The loss
---

# Part 2

## The Loss

Summing over alignments, CTC as an HMM, the forward recursion

---
layout: top-title
color: amber-light
align: lt
title: Activity - score every path
---

:: title ::

# Activity 3: Score Every Path of *sa* (8 min)

:: content ::

<v-switch>
<template #0>

<div class="grid grid-cols-[2fr_3fr] gap-6 items-start">
<img src="./images/lec7_outputs.png" class="w-full" style="height: 220px; object-fit: contain;" />
<div class="text-sm">

The network has scored 3 frames over the symbols ε, s, a: one column of $p_t(k)$ per frame. In pairs:

1. **Predict** how many 3-frame alignments collapse to **sa**. Then list them.
2. Score each one: multiply its three numbers.
3. Add up the scores: that is $P(\text{sa} \mid X)$.
4. **Greedy**: take the best symbol in each frame. Which alignment is that?

</div>
</div>

</template>
<template #1>

<div class="grid grid-cols-[3fr_2fr] gap-6 items-start">
<div class="text-sm">

| Path | $p_1 \cdot p_2 \cdot p_3$ | score |
|---|---|---|
| s s a | $0.7 \cdot 0.2 \cdot 0.7$ | 0.098 |
| s a a | $0.7 \cdot 0.3 \cdot 0.7$ | 0.147 |
| s a ε | $0.7 \cdot 0.3 \cdot 0.2$ | 0.042 |
| s ε a | $0.7 \cdot 0.5 \cdot 0.7$ | **0.245** |
| ε s a | $0.2 \cdot 0.2 \cdot 0.7$ | 0.028 |
| **sum** | | **0.56** |

</div>
<div class="text-sm">

**Five** paths. The usual misses are s a ε (a path may end in ε) and ε s a (it may start in ε).

**Greedy** gives s ε a, the best single path. It carries $0.245 / 0.56 = 44\%$ of the total: the sum vs. max of Lecture 5 again.

</div>
</div>

</template>
<template #2>

<img src="./images/lec7_five_paths.png" class="w-full" style="max-height: 165px; object-fit: contain;" />

<div class="text-sm">

You computed the **CTC probability**: a sum over every alignment that collapses to $y$, each scored by a product of one number per frame. Training minimizes the **CTC loss**:

</div>

$$P(y \mid X) = \sum_{\pi:\ \mathcal{B}(\pi) = y}\ \prod_{t=1}^{T} p_t(\pi_t) \qquad\qquad -\log P(\text{sa} \mid X) = -\log 0.56 = 0.58$$

<div class="text-sm">

No frame labels: the model may put the letters wherever they fit best. But real audio has far too many alignments to list (Lecture 4, Activity 3). The grid above is the way out.

</div>

</template>
</v-switch>

<!--
1 minute for the prediction (poll: 3, 5, 6 or 9?), then 6 minutes in pairs. If a pair finds four paths, ask which end they did not try: starting in ε, or ending in ε.
-->

---
layout: top-title-two-cols
color: light
columns: is-5
align: l-lt-ct
title: CTC is an HMM
---

:: title ::

# CTC Is an HMM, Built from the Transcript

:: left ::

<div class="text-sm">

<v-clicks>

- **States**: the transcript with an ε before, between and after the letters, ε s ε a ε: $2U + 1$ states.
- **Arrows**: stay, move on, or **skip** the ε between two **different** letters. All weigh 1, so there is nothing to learn.
- **Start** in the first ε or the first letter; **end** in the last letter or the last ε.
- **Unrolled** over the frames, the HMM becomes a **lattice**, like the trellis of Lecture 4. Every alignment is one walk from a start node to an end node.

</v-clicks>

</div>

:: right ::

<img src="./images/lec7_ctc_graph.png" class="w-full" style="max-height: 125px; object-fit: contain;" />

<img src="./images/lec7_lattice.png" class="w-full mt-4" style="max-height: 215px; object-fit: contain;" />

---
layout: top-title
color: light
align: lt
title: Forward recursion
---

:: title ::

# The Forward Recursion on the Lattice

:: content ::

<div class="text-sm">

Number the rows $j = 1, \dots, 2U+1$ and call their symbols $z_j$ (here ε s ε a ε). $\;\alpha_t(j)$ is the total score of all partial paths over frames $1, \dots, t$ that end in row $j$. Each cell **adds** the cells that point into it, then **multiplies** by its own score $p_t(z_j)$:

</div>

<img src="./images/lec7_cases.png" class="w-full" style="max-height: 140px; object-fit: contain;" />

<div class="text-sm">

| | |
|---|---|
| **Case 1** | $\alpha_t(j) = \big[\alpha_{t-1}(j) + \alpha_{t-1}(j-1)\big]\; p_t(z_j)\quad$ if $z_j$ is ε, or $z_j = z_{j-2}$ |
| **Case 2** | $\alpha_t(j) = \big[\alpha_{t-1}(j) + \alpha_{t-1}(j-1) + \alpha_{t-1}(j-2)\big]\; p_t(z_j)\quad$ otherwise |
| **Start** | $\alpha_1(1) = p_1(\varepsilon)$, $\;\alpha_1(2) = p_1(z_2)$, all other rows 0. Rows above row 1 count as 0. |
| **End** | $P(y \mid X) = \alpha_T(2U{+}1) + \alpha_T(2U)$: the last ε or the last letter |

</div>

<!--
This is the forward algorithm of Lecture 4 with every a_ij equal to 1 or 0, and with the emission b_j(x_t) replaced by the network's score p_t(z_j). There are two start rows and two end rows because the first and the last ε are optional. Cost: (2U + 1) T cells with at most 3 terms each, so O(UT).
-->

---
layout: top-title
color: amber-light
align: lt
title: Practice - fill the lattice
---

:: title ::

# Practice 1: Fill the Lattice (12 min)

:: content ::

<div class="text-sm">

$p_1 = (0.2, 0.7, 0.1)$, $\;p_2 = (0.5, 0.2, 0.3)$, $\;p_3 = (0.2, 0.1, 0.7)$ for (ε, s, a), as in Activity 3.

</div>

<v-switch>
<template #0>

<div class="grid grid-cols-[2fr_3fr] gap-6 items-start">
<img src="./images/lec7_trellis_0.png" class="w-full" style="height: 270px; object-fit: contain;" />
<div class="text-sm">

Fill the 15 cells, one column at a time. For each cell, write the **equation first**, then the numbers.

The rows are $\varepsilon_1$, s, $\varepsilon_2$, a, $\varepsilon_3$. Only row a has a skip (Case 2: a ≠ s). Row $\varepsilon_1$ has nothing above it, so its only arrow is "stay".

**Check**: the end must equal Activity 3.

</div>
</div>

</template>
<template #1>

<div class="grid grid-cols-[2fr_3fr] gap-6 items-start">
<img src="./images/lec7_trellis_1.png" class="w-full" style="height: 270px; object-fit: contain;" />
<div class="text-sm">

**$t = 1$**: only the two start rows.

| Cell | Equation | Numbers |
|---|---|---|
| $\alpha_1(\varepsilon_1)$ | $p_1(\varepsilon)$ | 0.2 |
| $\alpha_1(\text{s})$ | $p_1(\text{s})$ | 0.7 |
| $\alpha_1(\varepsilon_2), \alpha_1(\text{a}), \alpha_1(\varepsilon_3)$ | cannot start here | 0 |

</div>
</div>

</template>
<template #2>

<div class="grid grid-cols-[2fr_3fr] gap-6 items-start">
<img src="./images/lec7_trellis_2.png" class="w-full" style="height: 270px; object-fit: contain;" />
<div class="text-xs">

**$t = 2$**:

| Cell | Equation | Numbers |
|---|---|---|
| $\alpha_2(\varepsilon_1)$ | $\alpha_1(\varepsilon_1)\; p_2(\varepsilon)$ | $0.2 \cdot 0.5 = 0.1$ |
| $\alpha_2(\text{s})$ | $[\alpha_1(\text{s}) + \alpha_1(\varepsilon_1)]\; p_2(\text{s})$ | $(0.7 + 0.2) \cdot 0.2 = 0.18$ |
| $\alpha_2(\varepsilon_2)$ | $[\alpha_1(\varepsilon_2) + \alpha_1(\text{s})]\; p_2(\varepsilon)$ | $(0 + 0.7) \cdot 0.5 = 0.35$ |
| $\alpha_2(\text{a})$ | $[\alpha_1(\text{a}) + \alpha_1(\varepsilon_2) + \alpha_1(\text{s})]\; p_2(\text{a})$ | $(0 + 0 + \mathbf{0.7}) \cdot 0.3 = 0.21$ |
| $\alpha_2(\varepsilon_3)$ | $[\alpha_1(\varepsilon_3) + \alpha_1(\text{a})]\; p_2(\varepsilon)$ | $(0 + 0) \cdot 0.5 = 0$ |

The 0.7 in $\alpha_2(\text{a})$ arrives through the **skip** from s.

</div>
</div>

</template>
<template #3>

<div class="grid grid-cols-[2fr_3fr] gap-6 items-start">
<img src="./images/lec7_trellis_3.png" class="w-full" style="height: 270px; object-fit: contain;" />
<div class="text-xs">

**$t = 3$**:

| Cell | Equation | Numbers |
|---|---|---|
| $\alpha_3(\varepsilon_1)$ | $\alpha_2(\varepsilon_1)\; p_3(\varepsilon)$ | $0.1 \cdot 0.2 = 0.02$ |
| $\alpha_3(\text{s})$ | $[\alpha_2(\text{s}) + \alpha_2(\varepsilon_1)]\; p_3(\text{s})$ | $(0.18 + 0.1) \cdot 0.1 = 0.028$ |
| $\alpha_3(\varepsilon_2)$ | $[\alpha_2(\varepsilon_2) + \alpha_2(\text{s})]\; p_3(\varepsilon)$ | $(0.35 + 0.18) \cdot 0.2 = 0.106$ |
| $\alpha_3(\text{a})$ | $[\alpha_2(\text{a}) + \alpha_2(\varepsilon_2) + \alpha_2(\text{s})]\; p_3(\text{a})$ | $(0.21 + 0.35 + 0.18) \cdot 0.7 = 0.518$ |
| $\alpha_3(\varepsilon_3)$ | $[\alpha_2(\varepsilon_3) + \alpha_2(\text{a})]\; p_3(\varepsilon)$ | $(0 + 0.21) \cdot 0.2 = 0.042$ |

**End**: $\alpha_3(\text{a}) + \alpha_3(\varepsilon_3) = 0.518 + 0.042 = \mathbf{0.56}$, the same as the five paths. The top three cells hold paths that can no longer finish in time. Click any cell in <a href="./ctc.html#lattice" target="_blank"><strong>CTC Lab: Lattice</strong></a> to see its equation.

</div>
</div>

</template>
<template #4>

<div class="text-sm">

**Now the transcript is aa**, with the same three frames.

**a.** Write the rows. Which skip disappears? &nbsp; **b.** Which paths are left? &nbsp; **c.** What is $P(\text{aa} \mid X)$?

</div>

</template>
<template #5>

<div class="grid grid-cols-[3fr_2fr] gap-6 items-start">
<div class="text-sm">

**a.** ε a ε a ε. The skip a → a is **forbidden** (Case 1): it would turn *aa* into *a*.

**b.** $T = 3 = U + R$, so there is no spare frame: only **a ε a**.

**c.** $p_1(\text{a})\, p_2(\varepsilon)\, p_3(\text{a}) = 0.1 \cdot 0.5 \cdot 0.7 = \mathbf{0.035}$, far below the 0.56 of *sa*. Frame 1 sounds like s, so *aa* is a poor fit, as it should be.

</div>
<img src="./images/lec7_lattice_aa.png" class="w-full" style="max-height: 280px; object-fit: contain;" />
</div>

</template>
</v-switch>

<!--
Reveal one column at a time and ask a pair to read its numbers before clicking. The most frequent slip is forgetting the skip into alpha_2(a), which gives 0 instead of 0.21. The second is adding alpha_3 over all rows at the end instead of only the last two.
-->

---
layout: top-title
color: light
align: lt
title: Training
---

:: title ::

# How the RNN Is Trained

:: content ::

<img src="./images/lec7_train_step.png" class="w-full" style="max-height: 225px; object-fit: contain;" />

<div class="text-sm">

<v-clicks>

1. The **RNN** reads the audio $X$ and outputs the scores $p_t(k)$, one column per frame.
2. **CTC** takes the scores and the transcript, and adds up every alignment with the forward recursion. It has **no weights**.
3. The **loss** is $-\log P(y \mid X)$: here $-\log 0.56 = 0.58$.
4. **Backpropagation** updates the RNN's weights. Repeat with the next (audio, transcript) pair.

</v-clicks>

</div>

<v-click>

<div class="text-sm">

Only the RNN learns. CTC is just the loss, like cross-entropy for a classifier, but without a label per frame: **end-to-end**.

</div>

</v-click>

---
layout: top-title
color: light
align: lt
title: GMM-HMM vs CTC
---

:: title ::

# The GMM-HMM and CTC, Side by Side

:: content ::

<div class="text-sm">

| | **GMM-HMM** (Lectures 4–6) | **CTC** (today) |
|---|---|---|
| States | the phones of the word, from a lexicon | ε and the letters of the transcript: $2U + 1$ |
| Transitions | learned probabilities $a_{ij}$ | allowed or not: every allowed arrow weighs 1 |
| Frame score | GMM $b_j(x_t) = p(x_t \mid j)$, from one frame | network $p_t(k)$, a softmax that can see the whole utterance |
| Sum over alignments | forward algorithm | the **same** forward algorithm |
| Trained to | maximize $\log P(X \mid \text{word})$, no frame labels | minimize $-\log P(y \mid X)$, no frame labels |

</div>

<div class="text-sm">

<v-clicks>

- The GMM-HMM is **generative**: how likely is this audio, given the word? CTC is **discriminative**: how likely is this transcript, given the audio?

</v-clicks>

</div>

---
layout: section
title: Decoding
---

# Part 3

## Decoding

Greedy, best path vs. best transcript, a language model, and what CTC cannot do

---
layout: top-title
color: light
align: lt
title: Greedy
---

:: title ::

# Greedy Decoding

:: content ::

Take the **most probable symbol in every frame** of the network's output $p_t(k)$, then collapse:

$$\hat{y} = \mathcal{B}\big(\arg\max_k p_1(k),\ \dots,\ \arg\max_k p_T(k)\big)$$

<img src="./images/lec7_peaky.png" class="w-full" style="max-height: 215px; object-fit: contain;" />

<div class="text-sm">

<v-clicks>

- A trained CTC model is **peaky**: ε wins almost every frame, with one short spike per letter. Note the ε between the two a's. Greedy reads *salaam* straight off the bottom row.
- But greedy finds the most probable **path**, and we want the most probable **transcript**, which is a **sum** over paths. Do the two always agree?

</v-clicks>

</div>

<!--
The figure is illustrative, drawn from the typical shape; it is not a real model output. In the lab, students can plot a real one from the logits of facebook/wav2vec2-base-960h.
-->

---
layout: top-title
color: amber-light
align: lt
title: Activity - best path or total
---

:: title ::

# Activity 4: Best Path or Total? (4 min)

:: content ::

<div class="text-sm">

Two frames, two symbols (ε and a), and the scores $p_1 = p_2 = (0.6,\ 0.4)$ for (ε, a).

**Poll**: what does greedy decoding output? Then list all four paths, collapse them, and add up the score of each transcript.

</div>

<v-click>

<img src="./images/lec7_best_vs_total.png" class="w-full" style="max-height: 185px; object-fit: contain;" />

<div class="text-sm">

Greedy picks ε ε, the **empty** transcript, with 0.36. But **"a"** has three paths and a total of **0.64**. The best path and the best transcript disagree. Real decoders therefore search over transcripts and add up their paths (prefix beam search, see Hannun 2017).

</div>

</v-click>

---
layout: top-title
color: light
align: lt
title: Shallow fusion
---

:: title ::

# Adding a Language Model

:: content ::

Given the audio, CTC picks each frame's symbol independently of the other frames' symbols, so it has no built-in model of **spelling** or of **which words follow which**. Add a language model (LM), trained on **text only**, at decoding time:

$$\text{score}(y) = \log P_\text{CTC}(y \mid X) \;+\; \lambda \log P_\text{LM}(y) \;+\; \beta\, |y|$$

---
layout: top-title
color: light
align: lt
title: Limits
---

:: title ::

# What CTC Assumes

:: content ::

<div class="text-sm">

| Assumption | What it means | Consequence |
|---|---|---|
| **Conditional independence** | given $X$, each frame's symbol ignores the symbols chosen at the other frames | no LM inside. For "triple A", output A first and "AA" should follow; output t first and "riple A" should follow. CTC cannot make the rest depend on that choice |
| **Monotonic** | the letters come out in the order of the audio | fine for ASR, wrong for translation |
| **Many-to-one** | each frame gives at most one letter | $T \ge U + R$: it limits how much the encoder can shrink the audio |

</div>

<v-click>

<div class="text-sm">

**Next lecture**: the **RNN-T** keeps the blank and the sum over alignments, and adds a **prediction network** that sees the previous letters, so the independence assumption goes away.

</div>

</v-click>

---
layout: top-title
color: amber-light
align: lt
title: Practice - true or false
---

:: title ::

# Practice 2: True or False? (4 min)

:: content ::

**Stand up for True. Stay seated for False.**

<div class="text-sm">

<ol>
<li v-click="1">The CTC lattice for <em>salaam</em> has 13 rows. <span v-click="2" class="font-bold text-green-600">True: 2U + 1 = 2 · 6 + 1.</span></li>
<li v-click="3">CTC learns transition probabilities, like the a<sub>ij</sub> of an HMM. <span v-click="4" class="font-bold text-red-500">False: every allowed arrow weighs 1.</span></li>
<li v-click="5">To collapse, remove the blanks first, then merge repeats. <span v-click="6" class="font-bold text-red-500">False: merge first, or a ε a would become a.</span></li>
<li v-click="7">The ε between two letters can always be skipped. <span v-click="8" class="font-bold text-red-500">False: not between two equal letters (Case 1).</span></li>
<li v-click="9">Greedy decoding returns the most probable transcript. <span v-click="10" class="font-bold text-red-500">False: the most probable path (Activity 4).</span></li>
<li v-click="11">CTC needs frame labels from a forced alignment. <span v-click="12" class="font-bold text-red-500">False: that is the hybrid. CTC needs only (audio, transcript).</span></li>
<li v-click="13">A trained CTC model outputs ε on most frames. <span v-click="14" class="font-bold text-green-600">True: it is peaky.</span></li>
</ol>

</div>

---
layout: top-title
color: light
align: lt
title: Summary
---

:: title ::

# What to Take Away

:: content ::

<div class="text-sm">

- **Alignment**: one symbol per frame, with a **blank** ε. The **collapse** merges repeats, then removes ε. A double letter needs ε between its copies, so $T \ge U + R$.
- **Loss**: $P(y \mid X)$ adds up the scores of every alignment that collapses to $y$. Training minimizes $-\log P(y \mid X)$, with no frame labels.
- **CTC is an HMM** built from the transcript: states ε s ε a ε, every arrow weighs 1. The **forward recursion** fills its lattice with two cases, in $O(UT)$.
- **Decoding**: greedy finds the best path, which is not always the best transcript; **shallow fusion** adds a text-only LM.

</div>

<AdmonitionType type='important'>
Reading: Graves et al. (2006), <em>Connectionist Temporal Classification</em>, Sections 3 and 4, and Hannun (2017), <em>Sequence Modeling with CTC</em>. Be ready to explain in your own words why the blank is needed.
</AdmonitionType>

---
layout: section
title: Questions
class: text-center
---

# Learn More

[Course Homepage](https://github.com/m-fakhry/DSAI-456-Speech) · <a href="./ctc.html" target="_blank">CTC Lab</a> · [Graves et al. (2006): Connectionist Temporal Classification](https://www.cs.toronto.edu/~graves/icml_2006.pdf) · [Hannun (2017): Sequence Modeling with CTC](https://distill.pub/2017/ctc/) · [PyTorch: CTCLoss](https://docs.pytorch.org/docs/stable/generated/torch.nn.CTCLoss.html) · [Rabiner (1989): A Tutorial on Hidden Markov Models](https://ieeexplore.ieee.org/document/18626) · [HuggingFace Audio Course: CTC architectures](https://huggingface.co/learn/audio-course/chapter3/ctc)
