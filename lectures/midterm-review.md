---
theme: neversink
layout: cover
colorSchema: light
routerMode: hash
# transition: slide-left
title: Speech (DSAI 456)
author: Mohamed Ghalwash
year: Fall 2026-2027
venue: Zewail City
class: 'text-center'
mdc: true
lecture: Midterm Review
slide:
  disableSlideNumbers: true
  slide_info: false
---

# Speech Recognition <br> (DSAI 456)
## Midterm Review

**Prof. Mohamed Ghalwash**
<Email v="mghalwash@zewailcity.edu.eg" />
_Zewail City University_

:: note ::

Midterm review, Monday 7 December 2026.

---
layout: top-title
color: sky-light
align: lt
title: Today
---

:: title ::

# What This Review Is For

:: content ::

Each slide holds the question, the answer that earns full marks, the marks split, and where in the lectures the answer lives.

<div class="grid grid-cols-3 gap-4 mt-4">

<div class="rounded-xl border border-slate-200 bg-slate-50 px-4 py-3">

**QA** · 3 points

The alignment problem: writing alignments, counting them, and what the count implies.

</div>

<div class="rounded-xl border border-slate-200 bg-slate-50 px-4 py-3">

**QH** · 4 points

HMMs: scoring one path, the earliest frame, and why a path is impossible.

</div>

<div class="rounded-xl border border-slate-200 bg-slate-50 px-4 py-3">

**QV** · 5 points

Viterbi: the full trellis, the greedy trap, and forced alignment.

</div>

</div>

<div class="mt-4">

<!-- Every worked example uses **Group A**'s numbers. Each question ends with a table of all four groups, so you can check your own paper. -->

</div>

<AdmonitionType type='important'>
The exam said: in all questions except Q1, <strong>show all the steps</strong>. A correct final number with no steps did not earn full marks. A wrong number with correct steps earned most of them, if not all.
</AdmonitionType>

---
layout: top-title
color: light
align: lt
title: How marks were given
---

:: title ::

# How the Marks Were Given

:: content ::

<div class="grid grid-cols-2 gap-5 mt-2">

<div class="rounded-xl border border-emerald-200 bg-emerald-50 px-5 py-4">

**Earns marks**

- the formula written before the numbers
- every factor shown, one line per step
- a reason that names $\pi$, $A$ or $B$
- the counting argument, then the number

</div>

<div class="rounded-xl border border-rose-200 bg-rose-50 px-5 py-4">

**Earns nothing**

- numbers with no formula
- a single final value
- the question restated in other words
- the number alone

</div>

</div>

<div class="mt-5 rounded-xl border border-sky-200 bg-sky-50 px-5 py-4">

**Name the object you are using**: write $a_{12} = 0.4$, not "the transition".

</div>

---
layout: section
title: Q3
---

# Question A

## The Alignment Problem

3 points · parts (a), (b), &#40;c&#41;

---
layout: top-title
color: light
align: lt
title: Q3 - setup
---

:: title ::

# QA: The Alignment Problem

:: content ::

<div class="rounded-xl border border-slate-300 bg-slate-50 px-5 py-4">

