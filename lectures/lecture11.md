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
lecture: 11 - EnCodec and VALL-E
disableSlideNumbers: true
slide_info: false
---

# Speech Recognition <br> (DSAI 456)
## Lecture 11: EnCodec and VALL-E

**Prof. Mohamed Ghalwash**
<Email v="mghalwash@zewailcity.edu.eg" />
_Zewail City University_

:: note ::

Lecture 11, Monday 14 December 2026.

---
layout: top-title
color: sky-light
align: lt
title: Today
slide_info: true
---

:: title ::

# Agenda

:: content ::

**Objectives**: by the end of this lecture you should be able to say what bit rate and fidelity mean and work a bit rate out, explain how EnCodec turns sound into integers and back, say what each of its losses is for, and explain how VALL-E says new text in a voice it has never heard.

<div class="text-sm">

- **Part 1, EnCodec**: the goal, bits, the architecture, vector quantization, residual quantization, the losses
- **Part 2, VALL-E**: zero-shot voice cloning, the training, the two models

</div>

<AdmonitionType type='important'>
One idea runs through the whole lecture: turn sound into integers. Small enough to send, simple enough for a model to write.
</AdmonitionType>

---
layout: top-title
color: light
align: lt
title: Where we are
slide_info: true
---

:: title ::

# Sound In, Words Out. Now the Other Way.

:: content ::

<img src="./images/lec11_bridge.png" class="w-full" style="max-height: 300px; object-fit: contain;" />

<div class="text-sm">

Every model so far read sound and wrote words. Today the numbers in the middle are the product.

</div>

---
layout: section
title: EnCodec
slide_info: true
---

# Part 1

## EnCodec

Tokenizer: Sound in, integers out

---
layout: top-title
color: light
align: lt
title: The goal
slide_info: true
---

:: title ::

# What EnCodec Is Trying To Do

:: content ::

EnCodec seeks to solve the challenge of achieving **very low bit rate** compression with **high fidelity**.

<img src="./images/lec11_tradeoff.png" class="w-full" style="max-height: 210px; object-fit: contain;" />

<div class="text-sm">

- **Bit rate**: the amount of data used per unit of time.
- **High fidelity**: when the compressed data is decompressed, the loss of sound quality is small.

Fewer bits normally means worse sound. The whole paper is about getting both.

</div>

---
layout: top-title
color: light
align: lt
title: One second in bits
slide_info: true
---

:: title ::

# One Second of Sound, Priced in Bits

:: content ::

<img src="./images/lec11_bits.png" class="w-full" style="max-height: 290px; object-fit: contain;" />

<div class="text-sm">

A **bit** is one 0 or one 1. Sampling and rounding are from Lecture 2. Put the two together and you can price any sound.

</div>

---
layout: top-title
color: light
align: lt
title: What a codec sends
slide_info: true
---

:: title ::

# A Codec Sends 6,000 Bits Instead

:: content ::

<img src="./images/lec11_codec_bits.png" class="w-full" style="max-height: 275px; object-fit: contain;" />

<div class="text-sm">

It also has to be fast. EnCodec adds **13 ms** of delay and runs about **ten times faster than real time** on one CPU core.

</div>

<AdmonitionType type='important'>
Three things make this hard. Picking the nearest codeword is a choice, and a choice has no gradient. One codebook is too coarse to rebuild good sound. And being close to the original is not the same as sounding right.
</AdmonitionType>

---
layout: top-title
color: light
align: lt
title: Architecture
slide_info: true
---

:: title ::

# The Architecture

:: content ::

<img src="./images/lec11_enc_dec.png" class="w-full" style="max-height: 310px; object-fit: contain;" />

<div class="text-sm">

Four blocks shrink the audio by **2 × 4 × 5 × 8 = 320**, so 24,000 samples a second become **75 vectors a second**. The decoder is the mirror image.

</div>

<div class="text-xs" style="opacity: 0.55">Défossez et al. (2022), <em>High Fidelity Neural Audio Compression</em>, Section 3.1</div>

---
layout: top-title
color: light
align: lt
title: Vector quantization
slide_info: true
---

:: title ::

# Vector Quantization Is k-means

:: content ::

<img src="./images/lec11_quant.png" class="w-full" style="max-height: 290px; object-fit: contain;" />

<div class="text-sm">

The codebook holds 1,024 vectors. Keep the number of the nearest one, and a whole vector becomes **one integer**, worth $\log_2 1024 = 10$ bits.

</div>

---
layout: top-title
color: light
align: lt
title: Straight-through
slide_info: true
---

:: title ::

