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
lecture: 9 - Transducer and Whisper
disableSlideNumbers: true
slide_info: false
---

# Speech Recognition <br> (DSAI 456)
## Lecture 9: The Transducer, and Weak Supervision at Scale

**Prof. Mohamed Ghalwash**
<Email v="mghalwash@zewailcity.edu.eg" />
_Zewail City University_

:: note ::

Lecture 9, Monday 30 November 2026.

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

**Objectives**: by the end of this lecture you should be able to say what the prediction network of a transducer adds to CTC, and explain why labelled speech runs out. You should also be able to describe how Whisper's data was filtered, read a Whisper token sequence and name two failures that follow from its 30-second window.

<div class="text-sm">

- **Quiz** (20 min)
- **Part 1, Causality and the Transducer**: masks, chunks, the prediction network
- **Part 2, Why Labels Are the Bottleneck**: three kinds of supervision, and how many hours there are
- **Part 3, Whisper's Data**: the filters, and what they throw away
- **Part 4, The Model**: a plain encoder-decoder, and the task as a token
- **Part 5, What Breaks, and What It Buys**: hallucination, long audio, and the argument about scale

</div>

<AdmonitionType type='important'>
Two questions in one lecture. The first finishes the alignment story: what head goes on the encoder? The second changes the subject: where do the labels come from at all?
</AdmonitionType>

---
layout: section
title: Quiz
class: text-center
slide_info: true
---

# Quiz

## 20 minutes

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

<div class="text-sm">

- The **encoder** turns the audio into one column per frame. The Conformer builds those columns with a convolution module and an attention module in every block.
- **CTC** reads the columns, sums over every alignment that collapses to the transcript, and needs no frame labels.
- The encoder is **bidirectional**, i.e. every column may look at the whole clip.

</div>

<AdmonitionType type='important'>
Two things are still open. A live system cannot look at the whole clip. And CTC scores every letter without looking at the letters it has already written.
</AdmonitionType>

---
layout: section
title: Causality and the transducer
slide_info: true
---

# Part 1

## Causality and the Transducer

Masks, chunks, and what a prediction network adds

---
layout: top-title
color: light
align: lt
title: Causal masks
slide_info: true
---

:: title ::

# Causal Masks: Reading Only the Past

:: content ::

<img src="./images/lec9_masks.png" class="w-full" style="max-height: 275px; object-fit: contain;" />

<div class="text-sm">

Live captioning cannot wait for the end of the sentence. Two changes make the encoder causal: attention gets a **mask** and the depthwise convolution reaches only left. Accuracy drops because the right context was doing real work.

</div>

<div class="text-xs" style="opacity: 0.55">Noroozi et al. (2023), <em>Stateful Conformer with Cache-based Inference</em></div>

---
layout: top-title
color: light
align: lt
title: Chunks and delay
slide_info: true
---

:: title ::

# Chunks and Delay

:: content ::

<img src="./images/lec9_latency.png" class="w-full" style="max-height: 290px; object-fit: contain;" />

<div class="text-sm">

Chunked attention is the middle ground. The encoder waits for a block of frames, attends inside the block and to a cached window on the left, then emits. **You pick a point on this curve and defend it**, with a latency number next to your WER.

</div>

---
layout: top-title
color: light
align: lt
title: The one idea
slide_info: true
---

:: title ::

# What CTC Cannot Do

:: content ::

<img src="./images/lec9_ctc_vs_rnnt.png" class="w-full" style="max-height: 285px; object-fit: contain;" />

<div class="text-sm">

CTC scores each frame from the audio alone so it cannot know that *q* is almost always followed by *u*. The **transducer** lets every letter read the letters already written. That single arrow is the whole difference.

</div>

---
layout: top-title
color: light
align: lt
title: The transducer
slide_info: true
---

:: title ::

# The Transducer: Three Networks

:: content ::

<img src="./images/lec9_rnnt.png" class="w-full" style="max-height: 290px; object-fit: contain;" />

<div class="text-sm">

<v-clicks>

- The **prediction network** reads the letters so far and never sees the audio. It is a language model inside the recognizer.
- The **joint network** combines the two and scores the letters plus ε.
- Alignments live on a grid of time against letters. ε steps one frame to the right and a letter steps one row up, so two copies of the same letter need no blank between them.

</v-clicks>

</div>

<div class="text-xs" style="opacity: 0.55">Graves (2012), <em>Sequence Transduction with RNNs</em></div>

---
layout: top-title
color: light
align: lt
title: Three heads
slide_info: true
---

:: title ::

# One Encoder, Three Heads

:: content ::

<img src="./images/lec9_heads.png" class="w-full" style="max-height: 150px; object-fit: contain;" />

<div class="text-sm">

| | **CTC** | **Transducer** | **Attention decoder** |
|---|---|---|---|
| Reads its own output | no | yes, the prediction network | yes |
| Alignment | lattice over frames | grid over frames and letters | none, it attends freely |
| Live audio | yes | yes | awkward, it wants the whole clip |
| Cost of the loss | $O(UT)$ | $O(UT)$, on a much bigger tensor | no alignment to sum |

