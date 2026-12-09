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
lecture: 10 - Discrete Speech Units
disableSlideNumbers: true
slide_info: false
---

# Speech Recognition <br> (DSAI 456)
## Lecture 10: Discrete Speech Units, wav2vec 2.0 and EnCodec

**Prof. Mohamed Ghalwash**
<Email v="mghalwash@zewailcity.edu.eg" />
_Zewail City University_

:: note ::

Lecture 10, Monday 7 December 2026.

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

**Objectives**: by the end of this lecture you should be able to explain how vector quantization turns a frame into an integer and how a gradient gets past it. You should also be able to describe how wav2vec 2.0 learns from audio with no transcript and how it is fine-tuned with CTC, explain how EnCodec trades bits for quality with a residual quantizer, and say which kind of token a task needs.

<div class="text-sm">

- **Finish Lecture 9** (10 min)
- **Part 1, A Speech Alphabet**: vector quantization, and the gradient that cannot pass
- **Part 2, wav2vec 2.0**: hide frames, pick the true target, fine-tune with CTC
- **Part 3, EnCodec**: integers you can listen to, residual quantization, what a codec is trained on
- **Part 4, Two Kinds of Tokens**: semantic and acoustic

</div>

<AdmonitionType type='important'>
One idea runs through the whole lecture: turn speech into integers. Once to learn without transcripts, once to send and rebuild the sound.
</AdmonitionType>

---
layout: top-title
color: light
align: lt
title: Recap
slide_info: true
---

:: title ::

# Where We Stopped

:: content ::

<img src="./images/lec10_recap.png" class="w-full" style="max-height: 280px; object-fit: contain;" />

<div class="text-sm">

Whisper made the middle row enormous. The bottom row is bigger still and cheap to collect, but it has no label to predict. To learn from it, the model has to make its own targets out of the audio.

</div>

---
layout: section
title: A speech alphabet
slide_info: true
---

# Part 1

## A Speech Alphabet

Turning a frame into an integer

---
layout: top-title
color: light
align: lt
title: No alphabet
slide_info: true
---

:: title ::

# Speech Has No Alphabet

:: content ::

<img src="./images/lec10_alphabet.png" class="w-full" style="max-height: 280px; object-fit: contain;" />

<div class="text-sm">

Text comes in pieces, so a model can hide one piece and predict it. Speech comes as a stream of numbers. If we cut it into integers we get two things: **a target to predict** with no transcript, and **tokens** a language model can read and write.

</div>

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

<img src="./images/lec10_vq.png" class="w-full" style="max-height: 280px; object-fit: contain;" />

<div class="text-sm">

This is the k-means from Lecture 5, run on encoder outputs. The centres are called a **codebook**. Each frame is replaced by the index of its nearest centre, so a whole vector becomes one integer. A codebook of $K$ entries costs $\log_2 K$ bits a frame.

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

<img src="./images/lec10_ste.png" class="w-full" style="max-height: 180px; object-fit: contain;" />

<div class="text-sm">

"Nearest" is an argmin. Move $z$ a little and the choice either stays the same or jumps, so the gradient is zero almost everywhere. The **straight-through estimator** treats the quantizer as the identity on the way back. Two extra terms keep the encoder and the codebook close:

$$\mathcal{L} = \mathcal{L}_{\text{recon}} + \lVert \mathrm{sg}[z] - e \rVert^2 + \beta \lVert z - \mathrm{sg}[e] \rVert^2$$

$\mathrm{sg}$ stops the gradient. The first term moves the codeword $e$ towards the encoder. The second, the **commitment** term, keeps the encoder near the codeword it chose.

</div>

<div class="text-xs" style="opacity: 0.55">van den Oord et al. (2017), <em>Neural Discrete Representation Learning</em> (VQ-VAE)</div>

---
layout: top-title
color: amber-light
align: lt
title: Practice - count the bits
slide_info: true
---

