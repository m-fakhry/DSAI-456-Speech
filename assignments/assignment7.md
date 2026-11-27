# Assignment 7

Due Dec 11th. Graded.

### Reading:

[Graves et al. (2006), _Connectionist Temporal Classification_](https://www.cs.toronto.edu/~graves/icml_2006.pdf), Sections 3 and 4; [Hannun (2017), _Sequence Modeling with CTC_](https://distill.pub/2017/ctc/).

### Implementation

Use the scores from Lecture 7, Activity 3: three frames over the symbols (ε, s, a), with $p_1 = (0.2, 0.7, 0.1)$, $p_2 = (0.5, 0.2, 0.3)$ and $p_3 = (0.2, 0.1, 0.7)$.

1. **Collapse.** Write `collapse(path)` that merges repeats first, then removes the blanks. Check it on ε s ε a ε, s s ε s and a ε a. Then write `all_paths(symbols, T)` that lists every alignment of length $T$ and keep the ones that collapse to **sa**. You must get the five paths of Activity 3, and their scores must add up to 0.56.

2. **Forward recursion.** Write `ctc_forward(p, y)` in NumPy, in the **log domain** (use `scipy.special.logsumexp`), that builds the rows $z = \varepsilon$ s $\varepsilon$ a $\varepsilon$ and returns the whole lattice of $\log \alpha_t(j)$. Use the two cases from the lecture, and remember the two start rows and the two end rows.
   - Run it on the Activity 3 scores and check that the end equals your Task 1 sum. Print the lattice and compare it with the 15 cells you filled in Practice 1.
   - Compare with `torch.nn.CTCLoss(blank=0, reduction="none")`, which returns $-\log P(y \mid X)$. Mind that it takes **log** probabilities and the shape (T, N, C).
   - Score the transcript **ss** with the same three frames. What do you get, and why?

3. **Which is bigger?** Write `greedy(p)` that takes the best symbol in each frame and collapses the result.
   - Report the greedy path, its score, and the share it carries of $P(\text{sa} \mid X)$.
   - Now make $T = 8$ random score columns over (ε, s, a) with a fixed seed. For each of the transcripts **sa**, **as**, **sas** and **ss**, report $-\log P(y \mid X)$ from your forward recursion. Which transcript wins? Does greedy decoding return that same transcript? Explain the disagreement, if any, in one sentence.

4. **Explore.** Open `lectures/public/ctc.html` (CTC Lab) from the course repository in your browser. Find a set of scores where greedy decoding and the summed score pick **different** transcripts, and one where a double letter is lost because there is no ε between its copies. Report the scores and both outputs for each case, and explain in two sentences what the blank is doing.

Submit one notebook.