An utterance has $T = 6$ frames, and its transcript is the phone sequence **/k æ t/**. An alignment gives every frame one phone label.

</div>

<div class="grid grid-cols-3 gap-4 mt-5">

<div class="rounded-xl border border-sky-200 bg-sky-50 px-4 py-3 text-center">

**monotonic**

the labels stay in order

</div>

<div class="rounded-xl border border-sky-200 bg-sky-50 px-4 py-3 text-center">

**complete**

no frame is left out

</div>

<div class="rounded-xl border border-sky-200 bg-sky-50 px-4 py-3 text-center">

**non-empty**

every phone gets at least one frame

</div>

</div>

<div class="mt-5">

These three rules are the whole question. Each of the three parts is one of them applied again.

</div>

---
layout: top-title-two-cols
color: amber-light
columns: is-6
align: l-lt-lt
title: Q3 (a)
---

:: title ::

# QA: The Alignment Problem &nbsp;<span class="text-base font-normal opacity-50">part (a) of 3</span>

:: left ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-4 py-3">

**(a)** Write three valid alignments. &nbsp;·&nbsp; **1 point**

</div>

<div v-click="1" class="mt-3 rounded-xl border border-emerald-300 bg-emerald-50 px-4 py-3 text-sm">

**Answer** — any three of the ten, for example

k æ t t t t 

k k æ æ t t 

k k k k æ t

</div>

<div v-click="1" class="mt-3 rounded-xl border border-rose-200 bg-rose-50 px-4 py-3 text-sm">

**What lost marks**

- k k k k k æ — /t/ gets no frame
- k æ k æ t t — the labels go back
- five or seven frames — it must cover exactly $T = 6$

</div>



:: right ::

<img src="./images/lec4_alignments.png" class="w-full" style="height: 255px; object-fit: contain;" />

<div class="text-sm text-left opacity-70">

Same word as your paper, drawn for 12 frames: same sounds, same order, different durations.

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Where to find it: **Lecture 4**, slide "Frames to Labels"

</div>

---
layout: top-title-two-cols
color: amber-light
columns: is-6
align: l-lt-lt
title: Q3 (b)
---

:: title ::

# QA: The Alignment Problem &nbsp;<span class="text-base font-normal opacity-50">part (b) of 3</span>

:: left ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-4 py-3">

**(b)** How many valid alignments are there in total? Explain how you counted. &nbsp;·&nbsp; **1 point**

</div>

<div v-click="1" class="mt-3 rounded-xl border border-emerald-300 bg-emerald-50 px-4 py-3 text-sm">

**Answer** — an alignment is fixed by the frames where the label **switches** to the next phone. Three phones means $2$ switches, and a switch lives in one of the $T - 1 = 5$ gaps between frames, so

$$\binom{5}{2} = 10 \text{ alignments.}$$

**Marks split** — 0.5 for the argument, 0.5 for the number. A bare "10" earned half; a correct full listing earned the first half too, since the list *is* an argument.

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Where to find it: **Lecture 4**, slide "Activity 3: How Many Alignments?"

</div>

:: right ::

<img src="./images/rev_switchpoints.png" class="w-full" style="height: 215px; object-fit: contain;" />

<div v-click="1" class="mt-3 rounded-xl border border-slate-300 bg-slate-50 px-4 py-3 text-sm">

Two switches, five gaps. The two marked gaps give **k k k | æ æ | t**, and every other choice of two gaps gives one of the remaining nine alignments.

</div>

---
layout: top-title
color: light
align: lt
title: Q3 (b) - wrong counts
---

:: title ::

# QA: The Alignment Problem &nbsp;<span class="text-base font-normal opacity-50">part (b), the wrong counts</span>

:: content ::

<div class="text-sm">

| Wrong answer | Where it comes from | Why it fails |
|---|---|---|
| $3^6 = 729$ | each frame picks any phone | allows /k/ after /t/, so not monotonic |
| $6^3 = 216$ | each phone picks a frame | one frame would serve two phones |
| $3^2 * 6 = 54$ | based on $N^2 * T$ | not the running time |
| $\binom{6}{2} = 15$ | switches placed on **frames** | a switch lives in a **gap**, and there are $T-1$ of them |

</div>

---
layout: top-title-two-cols
color: amber-light
columns: is-6
align: l-lt-lt
title: Q3 &#40;c&#41;
---

:: title ::

# QA: The Alignment Problem &nbsp;<span class="text-base font-normal opacity-50">part &#40;c&#41; of 3</span>

:: left ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-4 py-3">

**&#40;c&#41;** Now $T = 100$ frames and a left-to-right model with $30$ states. How many alignments are there? What does this mean for computing $P(X \mid \lambda)$? &nbsp;·&nbsp; **1 point**

</div>

<div v-click="1" class="mt-3 rounded-xl border border-emerald-300 bg-emerald-50 px-4 py-2 text-sm">

**The count** — $29$ switches among $99$ gaps: $\ \binom{99}{29} \approx 9 \times 10^{24}$.

**The conclusion** — adding $P(X, Q \mid \lambda)$ over those is impossible. The **forward algorithm** gets the same sum on a trellis in $O(N^2 T)$ steps, because alignments share their beginnings.

**Marks split** — 0.5 for the count, where an order of magnitude was enough, 0.5 for the conclusion.

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Where to find it: **Lecture 4**, slides "Activity 3: How Many Alignments?" and "The Forward Algorithm"

</div>

:: right ::

<img src="./images/lec4_alignment_count.png" class="w-full" style="height: 235px; object-fit: contain;" />

<div class="text-sm text-left opacity-70">

The gap between the red curve and the blue one is the whole reason the forward algorithm exists.

</div>

---
layout: section
title: Q4
---

# Question H

## HMMs

4 points · parts (a), (b), &#40;c&#41;

---
layout: top-title
color: light
align: lt
title: Q4 - setup
---

:: title ::

# QH: HMMs

:: content ::

<div class="rounded-xl border border-slate-300 bg-slate-50 px-5 py-4">

A left-to-right HMM $\lambda = (\pi, A, B)$ with three states, $\pi = (1, 0, 0)$, and transitions $a_{11} = 0.6$, $a_{12} = 0.4$, $a_{22} = 0.7$, $a_{23} = 0.3$, $a_{33} = 1$. **All other entries of $A$ are $0$.** Observed: $X = (\text{L}, \text{L}, \text{H})$.

</div>

<div class="grid grid-cols-[1fr_2fr] gap-6 mt-5 items-center">

<div class="text-sm">

| $b_j(x_t)$ | L | H |
|---|---|---|
| $S_1$ | 0.9 | 0.1 |
| $S_2$ | 0.3 | 0.7 |
| $S_3$ | 0.5 | 0.5 |

</div>

<div class="rounded-xl border border-sky-200 bg-sky-50 px-5 py-4">

**Read the zeros first.** Three zeros in $A$ and two in $\pi$ carry parts (b) and &#40;c&#41; completely. Before computing anything, mark which moves the model cannot make: $S_2 \to S_1$, $S_1 \to S_3$, and any start outside $S_1$.

</div>

</div>

---
layout: top-title-two-cols
color: amber-light
columns: is-6
align: l-lt-lt
title: Q4 (a)
---

:: title ::

# QH: HMMs &nbsp;<span class="text-base font-normal opacity-50">part (a) of 3</span>

:: left ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-4 py-3">

**(a)** Compute $P(X, Q \mid \lambda)$ for $Q = S_1\, S_1\, S_2$. Show each factor. &nbsp;·&nbsp; **2 points**

</div>

<div v-click="1" class="mt-3 rounded-xl border border-emerald-300 bg-emerald-50 px-4 py-3 text-sm">

**Answer** — start, emit, then move and emit for each remaining frame:

$$P(X, Q \mid \lambda) = \pi_1\, b_1(\text{L}) * a_{11}\, b_1(\text{L}) * a_{12}\, b_2(\text{H})$$

$$= 1 * 0.9 * 0.6 * 0.9 * 0.4 * 0.7 = \mathbf{0.13608}$$

</div>

<div v-click="1" class="mt-2 rounded-xl border border-slate-300 bg-slate-50 px-4 py-2 text-sm">

**Marks split** — 1 point for the six-factor product, 1 for the value. The symbolic line alone earned half, even when the arithmetic after it was wrong.

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Where to find it: **Lecture 4**, slide "From Markov Chains to Hidden Markov Models" · **Lecture 6**, slide "Practice 1: Score One Path"

</div>

:: right ::

<img src="./images/rev_path_factors.png" class="w-full" style="height: 230px; object-fit: contain;" />

<div v-click="1" class="mt-2 rounded-xl border border-emerald-200 bg-emerald-50 px-4 py-2 text-sm">

**A five-second check.** For $T$ frames the product has $2T$ factors, here $6$. Count them before you multiply.

</div>

---
layout: top-title
color: light
align: lt
title: Q4 (a) - errors
---

:: title ::

# QH: HMMs &nbsp;<span class="text-base font-normal opacity-50">part (a), the four ways marks were lost</span>

:: content ::

<div class="text-sm">

| Mistake | What it looks like | Why it is wrong |
|---|---|---|
| **$\pi$ dropped** | $0.9 * 0.6 * 0.9 * 0.4 * 0.7$ | $\pi_1 = 1$ here, so the value is right by luck.  |
| **Emission of the wrong frame** | $a_{12}\, b_2(\text{L})$ at $t = 3$ | the emission always belongs to the **current** frame, and $x_3 = \text{H}$ |
| **Three factors instead of six** | $0.9 * 0.9 * 0.7$ | the transitions were never multiplied in |

</div>

<div class="mt-4 rounded-xl border border-sky-200 bg-sky-50 px-5 py-2 text-sm">

All are one error: treating the path as a list of states to look up in $B$, instead of a **walk** through the model. Every frame costs one move and one emission.

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Where to find it: **Lecture 6**, slide "Practice 1: Score One Path"

</div>

---
layout: top-title
color: amber-light
align: lt
title: Q4 (b)
---

:: title ::

# QH: HMMs &nbsp;<span class="text-base font-normal opacity-50">part (b) of 3</span>

:: content ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-5 py-3">

**(b)** What is the earliest frame $t$ at which the model can be in $S_3$? Explain. &nbsp;·&nbsp; **1 point**

</div>

<div v-click="1" class="grid grid-cols-[3fr_2fr] gap-4 mt-3">

<div class="rounded-xl border border-emerald-300 bg-emerald-50 px-5 py-3 text-sm">

**Answer** — $t = 3$, and three facts force it, each one from the model:

1. it **must start in $S_1$**, because $\pi = (1, 0, 0)$
2. it **cannot skip**, because $a_{13} = 0$
3. every state takes **at least one frame**

So: $S_1$ at $t = 1$, at best $S_2$ at $t = 2$, at best $S_3$ at $t = 3$.

**Marks split** — 0.5 for $t = 3$, 0.5 for the explanation.

</div>

<div class="rounded-xl border border-rose-200 bg-rose-50 px-5 py-3 text-sm">

**What lost the half mark**

Almost all of it was one sentence: *"because there are three states"*.

Right number, wrong reason, and it names neither $\pi$ nor $A$. The state count only forces $t = 3$ once you have said the model cannot skip and cannot start in the middle.

</div>

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Where to find it: **Lecture 6**, slide "Practice 3: A New Word, Three States"

</div>

---
layout: top-title
color: amber-light
align: lt
title: Q4 &#40;c&#41;
---

:: title ::

# QH: HMMs &nbsp;<span class="text-base font-normal opacity-50">part &#40;c&#41; of 3</span>

:: content ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-5 py-3">

**&#40;c&#41;** Is the state sequence $Q = S_1\, S_2\, S_1$ possible? Explain using $A$. &nbsp;·&nbsp; **1 point**

</div>

<div v-click="1" class="mt-2 rounded-xl border border-emerald-300 bg-emerald-50 px-5 py-2 text-sm">

**Answer** — no. Going from $S_2$ back to $S_1$ needs $a_{21}$, which is $0$, so $P(X, Q \mid \lambda) = 0$ for any $X$: a path is one long product, and **a single zero kills it**.

</div>

<div v-click="1" class="mt-2 text-sm">

Each group's path breaks elsewhere, but the method never changes: **find the factor that is zero, and name it**. "Not allowed in a left-to-right model" earned the first half only.

</div>

<div v-click="1" class="mt-2 text-xs">

| Group | Path | Zero factor | What it means |
|---|---|---|---|
| **A** | $S_1\, S_2\, S_1$ | $a_{21} = 0$ | never goes **backwards** |
| **B** | $S_1\, S_1\, S_3$ | $a_{13} = 0$ | never **skips** a state |
| **C** | $S_2\, S_2\, S_3$ | $\pi_2 = 0$ | must **start** in its first state |

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Where to find it: **Lecture 4**, slide "A Hidden Markov Model $\lambda = (\pi, A, B)$" · **Lecture 6**, slide "Practice 1: Score One Path"

</div>

---
layout: top-title
color: light
align: lt
title: Q4 &#40;c&#41; - group D
---

:: title ::

# QH: HMMs &nbsp;<span class="text-base font-normal opacity-50">part &#40;c&#41;, group D only</span>

:: content ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-5 py-3">

**&#40;c&#41;** Every row of $A$ sums to $1$. Explain why, using what $a_{ij}$ means. &nbsp;·&nbsp; **1 point**

</div>

<div v-click="1" class="mt-3 rounded-xl border border-emerald-300 bg-emerald-50 px-5 py-3 text-sm">

**Answer** — $a_{ij} = P(q_t = j \mid q_{t-1} = i)$, a **conditional** probability: given state $i$ now, how likely is state $j$ next.

From state $i$ the model must be in **some** state at the next frame, and staying in $i$ is one of the options. So the probabilities over all destinations $j$ add up to $1$: row $i$ is a full distribution over the next state.

</div>

<div v-click="1" class="mt-3 grid grid-cols-2 gap-4">

<div class="rounded-xl border border-slate-300 bg-slate-50 px-5 py-2 text-sm">

**Marks split** — 0.5 for $a_{ij}$ as a conditional probability, 0.5 for "it must go somewhere".

</div>

<div class="rounded-xl border border-rose-200 bg-rose-50 px-5 py-2 text-sm">

**Not an answer** — "because it is a probability distribution". That restates the claim instead of explaining it.

</div>

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Where to find it: **Lecture 4**, slide "A Hidden Markov Model $\lambda = (\pi, A, B)$"

</div>

---
layout: section
title: Q5
---

# Question V

## Viterbi Decoding

5 points · parts (a), (b), &#40;c&#41;

---
layout: top-title
color: light
align: lt
title: Q5 - setup
---

:: title ::

# QV: Viterbi Decoding

:: content ::

<div class="rounded-xl border border-slate-300 bg-slate-50 px-5 py-4">

Two states, V (voiced) and U (unvoiced). Each frame emits h (high energy) or l (low). $\pi_V = 0.6$, $\pi_U = 0.4$, and $X = (\text{h}, \text{l}, \text{h})$. This is **not a word model**, so the sequence may end in either state.

</div>

<div class="grid grid-cols-[1fr_1fr_2fr] gap-5 mt-4 items-center">

<div class="text-sm">

| $a_{ij}$ | $\to$ V | $\to$ U |
|---|---|---|
| V | 0.7 | 0.3 |
| U | 0.4 | 0.6 |

</div>

<div class="text-sm">

| $b_j(x_t)$ | h | l |
|---|---|---|
| V | 0.8 | 0.2 |
| U | 0.3 | 0.7 |

</div>

<div class="rounded-xl border border-sky-200 bg-sky-50 px-4 py-3 text-sm">

No zeros anywhere. Every move is possible, so nothing can be ruled out by inspection, and the trellis has to be filled.

</div>

</div>

<div class="mt-4 rounded-xl border border-emerald-300 bg-emerald-50 px-5 py-3">

**Write this at the top of your answer.** It is the whole method, and it costs one line.

$$\delta_1(j) = \pi_j\, b_j(x_1), \qquad \delta_t(j) = \Big[\max_i\ \delta_{t-1}(i) * a_{ij}\Big] * b_j(x_t), \qquad \psi_t(j) = \arg\max_i\ \delta_{t-1}(i) * a_{ij}$$

</div>

---
layout: top-title
color: amber-light
align: lt
title: Q5 (a)
---

:: title ::

# QV: Viterbi Decoding &nbsp;<span class="text-base font-normal opacity-50">part (a) of 3</span>

:: content ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-5 py-3">

**(a)** What is the best state sequence and its probability? Show your work. &nbsp;·&nbsp; **3 points**

</div>

<v-click>

<div class="mt-2 rounded-xl border border-emerald-300 bg-emerald-50 px-4 py-1 text-xs">

| |  | |
|---|---|---|
| **$t = 1$** (h) | $\delta_1(j) = \pi_j\, b_j(x_1)$ &nbsp;&nbsp; $\delta_1(V) = 0.6 * 0.8 = \mathbf{0.48}$ &nbsp;&nbsp; $\delta_1(U) = 0.4 * 0.3 = \mathbf{0.12}$ | no $\psi$ at the first frame |
| **$t = 2$** (l) | $\delta_2(V) = \max(\delta_1(V) * a_{VV},\delta_1(U) * a_{UV}) * b_V(l)= \max(0.48 * 0.7,\ 0.12 * 0.4) * 0.2 = \max(0.336,\ 0.048) * 0.2 = \mathbf{0.0672}$ <br> $\delta_2(U) = \max(0.48 * 0.3,\ 0.12 * 0.6) * 0.7 = \max(0.144,\ 0.072) * 0.7 = \mathbf{0.1008}$ | $\psi_2(V) = V$ <br> $\psi_2(U) = V$ |
| **$t = 3$** (h) | $\delta_3(V) = \max(0.0672 * 0.7,\ 0.1008 * 0.4) * 0.8 = \max(0.04704,\ 0.04032) * 0.8 = \mathbf{0.037632}$ <br> $\delta_3(U) = \max(0.0672 * 0.3,\ 0.1008 * 0.6) * 0.3 = \max(0.02016,\ 0.06048) * 0.3 = \mathbf{0.018144}$ | $\psi_3(V) = V$ <br> $\psi_3(U) = U$ |

</div>

</v-click>

<v-click>

<div class="mt-1 rounded-xl border border-slate-300 bg-slate-50 px-5 py-1 text-sm">

**Termination** — $P^* = \max_j\ \delta_T(j)$, &nbsp; $q_T^* = \arg\max_j\ \delta_T(j)$. &nbsp; The model may end anywhere, so take the max over both: $P^* = \max(0.037632,\ 0.018144) = \mathbf{0.037632}$, in V.

</div>

</v-click>

<div class="mt-1 text-xs opacity-60 border-t border-slate-300 pt-1">

Where to find it: **Lecture 5**, slides "The Viterbi Algorithm" and "Activity 2: Viterbi by Hand" · **Lecture 6**, slide "Practice 2: Forward and Viterbi Together"

</div>

---
layout: top-title
color: amber-light
align: lt
title: Q5 (a) - backtrace
---

:: title ::

# QV: Viterbi Decoding &nbsp;<span class="text-base font-normal opacity-50">part (a), where the third point was</span>

:: content ::

<img src="./images/rev_viterbi_trellis.png" class="w-full" style="height: 255px; object-fit: contain;" />

<div class="grid grid-cols-2 gap-5 mt-2">

<div class="rounded-xl border border-emerald-300 bg-emerald-50 px-5 py-3 text-sm">

**The backtrace** — start at the winning cell and follow $\psi$ backwards: $\psi_3(V) = V$, then $\psi_2(V) = V$. The best sequence is **V V V**, with probability $0.037632$.

</div>

<div class="rounded-xl border border-rose-200 bg-rose-50 px-5 py-3 text-sm">

**Stopping at $\delta_3$** earned 2 of 3. The question asked for the **sequence** and its probability, and a number alone is only the second of those.

</div>

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Where to find it: **Lecture 5**, slide "The Viterbi Algorithm" (backpointers) · **Lecture 6**, slide "Practice 2: Forward and Viterbi Together"

</div>

---
layout: top-title
color: light
align: lt
title: Q5 (a) - errors
---

:: title ::

# QV: Viterbi Decoding &nbsp;<span class="text-base font-normal opacity-50">part (a), what cost marks</span>

:: content ::

<div class="text-sm">

| Mistake | Why it is wrong |
|---|---|
| **$\psi$ never written** | the backpointers *are* the answer to "which sequence". Reading the path off the largest $\delta$ in each column is a different algorithm, and it can return a path the model cannot walk. |
| **Sum instead of max** | that is the forward algorithm. It answers "how likely is this model", not "which path", and the number comes out larger. |
| **$b_j(x_t)$ kept inside the max** | the emission does not depend on $i$, so it factors out: $\big[\max_i \delta_{t-1}(i) * a_{ij}\big] * b_j(x_t)$. Inside, it is not wrong, but it hides which predecessor won. |
| **Ending in a chosen state** | the paper said the sequence may end in either state, so the termination is a $\max$ over both. |

</div>

<div class="mt-4 rounded-xl border border-sky-200 bg-sky-50 px-5 py-2 text-sm">

Writing the four $\delta$ values and nothing else earned about half. **The $\max(\cdot\ ,\cdot)$ pairs are the work**, and they are what the marker reads.

</div>

<div class="mt-2 text-xs opacity-60 border-slate-300 pt-0">

Where to find it: **Lecture 6**, slide "Recap: Forward and Viterbi Side by Side" · **Lecture 5**, slide "Sum vs. Max on *salaam*"

</div>

---
layout: top-title # -two-cols
color: amber-light
columns: is-5
# align: l-lt-lt
title: Q5 (b)
---

:: title ::

# QV: Viterbi Decoding &nbsp;<span class="text-base font-normal opacity-50">part (b) of 3</span>

:: content ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-4 py-3 text-sm">

**(b)** A student ignores the transitions and picks the larger $b_j(x_t)$ at each frame. Which sequence, what probability, higher or lower? &nbsp;·&nbsp; **1 point**

</div>

<div v-click="1" class="mt-3 rounded-xl border border-emerald-300 bg-emerald-50 px-4 py-3 text-sm">

**Answer** — h: $b_V = 0.8 > b_U$ ⇒ V. &nbsp; l: $b_U = 0.7 > b_V$ ⇒ U. &nbsp; h ⇒ V. The sequence is **V U V**, a legal path, so score it as in Q4 (a):

$$0.6 * 0.8 * 0.3 * 0.7 * 0.4 * 0.8 = 0.032256$$

$0.032256 < 0.037632$, so **lower**: picking the best state frame by frame ignores what the **transitions** cost, here leaving V and coming back.

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Where to find it: **Lecture 5**, slides "Activity 1: The Fastest Route to Luxor" and "Activity 3: Bug Hunt" · **Lecture 6**, slide "Practice 3: A New Word, Three States"

</div>



---
layout: top-title-two-cols
color: amber-light
columns: is-5
align: l-lt-lt
title: Q5 &#40;c&#41;
---

:: title ::

# QV: Viterbi Decoding &nbsp;<span class="text-base font-normal opacity-50">part &#40;c&#41; of 3</span>

:: left ::

<div class="rounded-xl border border-sky-300 bg-sky-50 px-4 py-3 text-sm">

**&#40;c&#41;** The transcript of an utterance is known. How do we use Viterbi for forced alignment? &nbsp;·&nbsp; **1 point**

</div>

<div v-click="1" class="mt-2 rounded-xl border border-emerald-300 bg-emerald-50 px-4 py-2 text-sm">

**Answer**, in three steps:

1. build **one long left-to-right HMM** from the transcript: words → phones → states per phone
2. run **Viterbi** on the audio with that model
3. **backtrace**: the best path says which frames belong to which phone, giving every phone a start and an end

</div>

<div class="mt-2 text-xs opacity-60 border-t border-slate-300 pt-2">

Where to find it: **Lecture 5**, slide "Forced Alignment"

</div>

:: right ::

<img src="./images/lec5_forced_alignment.png" class="w-full" style="height: 165px; object-fit: contain;" />

<div v-click="1" class="mt-2 rounded-xl border border-rose-200 bg-rose-50 px-4 py-2 text-sm">

**Earned nothing** — "Viterbi finds the best path, which is the alignment." That is a definition, not a procedure. The marks were in **building the model** and in **what the backtrace gives you**.

</div>

---
layout: section
title: Questions
class: text-center
---

# Learn More

[Course Homepage](https://github.com/m-fakhry/DSAI-456-Speech) 