:: title ::

# Practice 1: Count the Bits (4 min)

:: content ::

<div class="text-sm">

<ol>
<li v-click="1">A codebook has 1024 entries. How many bits does one index cost? <span v-click="2" class="font-bold text-sky-600">10, since 2<sup>10</sup> = 1024.</span></li>
<li v-click="3">One index every 20 ms from that codebook. How many bits a second? <span v-click="4" class="font-bold text-sky-600">50 frames × 10 bits = 500 bit/s.</span></li>
<li v-click="5">Two codebooks of 320 entries, and the two picks are joined. How many different codewords? <span v-click="6" class="font-bold text-sky-600">320 × 320 = 102,400 from only 640 stored vectors.</span></li>
<li v-click="7">Raw audio at 16 kHz and 16 bits. How many bits a second? <span v-click="8" class="font-bold text-sky-600">256,000 bit/s: 512 times the answer to question 2.</span></li>
</ol>

</div>

---
layout: section
title: wav2vec 2.0
slide_info: true
---

# Part 2

## wav2vec 2.0

Learning from audio with no transcript

---
layout: top-title
color: light
align: lt
title: The model
slide_info: true
---

:: title ::

# Two Lanes That Meet at the Loss

:: content ::

<img src="./images/lec10_w2v_arch.png" class="w-full" style="max-height: 215px; object-fit: contain;" />

<div class="text-sm">

<v-clicks>

- A **CNN** of 7 layers turns raw 16 kHz audio into one vector every 20 ms. Call them $Z$.
- **Context lane**: some frames are replaced by a mask, then a Transformer reads the whole clip and writes $c_t$ at every frame, masked ones included.
- **Target lane**: the quantizer reads the frames before masking and gives $q_t$.
- The loss asks one question: from $c_t$ alone, which $q_t$ was hidden here?

</v-clicks>

</div>

<div class="text-xs" style="opacity: 0.55">Baevski et al. (2020), <em>wav2vec 2.0</em>, Section 2</div>

---
layout: top-title
color: light
align: lt
title: Masking
slide_info: true
---

:: title ::

# Hide About Half the Frames

:: content ::

<img src="./images/lec10_mask.png" class="w-full" style="max-height: 190px; object-fit: contain;" />

<div class="text-sm">

This is BERT's masked prediction, applied to speech. Hiding a single frame is too easy because its neighbours give it away. Each start hides 10 frames, i.e. 200 ms, and overlapping spans run longer. About **49%** of a clip ends up hidden. The paper reports that masking spans of length one makes the task trivial and the features worse for recognition.

</div>

<div class="text-xs" style="opacity: 0.55">Baevski et al. (2020), Section 3.1 and Appendix A</div>

---
layout: top-title
color: light
align: lt
title: Contrastive loss
slide_info: true
---

:: title ::

# Pick the True Target

:: content ::

<img src="./images/lec10_pick.png" class="w-full" style="max-height: 185px; object-fit: contain;" />

<div class="text-sm">

$$\mathcal{L}_m = -\log \frac{\exp\big(\mathrm{sim}(c_t, q_t)/\kappa\big)}{\sum_{\tilde q \in Q_t} \exp\big(\mathrm{sim}(c_t, \tilde q)/\kappa\big)}$$

$Q_t$ holds $q_t$ and **100 distractors**, $\mathrm{sim}$ is cosine similarity and $\kappa = 0.1$. It is cross-entropy over 101 candidates. The model never rebuilds the frame. It only has to recognise it.

</div>

<div class="text-xs" style="opacity: 0.55">Baevski et al. (2020), Section 3.2</div>

---
layout: top-title
color: light
align: lt
title: Two ways to cheat
slide_info: true
---

:: title ::

# Two Ways to Cheat

:: content ::

<img src="./images/lec10_collapse.png" class="w-full" style="max-height: 170px; object-fit: contain;" />

