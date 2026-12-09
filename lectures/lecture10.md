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
lecture: 10 - Course Recap
slide:
  disableSlideNumbers: true
  slide_info: false
---

# Speech Recognition <br> (DSAI 456)
## Lecture 10: Course Recap

**Prof. Mohamed Ghalwash**
<Email v="mghalwash@zewailcity.edu.eg" />
_Zewail City University_

:: note ::

Lecture 10, Monday 7 December 2026.

---
layout: top-title-two-cols
color: sky-light
columns: is-6
align: l-lt-lt
title: Foundations
---

:: title ::

# 1 · Foundations &nbsp;<span class="text-base font-normal opacity-50">signals, spectrogram, MFCC</span>

:: left ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-4 py-2 text-sm">

**The job**: turn a continuous pressure wave into a sequence of fixed-size vectors a model can read.

</div>

<div class="mt-2 text-xs leading-relaxed">

- **Sampling**: $f_s$ fixes the ceiling: nothing above $f_s/2$ survives, and what is above comes back as **aliasing**. Quantization sets the noise floor.
- **Framing**: speech is stationary only for a moment, so cut 25 ms frames every 10 ms. A **Hamming window** limits **spectral leakage**.
- **Spectrum**: the DFT gives magnitudes per bin; stacked over time, the **spectrogram**. The window length is a **trade-off**: longer sharpens frequency, blurs time.
- **Mel + log**: the **filterbank** pools bins the way hearing does; the **log** compresses the dynamic range.
- **MFCC**: the **DCT** decorrelates the mel bands, **deltas** add motion.

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Lectures 2 and 3 &nbsp;·&nbsp; J&M Ch. 15.4–15.6

</div>

:: right ::

<img src="./images/lec3_stages.png" class="w-full" style="height: 215px; object-fit: contain;" />

<div class="mt-2 rounded-xl border border-emerald-300 bg-emerald-50 px-4 py-2 text-sm">

**The takeaway** — one 2-second clip becomes a $198 \times 39$ array. Everything after it sees only this: $X = x_1 \ldots x_T$.

</div>

---
layout: top-title-two-cols
color: amber-light
columns: is-6
align: l-lt-lt
title: HMM
---

:: title ::

# 2 · Alignment and the HMM &nbsp;<span class="text-base font-normal opacity-50">forward and Viterbi</span>

:: left ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-4 py-2 text-sm">

**The problem**: $T$ frames, $U$ labels, $T \gg U$, and nobody tells you which frame belongs to which label.

</div>

<div class="mt-2 text-xs leading-relaxed">

- **How bad**: a word of $P$ states over $T$ frames has $\binom{T-1}{P-1}$ alignments: about $1.4 \times 10^{15}$ for 300 frames and 9 states.
- **The model**: an HMM $\lambda = (\pi, A, B)$ makes the alignment a **hidden state sequence**, under two assumptions: the next state depends only on the current one, the frame only on its state.
- **Forward, $\Sigma$**: sum over every path on a trellis in $O(N^2T)$, because paths share their beginnings. Answers *how well this model explains the audio*.
- **Viterbi, max**: same recursion with $\max$ and backpointers $\psi$. Answers *which path*; with a known transcript, **forced alignment**.

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Lectures 4, 5 and 6 &nbsp;·&nbsp; Rabiner (1989)

</div>

:: right ::

<img src="./images/lec5_sum_vs_max.png" class="w-full" style="height: 205px; object-fit: contain;" />

<div class="mt-2 rounded-xl border border-rose-200 bg-rose-50 px-4 py-2 text-sm">

**Sum and max answer different questions.** Word B wins on the **total** over its ten paths, but word A wins on the **single best** path. Use the forward algorithm to recognize, Viterbi to align.

</div>

---
layout: top-title-two-cols
color: amber-light
columns: is-6
align: l-lt-lt
title: GMM
---

:: title ::

# 3 · The GMM &nbsp;<span class="text-base font-normal opacity-50">scoring a continuous frame</span>

:: left ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-4 py-2 text-sm">

**The gap**: $B$ was a table of symbol probabilities, but a real frame is a 39-D vector. It needs a **density**, not a lookup.

</div>

<div class="mt-2 text-xs leading-relaxed">