</div>

<div class="text-xs" style="opacity: 0.55">Graves et al. (2006); Graves (2012); Chan et al. (2016)</div>

---
layout: top-title
color: amber-light
align: lt
title: Practice - true or false
slide_info: true
---

:: title ::

# Practice 1: True or False? (4 min)

:: content ::

**Stand up for True. Stay seated for False.**

<div class="text-sm">

<ol>
<li v-click="1">A causal encoder is as accurate as a bidirectional one. <span v-click="2" class="font-bold text-red-500">False: it gives up the right context.</span></li>
<li v-click="3">The prediction network reads the audio. <span v-click="4" class="font-bold text-red-500">False: only the letters so far.</span></li>
<li v-click="5">A CTC head and a transducer head can sit on the same Conformer. <span v-click="6" class="font-bold text-green-600">True: the encoder is the same, only the head changes.</span></li>
<li v-click="7">The transducer removes the blank. <span v-click="8" class="font-bold text-red-500">False: ε is still there, it is how the model steps forward in time.</span></li>
</ol>

</div>

---
layout: section
title: Why labels are the bottleneck
slide_info: true
---

# Part 2

## Why Labels Are the Bottleneck

The question changes: not how to align, but where the labels come from

---
layout: top-title
color: light
align: lt
title: Three kinds of supervision
slide_info: true
---

:: title ::

# Three Kinds of Supervision

:: content ::

<img src="./images/lec9_supervision.png" class="w-full" style="max-height: 300px; object-fit: contain;" />

<div class="text-sm">

Everything in this course so far has assumed the top row, i.e. audio with a transcript somebody checked. Somebody was paid to make every hour of it, which is why there is so little.

</div>

---
layout: top-title
color: light
align: lt
title: How many hours
slide_info: true
---

:: title ::

# How Thin It Gets Per Language

:: content ::

<img src="./images/lec9_hours.png" class="w-full" style="max-height: 255px; object-fit: contain;" />

<div class="text-sm">

Whisper trained on **680,000 hours** scraped from the web. Of that, **117,000 hours** cover **96** languages other than English. Spread evenly that is about **1,200 hours** a language, which is roughly the size of LibriSpeech. Nothing is spread evenly though, and the paper's appendix puts **Arabic at about 739 hours**. That is where your projects live.

</div>

<div class="text-xs" style="opacity: 0.55">Radford et al. (2023), <em>Robust Speech Recognition via Large-Scale Weak Supervision</em>, and its appendix for the hours per language</div>

---
layout: section
title: Whisper's data
slide_info: true
---

# Part 3

## Whisper's Data

The filters, and what they throw away

---
layout: top-title
color: light
align: lt
title: The pipeline
slide_info: true
---

:: title ::

# The Filtering Is the Method

:: content ::

<img src="./images/lec9_pipeline.png" class="w-full" style="max-height: 285px; object-fit: contain;" />

<div class="text-sm">

Take audio that already has a transcript on the web, then throw most of it away. Transcripts were de-duplicated against the evaluation sets the authors judged to be at risk, so **the benchmarks stay test sets** and every number Whisper reports is zero-shot.

</div>

<div class="text-xs" style="opacity: 0.55">Radford et al. (2023), Section 2</div>

---
layout: top-title
color: light
align: lt
title: Transcript-ese
slide_info: true
---

:: title ::

# The Worst Label Is Another Model's Output

:: content ::

<div class="text-sm">

Much of the web's audio was transcribed by an older ASR system. Train on that and the model learns the old system's habits instead of the language. The filters are spelling and punctuation habits that humans do not have:

</div>

<div class="grid grid-cols-2 gap-4 text-sm pt-2">

<div>

**written by a machine**

`so the next thing we do is we take the`
`output and we feed it back in and`

- never a comma
- no capital letters, or all of them
- no question marks

</div>

<div>

**written by a person**

`So, the next thing we do: take the`
`output and feed it back in.`

- punctuation where a human would pause
- sentence case
- the occasional typo

</div>

</div>

<div class="text-sm pt-2">

A spoken-language detector checks that the audio really is in the language the transcript claims, and near-duplicate transcripts are removed.

</div>

---
layout: section
title: The model
slide_info: true
---

# Part 4

## The Model

A plain encoder-decoder, and the task as a token

---
layout: top-title
color: light
align: lt
title: Architecture
slide_info: true
---

:: title ::

# Nothing New, On Purpose

:: content ::

<img src="./images/lec9_arch.png" class="w-full" style="max-height: 280px; object-fit: contain;" />

<div class="text-sm">

This is the third column of the table in Part 1, i.e. an attention decoder, with no CTC and no transducer. Every clip is padded or cut to exactly **30 seconds**. The architecture is ordinary so that the result says something about the **data**, not about the model.

</div>

---
layout: top-title
color: light
align: lt
title: The token format
slide_info: true
---

:: title ::

# The Task Is a Token

:: content ::

<img src="./images/lec9_tokens.png" class="w-full" style="max-height: 300px; object-fit: contain;" />

<div class="text-sm">