<div class="text-sm">

<v-clicks>

- **Match on the wrong details.** With continuous targets the model can win on microphone and background noise, which say nothing about the words. Quantizing the target throws those details away. In the paper's ablation, quantized targets give **7.97** average WER and continuous targets **8.58**. Quantizing the Transformer's *input* instead hurts badly: **12.18**.
- **Use one codeword.** If every frame maps to the same entry, all 101 candidates look alike and nothing is learned. This is **codebook collapse**. A **diversity loss** rewards using every entry equally, measured by the entropy of average codebook use.

</v-clicks>

</div>

<div class="text-xs" style="opacity: 0.55">Baevski et al. (2020), Section 3.2 and Table 4. The usage bars are a sketch, not measured.</div>

---
layout: top-title
color: amber-light
align: lt
title: Practice - true or false
slide_info: true
---

:: title ::

# Practice 2: True or False? (4 min)

:: content ::

**Stand up for True. Stay seated for False.**

<div class="text-sm">

<ol>
<li v-click="1">wav2vec 2.0 needs transcripts to pre-train. <span v-click="2" class="font-bold text-red-500">False: the targets come from the audio itself.</span></li>
<li v-click="3">The Transformer sees the original vectors of the masked frames. <span v-click="4" class="font-bold text-red-500">False: it sees a mask. Only the quantizer sees them.</span></li>
<li v-click="5">The distractors come from other clips. <span v-click="6" class="font-bold text-red-500">False: from other masked frames of the same clip, so speaker and room cannot give the answer away.</span></li>
<li v-click="7">If the model sends every frame to one codeword, the contrastive loss becomes easy. <span v-click="8" class="font-bold text-red-500">False: all candidates look the same, so the loss is stuck at log 101.</span></li>
</ol>

</div>

---
layout: top-title
color: light
align: lt
title: Fine-tuning
slide_info: true
---

:: title ::

# Fine-Tuning: One Linear Layer and CTC

:: content ::

<img src="./images/lec10_finetune.png" class="w-full" style="max-height: 230px; object-fit: contain;" />

<div class="text-sm">

After pre-training the quantizer has done its job. A linear layer maps each $c_t$ to the letters plus blank, and the CTC loss from Lecture 7 does the rest. The CNN stays frozen, and for the first 10,000 updates only the new layer trains.

</div>

<div class="text-xs" style="opacity: 0.55">Baevski et al. (2020), Sections 3.3 and 4</div>

---
layout: top-title
color: light
align: lt
title: How many labels
slide_info: true
---

:: title ::

# Ten Minutes of Labels

:: content ::

<img src="./images/lec10_labels.png" class="w-full" style="max-height: 245px; object-fit: contain;" />

<div class="text-sm">

The LARGE model was pre-trained on **53,000 hours** of unlabelled audiobooks, then fine-tuned on slices of LibriSpeech. **Ten minutes** of transcripts gives 4.8 / 8.2 WER. Two things flatter these numbers: a Transformer language model in decoding, and read English speech. **XLS-R** is the same recipe pre-trained on 436,000 hours in 128 languages, Arabic among them.

</div>

<div class="text-xs" style="opacity: 0.55">Baevski et al. (2020), Tables 1 and 2; Babu et al. (2022), <em>XLS-R</em></div>

---
layout: section
title: EnCodec
slide_info: true
---

# Part 3

## EnCodec

Integers you can listen to

---
layout: top-title
color: light
align: lt
title: Architecture
slide_info: true
---

:: title ::

# A Different Job

:: content ::

<img src="./images/lec10_encodec_arch.png" class="w-full" style="max-height: 230px; object-fit: contain;" />

<div class="text-sm">

wav2vec 2.0's codes are thrown away after training, and nobody can play them. In a codec the codes are the product: the receiver rebuilds the sound from the integers alone. The encoder shrinks 24 kHz audio by **320** to 75 vectors a second, RVQ turns each vector into a few integers, and the decoder mirrors the encoder. The 24 kHz model is causal, so it streams.

