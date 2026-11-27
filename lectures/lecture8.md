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
lecture: 8 - Encoders and the Conformer
slide:
  disableSlideNumbers: true
  slide_info: false
---

# Speech Recognition <br> (DSAI 456)
## Lecture 8: Encoders and the Conformer

**Prof. Mohamed Ghalwash**
<Email v="mghalwash@zewailcity.edu.eg" />
_Zewail City University_

:: note ::

Lecture 8, Monday 23 November 2026.

---
layout: top-title
color: sky-light
align: lt
title: Today
---

:: title ::

# Agenda

:: content ::

**Objectives**: by the end of this lecture you should be able to say how far a model may subsample before the CTC loss breaks, and compare a CNN, a BiLSTM and self-attention by what each one sees and what it costs. You should also be able to explain why a Conformer block holds both a convolution module and an attention module, and say what the prediction network of an RNN-T adds.

- **Part 1, The Job**: two time scales, the frame rate, subsampling, and $T \ge U + R$
- **Part 2, Three Ways to See Context**: CNN, BiLSTM, self-attention, and what each one costs
- **Part 3, The Conformer**: the block, the convolution module, relative positions, the ablation
- **Part 4, Causality and the Transducer**: masks, chunks, delay, the RNN-T

<AdmonitionType type='important'>
The CTC loss does not care which network makes the columns. Your word error rate does. Every checkpoint you fine-tune for the project milestone is a choice about this network.
</AdmonitionType>

---
layout: top-title
color: light
align: lt
title: Recap
---

:: title ::

# Recap: Who Makes the Columns?

:: content ::

<img src="./images/lec8_recap.png" class="w-full" style="max-height: 265px; object-fit: contain;" />

<div class="text-sm">

- In Lecture 7 the network was a box with one rule, i.e. one softmax column per frame. The loss added up the alignments and the decoder read a transcript off the columns.
- The alignment above is the **shortest one** for *salaam*: 7 frames for 6 letters. One blank, and it sits between the two a's. Take it away and the two a's merge into one.
- Today we open the box.

</div>

---
layout: section
title: The job
---

# Part 1

## The Job

Two time scales, the frame rate, subsampling, and $T \ge U + R$

---
layout: top-title
color: light
align: lt
title: Two time scales
---

:: title ::

# Two Demands on One Encoder

:: content ::

<img src="./images/lec8_two_scales.png" class="w-full" style="max-height: 200px; object-fit: contain;" />

<div class="text-sm">

<v-clicks>

- **Short.** Which sound it is gets settled in about 25 ms, by the burst and the way the formants move after it. At that scale a /b/ and a /d/ part company.
- **Long.** Who is speaking, how fast, which dialect, and the sounds either side. Seconds, not milliseconds.
- **Every output column has to carry both.** A short window misses the second kind. Reading the whole utterance costs compute, delay, or both.

</v-clicks>

</div>

<!--
Ask for Arabic examples of the long scale: emphatic consonants colour the whole syllable, and the same letter is pronounced differently in Cairo and in Tunis. Both scales are real, so an architecture that serves one and not the other loses accuracy somewhere.
-->

---
layout: top-title
color: light
align: lt
title: The frame rate
---

:: title ::

# A Hundred Columns for Six Letters

:: content ::

<img src="./images/lec8_frame_rate.png" class="w-full" style="max-height: 195px; object-fit: contain;" />

<div class="text-sm">

- Lecture 3 gave you one log-mel column every 10 ms. *Salaam* takes about a second, so **100 columns for 6 letters**.
- A ten-second sentence is **1000 columns**. Self-attention compares every frame with every frame, so that is a million pairs in every layer and every head.

</div>

---
layout: top-title
color: light
align: lt
title: Subsampling
---

:: title ::

# Subsampling: Fewer, Wider Frames

:: content ::

<img src="./images/lec8_subsample.png" class="w-full" style="max-height: 245px; object-fit: contain;" />

<div class="text-sm">

Strided convolutions sit before the encoder stack. They make the frames fewer and wider. Every layer after them is cheaper.