Transcribe, translate into English, emit timestamps, report the language, report that nobody spoke: one decoder does all of it, and the tokens it is asked to start with decide which.

</div>

---
layout: top-title
color: amber-light
align: lt
title: Activity - write the sequence
slide_info: true
---

:: title ::

# Activity: Write the Sequence (5 min)

:: content ::

<div class="text-sm">

A 12-second clip of Egyptian Arabic. Write the token sequence you would ask for and say what the model must predict rather than be told.

<ul>
<li>You want Arabic text with no timestamps. <span v-click="1" class="text-sky-600 font-bold">START, &lt;|ar|&gt;, &lt;|transcribe|&gt;, &lt;|notimestamps|&gt;, text, END</span></li>
<li>You want the same audio translated into English. <span v-click="2" class="text-sky-600 font-bold">Swap one token: &lt;|translate|&gt;</span></li>
<li>You do not know the language. <span v-click="3" class="text-sky-600 font-bold">Leave the language token out and let the model predict it. That is language identification, with no separate model.</span></li>
<li>The clip is 12 seconds. What reaches the encoder? <span v-click="4" class="text-sky-600 font-bold">30 seconds: 18 seconds of padding. You pay for the full window either way.</span></li>
</ul>

</div>

<v-click at="5">

<AdmonitionType type='important'>
That padding is not free. Both of Whisper's best-known failures start from the fixed window.
</AdmonitionType>

</v-click>

---
layout: section
title: What breaks
slide_info: true
---

# Part 5

## What Breaks, and What It Buys

Hallucination, long audio, and the argument about scale

---
layout: top-title
color: light
align: lt
title: Two failures
slide_info: true
---

:: title ::

# Two Failures From One Window

:: content ::

<img src="./images/lec9_fail.png" class="w-full" style="max-height: 250px; object-fit: contain;" />

<div class="text-sm">

Long audio is cut into windows and decoded one window at a time, so a word on a boundary can be lost or repeated and the timestamps drift. On silence the decoder writes what such audio usually says. Koenecke et al. (2024) found hallucinated text in **1.4%** of segments and more of it for speakers with aphasia, whose speech has longer pauses. **The failure is not evenly spread**, i.e. it lands on the speakers a transcription system is most needed for.

</div>

<div class="text-xs" style="opacity: 0.55">Koenecke et al. (2024), <em>Careless Whisper: Speech-to-Text Hallucination Harms</em></div>


---
layout: top-title
color: amber-light
align: lt
title: Practice - pick a side
slide_info: true
---

:: title ::

# Practice 2: Pick a Side (6 min)

:: content ::

<div class="text-sm">

**Claim A.** The clean benchmark is the honest test. A model that scores 2.5 where the best supervised system scores 1.4 is simply a worse recognizer and the other datasets are excuses.

**Claim B.** The clean benchmark measures how well a model fits one reading style in one recording condition. The average over many datasets is the only number that predicts what you will get.

<v-clicks>

- Which claim would you defend if you were selling a captioning service?
- Which would you defend if you were publishing a paper on LibriSpeech?
- Whisper's own evidence supports B, and Whisper's authors chose what to measure. Does that weaken the evidence?
- What experiment would settle it?

</v-clicks>

</div>

<div class="text-xs" style="opacity: 0.55">The 2.5 and 1.4 in Claim A: Radford et al. (2023), Section 3.3</div>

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

- **The transducer** adds a prediction network that reads the letters so far so CTC's independence assumption goes. The grid and the sum over alignments stay, and ε changes job to stepping forward in time.
- **Causality costs accuracy.** Chunk size is where you spend it. Report latency next to WER.
- **Labels are the bottleneck.** Whisper's answer is 680,000 hours of weak web transcripts, which are filtered hard. The filtering is the contribution; the architecture is a plain encoder-decoder.
- **The task is a token.** One decoder transcribes, translates, identifies the language and emits timestamps.
- **The 30-second window** causes hallucination on silence and trouble on long audio, and the harm is not spread evenly across speakers.

</div>

<AdmonitionType type='important'>
Reading: Radford et al. (2023), <em>Robust Speech Recognition via Large-Scale Weak Supervision</em>, Sections 2 and 3.3, and Graves (2012), Section 2, for the prediction network only. Be ready to argue whether a benchmark score or an average over many datasets is the honest number.
</AdmonitionType>

---
layout: section
title: Questions
class: text-center
slide_info: true
---

# Learn More

[Course Homepage](https://github.com/m-fakhry/DSAI-456-Speech) · [Radford et al. (2023): Whisper](https://arxiv.org/abs/2212.04356) · [Graves (2012): Sequence Transduction with RNNs](https://arxiv.org/abs/1211.3711) · [Koenecke et al. (2024): Careless Whisper](https://arxiv.org/abs/2402.08021) · [Noroozi et al. (2023): Stateful Conformer](https://arxiv.org/abs/2312.17279) · [OpenAI Whisper code](https://github.com/openai/whisper) · [HuggingFace Audio Course: Whisper](https://huggingface.co/learn/audio-course/chapter5/introduction)