</div>

<div class="text-xs" style="opacity: 0.55">Défossez et al. (2022), <em>High Fidelity Neural Audio Compression</em>, Section 3.1</div>

---
layout: top-title
color: light
align: lt
title: RVQ
slide_info: true
---

:: title ::

# Residual Vector Quantization

:: content ::

<img src="./images/lec10_rvq.png" class="w-full" style="max-height: 200px; object-fit: contain;" />

<div class="text-sm">

One codebook of 1024 entries is too coarse to rebuild good audio. RVQ quantizes the vector, subtracts the codeword, then quantizes what is left with the next codebook. Each codebook adds 75 × 10 = **750 bit/s**.

| codebooks | 2 | 4 | 8 | 16 | 32 |
|---|---|---|---|---|---|
| bitrate (kbps) | 1.5 | 3 | 6 | 12 | 24 |

Each training batch uses a random number of codebooks, so one model serves every column.

</div>

<div class="text-xs" style="opacity: 0.55">Défossez et al. (2022), Section 3.2. The error curve is computed on random vectors; it shows the shape only.</div>

---
layout: top-title
color: light
align: lt
title: Training
slide_info: true
---

:: title ::

# Close Is Not Enough

:: content ::

<img src="./images/lec10_train.png" class="w-full" style="max-height: 230px; object-fit: contain;" />

<div class="text-sm">

A waveform loss alone gives muffled audio, because the average of many plausible waveforms sounds like none of them. The spectrogram loss matches energy at several resolutions, and the **discriminator** penalises anything that does not sound real. The codebooks face the same collapse as wav2vec 2.0: an entry that nobody uses is replaced by a vector from the current batch.

</div>

<div class="text-xs" style="opacity: 0.55">Défossez et al. (2022), Sections 3.2 and 3.4</div>

---
layout: top-title
color: light
align: lt
title: Results
slide_info: true
---

:: title ::

# Half the Bits of Opus

:: content ::

<img src="./images/lec10_mushra.png" class="w-full" style="max-height: 245px; object-fit: contain;" />

<div class="text-sm">

In a **MUSHRA** test, listeners score each version against the original from 0 to 100. EnCodec at 6 kbps beats Opus at 12 kbps on clean and on noisy speech. But **EVS**, a telephone codec, still wins on noisy speech. The paper's headline holds on average, not in every column.

</div>

<div class="text-xs" style="opacity: 0.55">Défossez et al. (2022), Table 1, 24 kHz speech</div>

---
layout: top-title
color: amber-light
align: lt
title: Activity - price a second
slide_info: true
---

:: title ::

# Activity: Price a Second of Speech (5 min)

:: content ::

<div class="text-sm">

<ul>
<li>Raw audio at 24 kHz and 16 bits. How many bits a second? <span v-click="1" class="text-sky-600 font-bold">384,000 bit/s, i.e. 384 kbps.</span></li>
<li>EnCodec at 6 kbps. How many times smaller? <span v-click="2" class="text-sky-600 font-bold">64 times.</span></li>
<li>How many integers a second does EnCodec send at 6 kbps? <span v-click="3" class="text-sky-600 font-bold">8 codebooks × 75 vectors = 600.</span></li>
<li>A speaker says about 3 words a second. How many integers is that per word? <span v-click="4" class="text-sky-600 font-bold">About 200. Text needs one or two tokens per word.</span></li>
</ul>

</div>

<v-click at="5">

<AdmonitionType type='important'>
A codec is cheap to send and expensive to predict. Any model that writes speech as EnCodec tokens has hundreds of them to write for every word.
</AdmonitionType>

</v-click>

---
layout: section
title: Two kinds of tokens
slide_info: true
---

# Part 4

## Two Kinds of Tokens

Semantic and acoustic