</div>

<div class="text-xs" style="opacity: 0.55">Gulati et al. (2020); Rekesh et al. (2023)</div>

<!--
Conformer uses two stride-2 convolutions, which is 4x, so 40 ms a frame (Gulati et al. 2020). Fast Conformer uses three depthwise separable layers, which is 8x, so 80 ms a frame, and is 2.8x faster at inference (Rekesh et al. 2023, Tables 1 and 2).
-->

---
layout: top-title
color: light
align: lt
title: The constraint returns
---

:: title ::

# The Constraint from Lecture 7

:: content ::

<div class="text-sm">

A CTC alignment gives **one symbol per frame**. A transcript of $U$ letters with $R$ double letters needs

</div>

$$T \ge U + R$$

<div class="text-sm">

<v-clicks>

- Subsampling cuts $T$. The transcript does not change. Cut too far and **no alignment fits**, so $P(y \mid X) = 0$ and the loss is infinite.
- PyTorch reports this as an `inf` or a `nan` on the first batch. Your code is not broken.
- Two fixes: **less subsampling**, or **shorter transcripts**.
- A **subword token** is a piece of a word rather than a single letter, so *salaam* might be written `sa` + `laam`, i.e. 2 tokens where characters gave 6. Smaller $U$, same audio.
- The Fast Conformer authors hit this. At 8x with character labels, most LibriSpeech utterances failed the condition, so they switched to subword tokens.

</v-clicks>

</div>

<div class="text-xs" style="opacity: 0.55">Rekesh et al. (2023), <em>Fast Conformer</em></div>

<!--
The most useful slide of the lecture for the project. Teams doing character-level Arabic with a Fast Conformer checkpoint will meet this during the week.
-->

---
layout: top-title
color: amber-light
align: lt
title: Activity - will it fit
---

:: title ::

# Activity 1: Will the Loss Even Fit? (6 min)

:: content ::

<v-switch>
<template #0>

<div class="text-sm">

Ten seconds of audio, one frame every 10 ms. Two utterances:

**(a)** Arabic written as characters: 120 letters, 8 of them doubled. &nbsp;&nbsp; **(b)** English: 40 letters, 3 doubled.

In pairs:

1. What is $T$ after **4x** subsampling? After **8x**?
2. Compute $U + R$ for each utterance.
3. Which of the four combinations has no alignment?
4. A team in case (a) wants to keep the 8x checkpoint. What do you tell them to change?

</div>

</template>
<template #1>

<img src="./images/lec8_fit.png" class="w-full" style="max-height: 230px; object-fit: contain;" />

<div class="text-sm">

$T = 1000$, so 250 frames at 4x and 125 at 8x. Case (a) needs $120 + 8 = 128$ frames and has 125, so the loss is infinite. Case (b) needs 43 and fits both times.

**Keep the checkpoint and change the labels.** Subword tokens cut $U$ by three or four times, which puts case (a) back inside the budget.

</div>

</template>
</v-switch>

<!--
One minute to predict before they compute: poll who thinks all four fit. Most will. The arithmetic is easy and the conclusion is the useful part, i.e. the tokenizer and the subsampling rate are one decision, not two.
-->

---
layout: section
title: Three ways to see context
---

# Part 2

## Three Ways to See Context

CNN, BiLSTM, self-attention, and what each one costs

---
layout: top-title
color: amber-light
align: lt
title: Activity - fill the table
---

:: title ::

# Activity 2: Fill the Table (8 min)

:: content ::

<img src="./images/lec8_families.png" class="w-full" style="max-height: 180px; object-fit: contain;" />

<div class="text-xs">

<table>
<thead>
<tr><th></th><th>How far can it see?</th><th>Cost in <em>T</em></th><th>Frames in parallel?</th><th>Live audio?</th></tr>
</thead>
<tbody>
<tr>
  <td><strong>CNN</strong></td>
  <td v-click="1">a fixed window, wider with depth</td>
  <td v-click="1">linear</td>
  <td v-click="1">yes</td>
  <td v-click="1">yes</td>