- **One Gaussian** measures distance from a centre in units of $\sigma$. It is a **density**, so it can exceed 1.
- **A mixture** handles a sound said several ways: weights $c_k$ summing to 1 over several bumps.
- **EM** fits it without labels: the **E-step** gives each frame a share of each bump, the **M-step** refits from those shares.
- **Diagonal covariance** makes a 39-D bump a product of 39 one-dimensional ones.
- **Training** alternates Viterbi alignment and GMM refitting.

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Lectures 5 and 6

</div>

:: right ::

<img src="./images/lec7_gmm_hmm.png" class="w-full" style="height: 195px; object-fit: contain;" />

<div class="mt-2 rounded-xl border border-rose-200 bg-rose-50 px-4 py-2 text-sm">

**The weak link.** The GMM is shallow and hand-built, and it scores each frame in isolation. Replace it with a neural network and the same HMM machinery still runs: the **hybrid DNN–HMM**.

</div>

---
layout: top-title-two-cols
color: amber-light
columns: is-6
align: l-lt-lt
title: CTC
---

:: title ::

# 4 · CTC &nbsp;<span class="text-base font-normal opacity-50">training with no alignment at all</span>

:: left ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-4 py-2 text-sm">

**The idea**: stop fixing an alignment. Sum over all of them, and let the gradient decide.

</div>

<div class="mt-2 text-xs leading-relaxed">

- **Blank**: one extra symbol, **ε**; the network emits one label per frame, blanks included.
- **Collapse**: merge repeats, then delete blanks. Many paths collapse to the same transcript.
- **The loss**: $P(y \mid X) = \sum_{\text{paths} \to y} P(\text{path} \mid X)$, by **forward-backward** on the CTC graph: the forward algorithm's trick on a different graph.
- **Decoding**: greedy, or **prefix beam search** merging paths that collapse together, with optional **LM fusion**.
- **The cost**: outputs are **conditionally independent** given $X$, so CTC carries no language model.

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Lecture 7 &nbsp;·&nbsp; Graves et al. (2006)

</div>

:: right ::

<img src="./images/lec7_collapse.png" class="w-full" style="height: 200px; object-fit: contain;" />

<div class="mt-2 rounded-xl border border-emerald-300 bg-emerald-50 px-4 py-2 text-sm">

**No alignment and no lexicon.** The HMM needed a pronunciation and a state topology per word plus an alignment. CTC needs only the audio and its transcript.

</div>

---
layout: top-title-two-cols
color: amber-light
columns: is-6
align: l-lt-lt
title: Encoders and transducers
---

:: title ::

# 5 · Encoders and Transducers &nbsp;<span class="text-base font-normal opacity-50">what makes $h$, and what reads it</span>

:: left ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-4 py-2 text-sm">

**Two separate questions**: how do frames become representations $h_1 \ldots h_T$, and what turns those into text?

</div>

<div class="mt-2 text-xs leading-relaxed">

- **The families**: **CNN** sees a local window, **BiLSTM** walks the sequence but cannot stream, **Transformer** attends everywhere at $O(T^2)$, the **Conformer** puts convolution inside the attention block.
- **Making it practical**: **subsampling** cuts the frame rate before the costly layers; **causal or chunked masking** stops the model reading the future, which is what **streaming** needs.
- **The transducer**: encoder + a **prediction network** over labels so far + a **joint network**. The next output is conditioned on previous outputs.

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Lectures 8 and 9 &nbsp;·&nbsp; Gulati et al. (2020), Graves (2012)

</div>

:: right ::

<img src="./images/lec9_ctc_vs_rnnt.png" class="w-full" style="height: 210px; object-fit: contain;" />

<div class="mt-2 rounded-xl border border-emerald-300 bg-emerald-50 px-4 py-2 text-sm">

**One arrow is the whole difference.** CTC scores each letter from the audio alone. The transducer lets each letter also read the letters already emitted.

</div>

---
layout: default
title: The whole course in one picture
---

<div class="h-full flex flex-col justify-center px-1 pt-0 pb-1">

<div class="text-base font-bold text-center leading-tight" style="color:#2E7BD6">Everything, in One Picture</div>

<img src="./images/rev_bigpicture.png" class="w-full" style="height: 470px; object-fit: contain;" />

<div class="text-xs text-center opacity-70 -mt-1">

Foundations make $X$. The alignment problem is what every model after it answers, and both families answer with $\Sigma$ to train, $\max$ to decode.

</div>

</div>

---
layout: section
title: Questions
class: text-center
---

# Learn More

[Course Homepage](https://github.com/m-fakhry/DSAI-456-Speech)