---
layout: top-title
color: light
align: lt
title: Semantic vs acoustic
slide_info: true
---

:: title ::

# What Each Kind Keeps

:: content ::

<img src="./images/lec10_two_kinds.png" class="w-full" style="max-height: 165px; object-fit: contain;" />

<div class="text-sm">

| | **Semantic** | **Acoustic** |
|---|---|---|
| Made by | k-means on self-supervised features (wav2vec 2.0, HuBERT) | a codec (EnCodec, SoundStream) |
| Trained to | predict hidden speech | rebuild the waveform |
| Keeps | what was said | everything: voice, room, noise |
| Play it back? | no | yes |

</div>

<div class="text-xs" style="opacity: 0.55">Borsos et al. (2023), <em>AudioLM</em>, measure the trade-off: one kind keeps long-term structure, the other reconstruction quality</div>

---
layout: top-title
color: amber-light
align: lt
title: Practice - pick the token
slide_info: true
---

:: title ::

# Practice 3: Pick the Token (5 min)

:: content ::

<div class="text-sm">

<ol>
<li v-click="1">Spot keywords in call-centre audio. <span v-click="2" class="font-bold text-green-600">Semantic: only the words matter.</span></li>
<li v-click="3">Send a voice call over a weak mobile link. <span v-click="4" class="font-bold text-purple-600">Acoustic: the listener needs the sound back.</span></li>
<li v-click="5">Tell who is speaking. <span v-click="6" class="font-bold text-purple-600">Acoustic: semantic tokens throw the voice away.</span></li>
<li v-click="7">Continue a spoken sentence with sensible words, in the same voice. <span v-click="8" class="font-bold text-sky-600">Both: semantic for the words, acoustic for the voice.</span></li>
</ol>

</div>

<v-click at="9">

<AdmonitionType type='warning'>
Acoustic tokens carry the speaker's identity. Storing them is storing a voice, and the course rules on consent apply to them just as they do to the recording.
</AdmonitionType>

</v-click>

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

- **Vector quantization** is k-means on encoder outputs. The straight-through estimator lets the gradient skip the argmin, and a commitment term keeps the encoder near its codeword.
- **wav2vec 2.0** hides about half the frames and picks the true quantized target out of 100 distractors. The audio provides its own labels.
- **Fine-tuning** adds one linear layer and CTC. Ten minutes of transcripts reach 4.8 / 8.2 WER on LibriSpeech.
- **EnCodec** rebuilds the sound from integers. RVQ adds 750 bit/s per codebook, and one model covers 1.5 to 24 kbps.
- **Semantic tokens** keep the words, **acoustic tokens** keep everything. Pick by what the task needs.

</div>

<AdmonitionType type='important'>
Reading: Baevski et al. (2020), <em>wav2vec 2.0</em>, Sections 2 and 3, and Table 1; Défossez et al. (2022), <em>EnCodec</em>, Section 3 and Table 1. Be ready to argue whether a codec's MUSHRA score tells you how good its tokens are for a model that has to predict them.
</AdmonitionType>

---
layout: section
title: Questions
class: text-center
slide_info: true
---

# Learn More

[Course Homepage](https://github.com/m-fakhry/DSAI-456-Speech) · [Baevski et al. (2020): wav2vec 2.0](https://arxiv.org/abs/2006.11477) · [Défossez et al. (2022): EnCodec](https://arxiv.org/abs/2210.13438) · [van den Oord et al. (2017): VQ-VAE](https://arxiv.org/abs/1711.00937) · [Babu et al. (2022): XLS-R](https://arxiv.org/abs/2111.09296) · [Borsos et al. (2023): AudioLM](https://arxiv.org/abs/2209.03143) · [EnCodec code](https://github.com/facebookresearch/encodec) · [HuggingFace: Fine-tuning XLS-R](https://huggingface.co/blog/fine-tune-xlsr-wav2vec2)