</tr>
<tr>
  <td><strong>BiLSTM</strong></td>
  <td v-click="2">the whole utterance</td>
  <td v-click="2">linear</td>
  <td v-click="2">no, each waits for the previous</td>
  <td v-click="2">no, it needs the end of the clip</td>
</tr>
<tr>
  <td><strong>Self-attention</strong></td>
  <td v-click="3">the whole utterance</td>
  <td v-click="3">quadratic</td>
  <td v-click="3">yes</td>
  <td v-click="3">only with a mask</td>
</tr>
</tbody>
</table>

</div>

<v-click at="4">

<div class="text-xs">

Each is weak where another is strong. And self-attention is a sum over frames, so order has to be given to it.

</div>

</v-click>

<!--
Say the instruction aloud rather than putting it on the slide: you met all three in Deep Learning, fill one row each, from the middle frame's point of view.
Reveal one row at a time and take the row from a different pair each time. The last line is the hook into the Conformer: it is the only entry in the table that nobody fills in unprompted.
-->

---
layout: section
title: The Conformer
---

# Part 3

## The Conformer

The block, the convolution module, relative positions, the ablation

---
layout: top-title-two-cols
color: light
columns: is-5
align: l-lt-ct
title: The block
---

:: title ::

# The Conformer Block

:: left ::

<div class="text-sm">

<v-clicks>

- Attention brings the global view. Convolution brings the local detail. A Conformer block runs **both**.
- Two feed-forward layers take a **half step** each and sit either side. The authors call this shape macaron.
- Residuals wrap every module, so a block can learn to do very little where that is the right answer.
- Conformer L stacks **17** blocks with 8 attention heads.

</v-clicks>

</div>

<div class="text-xs" style="opacity: 0.55">Gulati et al. (2020), <em>Conformer</em></div>

:: right ::

<img src="./images/lec8_block.png" class="w-full" style="max-height: 330px; object-fit: contain;" />

---
layout: top-title
color: light
align: lt
title: Convolution module
---

:: title ::

# Inside the Convolution Module

:: content ::

<img src="./images/lec8_convmod.png" class="w-full" style="max-height: 185px; object-fit: contain;" />

<div class="text-sm">

<v-clicks>

- **Depthwise** means one filter per channel, so a kernel of 32 is cheap. At 40 ms a frame it covers about 1.3 s of audio, and stacked blocks reach further.
- The **GLU** gates the module. Half the channels decide how much of the other half gets through.

</v-clicks>

</div>

<div class="text-xs" style="opacity: 0.55">Gulati et al. (2020)</div>

---
layout: top-title
color: light
align: lt
title: Relative positions
---

:: title ::

# Position Has to Be Relative

:: content ::

<img src="./images/lec8_relpos.png" class="w-full" style="max-height: 215px; object-fit: contain;" />

<div class="text-sm">

<v-clicks>

- Utterances have different lengths and a word can start anywhere. **Frame 5 means nothing on its own.**
- Attention is given the **distance** between two frames, not their numbers. A model trained on short clips then handles longer ones better.

</v-clicks>

</div>

<div class="text-xs" style="opacity: 0.55">Gulati et al. (2020)</div>

---
layout: top-title
color: amber-light
align: lt
title: Practice - predict the ablation
---

:: title ::

# Practice 1: Predict the Ablation (8 min)

:: content ::

<v-switch>
<template #0>

<div class="text-sm">

The authors took the block apart one piece at a time and measured the damage. Four changes, all at the same parameter count:

**A.** Swish becomes ReLU &nbsp;&nbsp; **B.** the convolution module is removed &nbsp;&nbsp; **C.** the two half feed-forward layers become one &nbsp;&nbsp; **D.** relative positions become absolute

1. **Rank them** from most to least damaging. Write one sentence for your top choice.
2. The paper's text names one of these the most important feature of the block. Which one do you expect that to be?

</div>

</template>
<template #1>

<img src="./images/lec8_ablation.png" class="w-full" style="max-height: 230px; object-fit: contain;" />