# The Nearest Codeword Has No Gradient

:: content ::

<img src="./images/lec10_ste.png" class="w-full" style="max-height: 200px; object-fit: contain;" />

<div class="text-sm">

Nudge the vector and the nearest centre does not move. So the gradient is zero. The **straight-through estimator** copies the gradient past the choice. One term keeps the encoder near the codeword it picked:

$$\mathcal{L}_w = \sum_c \lVert z_c - q_c(z_c) \rVert^2$$

The codebook gets no gradient. Each centre is a running average of the vectors that chose it.

</div>

---
layout: top-title
color: light
align: lt
title: Residual VQ
slide_info: true
---

:: title ::

# Residual Vector Quantization

:: content ::

<img src="./images/lec11_rvq_stages.png" class="w-full" style="max-height: 250px; object-fit: contain;" />

<div class="text-sm">

One codebook is too coarse. So quantize, subtract, and quantize what is left. Each stage adds 75 × 10 = **750 bits a second**, and the stage count is picked at random during training, so one model covers every row.

| codebooks | 2 | 4 | 8 | 16 | 32 |
|---|---|---|---|---|---|
| bits a second | 1.5 k | 3 k | 6 k | 12 k | 24 k |

</div>

---
layout: top-title
color: amber-light
align: lt
title: Practice - quantize by hand
slide_info: true
---

:: title ::

# Practice: Quantize One Vector by Hand (8 min)

:: content ::

<img src="./images/lec11_rvq_hand.png" class="w-full" style="max-height: 205px; object-fit: contain;" />

<div class="text-sm">

<ol>
<li v-click="1"> Which entry of codebook 1 is nearest to z? <span v-click="2" class="font-bold text-sky-600">Entry 1, at (3, 1).</span></li>
<li v-click="3">What is left over? <span v-click="4" class="font-bold text-sky-600">(2.6, 1.8) − (3, 1) = (−0.4, 0.8).</span></li>
<li v-click="5">Which entry of codebook 2 is nearest to the leftover? <span v-click="6" class="font-bold text-sky-600">Entry 1, at (−0.5, 0.5).</span></li>
<li v-click="7">What did we rebuild, and how close is it? <span v-click="8" class="font-bold text-sky-600">(3, 1) + (−0.5, 0.5) = (2.5, 1.5). The true z was (2.6, 1.8), so the error fell from 0.89 to 0.32.</span></li>
<li v-click="9">What did that cost, and what did we gain? <span v-click="10" class="font-bold text-sky-600">4 bits, 2 for each codebook of 4 entries. The two codebooks store 8 vectors but reach 4 × 4 = 16 points.</span></li>
</ol>

</div>

---
layout: top-title
color: light
align: lt
title: The losses
slide_info: true
---

:: title ::

# Every Loss Has One Job

:: content ::

<img src="./images/lec11_arch_losses.png" class="w-full" style="max-height: 300px; object-fit: contain;" />

<div class="text-xs">

| $\ell_t$ | $\ell_s$ | $\ell_g$ | $\ell_d$ | $\ell_w$ |
|---|---|---|---|---|
| samples close to the original | energy close, at 7 window sizes | fool the judge: sound real | trains the judge to tell real from fake | encoder stays near its codeword |

</div>

<div class="text-sm">

A sample-by-sample loss alone gives dull sound, because many waves fit the same 8 integers and the safest guess is their average.

</div>

---
layout: top-title
color: light
align: lt
title: Summary
slide_info: true
---

:: title ::

# What to Take Away

:: content ::

<div class="text-sm">

- **The goal** is a very low bit rate with high fidelity. Raw speech at 24 kHz costs 384 kbps; EnCodec costs 6 kbps.
- **Vector quantization** is k-means on the encoder's output. The gradient is passed around the choice, and the codebook moves by running averages.
- **Residual quantization** quantizes what the last codebook missed. Each stage adds 750 bits a second, and one model covers every bit rate.
- **The losses**: samples close, energy close, sound real, real inside the judge, and stay near the codeword.

</div>

<AdmonitionType type='important'>
Reading: Défossez et al. (2022), <em>EnCodec</em>, Section 3.
</AdmonitionType>

---
layout: section
title: Questions
class: text-center
slide_info: true
---

# Learn More

[Course Homepage](https://github.com/m-fakhry/DSAI-456-Speech) · [Défossez et al. (2022): EnCodec](https://arxiv.org/abs/2210.13438) · [van den Oord et al. (2017): VQ-VAE](https://arxiv.org/abs/1711.00937) · [EnCodec code](https://github.com/facebookresearch/encodec)
