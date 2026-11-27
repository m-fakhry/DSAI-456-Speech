---
layout: section
title: Causality and the transducer
---

# Part 4

## Causality and the Transducer

Masks, chunks, delay, and what a prediction network adds

---
layout: top-title
color: light
align: lt
title: Causal masks
---

:: title ::

# Causal Masks: Reading Only the Past

:: content ::

<img src="./images/lec8_masks.png" class="w-full" style="max-height: 230px; object-fit: contain;" />

<div class="text-sm">

Live captioning cannot wait for the end of the sentence. Two changes make the encoder causal. Attention gets a **mask**. The depthwise convolution only reaches left. Accuracy drops, because the right context was doing real work.

</div>

<div class="text-xs" style="opacity: 0.55">Noroozi et al. (2023), <em>Stateful Conformer with Cache-based Inference</em></div>

---
layout: top-title
color: light
align: lt
title: Chunks and delay
---

:: title ::

# Chunks and Delay

:: content ::

<img src="./images/lec8_latency.png" class="w-full" style="max-height: 215px; object-fit: contain;" />

<div class="text-sm">

Chunked attention is the middle ground. The encoder waits for a block of frames, attends inside the block and to a cached window on the left, then emits. Bigger chunks read more context and make the speaker wait longer. **You pick a point on this curve and defend it.**

</div>

<div class="text-xs" style="opacity: 0.55">Noroozi et al. (2023), <em>Stateful Conformer with Cache-based Inference</em></div>

<!--
The curve is a shape, not measured data, so the axes carry no numbers. CLO 6 asks for accuracy-latency trade-offs: a team that builds a live demo reports a latency number next to the WER.
-->

---
layout: top-title
color: light
align: lt
title: The transducer
---

:: title ::

# The Transducer

:: content ::

<img src="./images/lec8_rnnt.png" class="w-full" style="max-height: 215px; object-fit: contain;" />

<div class="text-sm">

<v-clicks>

- CTC does not know what it has already written. The **RNN-T** adds a **prediction network**, which reads the letters so far and never sees the audio. It is a language model inside the recogniser.
- A **joint network** adds the two outputs and scores the letters plus ε.
- The alignments live on a grid of time against letters. ε steps right. A letter steps up.
- The blank and the sum over alignments are the same as in CTC. The independence assumption is gone.

</v-clicks>

</div>

<div class="text-xs" style="opacity: 0.55">Graves (2012), <em>Sequence Transduction with RNNs</em></div>

<!--
No lattice arithmetic here on purpose. The forward recursion over this grid is Graves (2012), Section 2, and it is O(TU). Examinable: why the prediction network removes conditional independence, and why it costs memory.
-->

---
layout: top-title
color: light
align: lt
title: Three heads
---

:: title ::

# One Encoder, Three Heads

:: content ::

<img src="./images/lec8_heads.png" class="w-full" style="max-height: 165px; object-fit: contain;" />

<div class="text-sm">

| | **CTC** | **RNN-T** | **Attention decoder** |
|---|---|---|---|
| Sees its own output | no | yes, the prediction network | yes |
| Alignment | lattice over frames | grid over frames and letters | none, it attends freely |
| Live audio | yes | yes | awkward, it wants the whole clip |
| Cost of the loss | $O(UT)$ | $O(UT)$, on a much bigger tensor | no alignment to sum |

</div>

<div class="text-xs" style="opacity: 0.55">Graves et al. (2006); Graves (2012); Chan et al. (2016)</div>


<li v-click="9">A causal encoder is as accurate as a bidirectional one. <span v-click="10" class="font-bold text-red-500">False: it gives up the right context.</span></li>
<li v-click="11">The RNN-T prediction network reads the audio. <span v-click="12" class="font-bold text-red-500">False: only the letters so far.</span></li>
<li v-click="13">A CTC head and a transducer head sit on the same Conformer. <span v-click="14" class="font-bold text-green-600">True: the encoder is the same, only the head changes.</span></li>


- **A causal encoder costs accuracy.** The chunk size is where you spend it. Report latency next to WER.
- **The transducer** conditions on what it has already written, so CTC's independence assumption goes.

<AdmonitionType type='important'>
<em>Sequence Transduction with RNNs</em>, Section 2, for the prediction network only.
</AdmonitionType>


[Graves (2012): Sequence Transduction with RNNs](https://arxiv.org/abs/1211.3711) · 