<div class="text-sm">

Absolute positions cost the most, 5.6 against 4.3. Removing the convolution module costs 0.6 and comes third, behind the single feed-forward layer.

</div>

<div class="text-xs" style="opacity: 0.55">Gulati et al. (2020), Table 3</div>

</template>
<template #2>

<div class="text-sm">

**Now the awkward part.** The text of the paper calls the convolution sub-block the most important feature of the Conformer. The table in the same paper puts it third.

Both are in the published paper and they do not agree. One honest reading is that the text claims the convolution module is what makes the architecture new, while the table measures what breaks when you take it out. Those are two different claims and the paper does not separate them.

</div>

<AdmonitionType type='important'>
This is the habit the final exam asks for. Read the table, not the sentence above it. When they disagree, say so, and say which experiment would settle it.
</AdmonitionType>

</template>
</v-switch>

<!--
Numbers are LibriSpeech test-other WER without an external language model, Gulati et al. (2020), Table 3: block 4.3; ReLU 4.5; no convolution 4.9; single FFN 5.0; absolute positions 5.6.
Most of the room will rank the convolution module first, partly because the architecture is named after it. Do not resolve the disagreement for them too quickly.
-->

---
layout: top-title
color: light
align: lt
title: Three sizes
---

:: title ::

# Size Against Accuracy

:: content ::

<img src="./images/lec8_sizes.png" class="w-full" style="max-height: 215px; object-fit: contain;" />

<div class="text-sm">

Ten million parameters already reach 2.7 percent on the clean set. Going to 118.8 M, which is more than ten times the size, buys 0.6 points there and 2.0 on the hard set.

</div>

<div class="text-xs" style="opacity: 0.55">Gulati et al. (2020), Table 2</div>

<!--
LibriSpeech, greedy, no external LM, Gulati et al. (2020), Table 2. Say the caveat out loud: these are 2020 numbers on read English audiobooks, and nobody should quote them as what an Arabic project will get. They are evidence about an architecture, not a promise.
-->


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
<li v-click="1">Subsampling harder only makes training faster. <span v-click="2" class="font-bold text-red-500">False: past a point no alignment fits and the loss is infinite.</span></li>
<li v-click="3">A BiLSTM runs on live audio if you make it deep enough. <span v-click="4" class="font-bold text-red-500">False: the backward pass needs the end of the utterance.</span></li>
<li v-click="5">In one block, the convolution module alone reaches more than a second of audio. <span v-click="6" class="font-bold text-green-600">True: kernel 32 at 40 ms a frame is about 1.3 s.</span></li>
<li v-click="7">Self-attention knows which frame came first without being told. <span v-click="8" class="font-bold text-red-500">False: it is a sum, so order has to be given to it.</span></li>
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

- **Subsampling** is forced on you by the frame rate and bounded by $T \ge U + R$. The tokenizer and the subsampling rate are one decision.
- **Three families, three weaknesses.** The CNN is local. The BiLSTM is sequential. Self-attention is quadratic and blind to order.
- **The Conformer** runs a convolution module and an attention module in every block. Its ablation puts **relative positions** first, ahead of the convolution module.

</div>

<AdmonitionType type='important'>
Reading: Gulati et al. (2020), <em>Conformer</em>, Section 2 and Table 3, and Graves (2012). Be ready to argue whether the paper's text or its own table is right about the convolution module.
</AdmonitionType>

---
layout: section
title: Questions
class: text-center
---

# Learn More

[Course Homepage](https://github.com/m-fakhry/DSAI-456-Speech) · [Gulati et al. (2020): Conformer](https://arxiv.org/abs/2005.08100) · [Rekesh et al. (2023): Fast Conformer](https://arxiv.org/abs/2305.05084) · [Chan et al. (2016): Listen, Attend and Spell](https://arxiv.org/abs/1508.01211) · [NVIDIA NeMo ASR models](https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/asr/models.html) · [HuggingFace Audio Course: ASR architectures](https://huggingface.co/learn/audio-course/chapter3/introduction)
