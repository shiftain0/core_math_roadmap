# From Foundations to Frontier: Math Roadmap.

## The principles behind every phase

- **Understand, don't memorize.** If you can't rebuild a formula from scratch, you don't own it yet.
- **Chase "why," not just "how."** The reason a technique works is usually worth more than the technique.
- **Extreme practice means productive struggle.** Give a hard problem real hours — sometimes days — before you look at a solution. That fight is where the strength comes from.
- **Depth beats speed.** Skipping ahead to feel advanced creates gaps that collapse later, almost always right when you need that exact piece.
- **Build, don't just read.** Code it. Re-derive it on paper. Apply it to a toy problem. Nothing is learned until you've used it.
- **Keep a proof journal.** Write your own solution in full before checking anyone else's. Revisit the ones that beat you a month later — you'll be shocked how much easier they've become.

## Run this in parallel, starting now: learn to code

Every branch of this roadmap needs programming, so don't wait for "enough math" to start.

- **Python** first — clean syntax, and it's the native language of AI/data work (NumPy, SciPy, Matplotlib, PyTorch later).
- *Automate the Boring Stuff with Python* by Al Sweigart — free online, genuinely fun for a beginner.
- The habit that matters most: **implement every math idea you learn.** Learned matrix multiplication? Code it by hand before you ever call a library function. Learned a proof technique? Write a brute-force checker for small cases.
- Later, in Track C (low-level computing), you'll add C — that's where "how a computer actually works" lives.

## Quick map

| Phase | Focus | Rough duration | Anchor resource |
|---|---|---|---|
| 1 | Arithmetic & number sense | 3–9 mo | AoPS *Prealgebra* |
| 2 | Algebra + Euclidean geometry | 9–18 mo | AoPS *Intro to Algebra* & *Intro to Geometry* |
| 3 | How to prove things | 4–8 mo | Velleman, *How to Prove It* |
| 4 | Calculus, rigorously | 8–14 mo | Spivak, *Calculus* |
| 5 | Linear algebra | 5–8 mo | Axler, *Linear Algebra Done Right* |
| 6 | Probability + multivariable calc | 6–10 mo | Blitzstein & Hwang, *Introduction to Probability* |
| 7 | Real analysis | 8–14 mo | Abbott, *Understanding Analysis* → Rudin |
| 8 | Abstract algebra | 6–10 mo | Pinter → Dummit & Foote |

Durations assume consistent, serious study — they'll stretch or shrink depending on your pace, and that's fine. **You don't need to finish the whole spine before touching AI or physics.** Tracks A and B can start in a lighter, applied form as soon as Phase 5–6 are solid. Phases 7–8 don't "unlock" those fields so much as make your understanding of them much deeper.

---

## Phase 1 — Arithmetic & Number Sense

**Goal:** total fluency — fractions, decimals, percentages, ratios, negatives, order of operations — without leaning on a calculator, and the habit of asking *why* even here (why does a negative times a negative make a positive? why does "flip and multiply" work for dividing fractions?).

If you're already past this, don't force it — skim, self-test with the practice problems, and move on the moment it feels easy.

**Resources:**
- *Prealgebra* by Rusczyk, Patrick & Boggess (Art of Problem Solving) — the best-written book at this level; explains the *why* behind every rule instead of just the rule.
- *Basic Mathematics* by Serge Lang — builds rigor early, from a serious mathematician.
- Khan Academy (Arithmetic → Pre-Algebra) — free video and practice for anything shaky.

**Ready for Phase 2 when:** you can solve arbitrary fraction/percentage/ratio word problems without hesitation, and explain *why* each step works — not just perform it.

## Phase 2 — Algebra & Euclidean Geometry

**Goal:** fluent symbolic manipulation, plus your first real exposure to formal proof. Geometry is historically the gateway into proof for most mathematicians, because you can literally see what you're proving.

**Resources:**
- *Introduction to Algebra* (AoPS) — algebra taught with real reasoning, not just recipes.
- *Introduction to Geometry* (AoPS) — Euclidean geometry with actual proofs.
- *Euclid's Elements* — read alongside, to see where axiomatic proof started (freely available online, or the Green Lion Press edition).
- *Geometry Revisited* by Coxeter & Greitzer — for when you want harder, more elegant problems.

**Ready for Phase 3 when:** you've written proofs of real geometry theorems yourself — not just followed someone else's.

## Phase 3 — How to Prove Things

**Goal:** the single most important transition in this whole roadmap. Explicit training in proof technique — direct proof, contradiction, induction, contrapositive — is the meta-skill that makes every "real" math course after this readable instead of impossible.

**Resources:**
- *How to Prove It* by Daniel Velleman — the standard text for exactly this transition.
- *Book of Proof* by Richard Hammack — free PDF, used in many university intro-to-proof courses, a great complement to Velleman.
- *The Art and Craft of Problem Solving* by Paul Zeitz — proof technique fused with problem-solving heuristics; builds the "I can attack anything" mindset you're after.
- *Mathematics for Computer Science* by Lehman, Leighton & Meyer (MIT 6.042) — free PDF, proof + discrete math with a CS flavor, a nice bridge toward Track C later.

**Ready for Phase 4 when:** you can write a correct induction proof and a correct proof by contradiction, cold, without a template in front of you.

## Phase 4 — Calculus, Done Properly

**Goal:** not "learn to take derivatives" — understand *why* limits work, why the Fundamental Theorem of Calculus is true, what a derivative actually is underneath the shortcut rules.

**Resources:**
- *Calculus* by Michael Spivak — the classic rigorous calculus book; brutally good, proof-heavy, essentially "analysis-lite." If it's too much on day one, start with Stewart's more computational *Calculus* to build fluency first, then return to Spivak for the *why*.
- *Calculus*, Vol. 1–2, by Tom Apostol — even more rigorous, weaves in linear algebra early.
- 3Blue1Brown's *Essence of Calculus* (YouTube, free) — the best visual intuition available anywhere; watch alongside, not instead of, the books.
- MIT OpenCourseWare 18.01/18.02 — free lectures and problem sets.

**Ready for Phase 5 when:** you can derive the derivative and integral of standard functions from the limit definition, not just from memorized rules.

## Phase 5 — Linear Algebra

**Goal:** possibly the single highest-leverage subject for your stated goals — AI is, underneath everything, linear algebra plus calculus plus probability. You want real understanding of vector spaces and linear transformations, not just matrix mechanics.

**Resources:**
- *Linear Algebra Done Right* by Sheldon Axler — proof-based, conceptual, deliberately delays determinants until they're actually needed. Exactly the "why" approach you're after.
- *Introduction to Linear Algebra* by Gilbert Strang — more intuitive and applied, pairs with his legendary MIT 18.06 lectures (free on MIT OCW).
- 3Blue1Brown's *Essence of Linear Algebra* — honestly, watch this before either book.
- Practice: once you know a concept, implement it in NumPy — eigenvectors, SVD, projections. Seeing them act on real data is what makes them click.

**Ready for Phase 6 when:** you understand eigenvalues/eigenvectors well enough to explain what they *mean*, not just how to compute them.

## Phase 6 — Probability & Multivariable Calculus

**Goal:** probability done rigorously, not just coin flips — this underlies machine learning, statistical mechanics and quantum physics, and research methods in psychology alike. Multivariable calculus extends Phase 4 into higher dimensions, which is where physics and ML both actually live.

**Resources:**
- *Introduction to Probability* by Blitzstein & Hwang — the Harvard Stat 110 book, proof-based and beautifully taught; Blitzstein's lectures are free online.
- *Introduction to Probability* by Bertsekas & Tsitsiklis (MIT 6.041) — a rigorous alternative/companion.
- Continue Apostol Vol. 2, or MIT OCW 18.02, for multivariable calculus.
- *Div, Grad, Curl, and All That* by H.M. Schey — short, intuitive vector calculus, great before you hit electromagnetism in Track B.

**Ready for Phase 7 when:** you can solve a real probability problem by reasoning from first principles (not a textbook-cookbook one), and you're comfortable with partial derivatives, gradients, and multiple integrals.

## Phase 7 — Real Analysis

**Goal:** rebuild calculus from the axioms of the real numbers. This is the wall most self-learners hit — budget real time for it; it's normal for this phase alone to take 6–12 months of serious work. Push through anyway: this is where "mathematical maturity" actually solidifies.

**Resources:**
- *Understanding Analysis* by Stephen Abbott — gentler, beautifully written; do this first.
- *Principles of Mathematical Analysis* by Walter Rudin ("Baby Rudin") — the classic, harder, essential once Abbott feels comfortable.
- MIT OCW 18.100 — free lectures to go alongside either book.

**Ready for Phase 8 when:** you can prove basic theorems about continuity and convergence directly from epsilon-delta definitions, without looking anything up.

## Phase 8 — Abstract Algebra

**Goal:** groups, rings, fields — the abstract structures underneath symmetry (crucial for physics), cryptography, and a huge amount of modern math. This is also a natural branch point: pure-math-leaning learners go deep here; applied-leaning learners can treat it more lightly and move on.

**Resources:**
- *A Book of Abstract Algebra* by Charles Pinter — genuinely gentle, self-study-friendly, and cheap (it's a Dover book).
- *Contemporary Abstract Algebra* by Joseph Gallian — very readable, popular for self-study.
- *Abstract Algebra* by Dummit & Foote — the comprehensive reference you'll keep coming back to for years.

**Ready to branch when:** you understand what a group is well enough to spot one in the wild — symmetries of a shape, the integers under addition, rotations of a Rubik's cube.

---

## Now you branch: pick your research direction(s)

You don't have to choose just one — but going genuinely deep in two, while staying conversant in the others, is far more realistic than being equally expert in all four. Here's the honest reason cross-domain research works at all: **the hard part was never "learning physics" or "learning AI" — it's the mathematical maturity you now have. Every field's specific content is downstream of that, and picks up much faster once you have it.**

### Track A — Building New AI Algorithms

- *Convex Optimization* by Boyd & Vandenberghe — free PDF from Stanford; almost everything in ML is an optimization problem underneath.
- *The Elements of Statistical Learning* by Hastie, Tibshirani & Friedman — free PDF; the rigorous statistical view of ML.
- *Deep Learning* by Goodfellow, Bengio & Courville — free online (deeplearningbook.org); the standard deep learning reference.
- *Elements of Information Theory* by Cover & Thomas — for understanding *why* cross-entropy loss, compression, and attention all rhyme with each other.
- Courses: Andrew Ng's ML/Deep Learning specializations, fast.ai, Stanford CS229/CS231n/CS224n (lecture notes and assignments are public).
- Practice: implement everything from raw NumPy first — linear regression, backprop, a small neural net, eventually a Transformer — before letting yourself use a framework. Then start reading papers on arXiv and reproducing their results by hand; original ideas usually start as "what if I changed this one assumption?"

### Track B — Theoretical Physics

- *Classical Mechanics* by John Taylor, then Goldstein's *Classical Mechanics* for depth.
- *Introduction to Electrodynamics* by David Griffiths — beautifully written, the standard.
- *Introduction to Quantum Mechanics* by Griffiths, then Sakurai's *Modern Quantum Mechanics* for real depth.
- *An Introduction to Thermal Physics* by Daniel Schroeder — statistical mechanics.
- *Mathematical Methods for Physicists* by Arfken, Weber & Harris — the bridge from pure math to physics usage.
- *The Feynman Lectures on Physics* — free at feynmanlectures.caltech.edu; read throughout for intuition, not as a primary course.
- *Nonlinear Dynamics and Chaos* by Steven Strogatz — gorgeous and intuitive, and it quietly connects to AI (dynamical systems show up in recurrent networks) and neuroscience (neural dynamics) too.
- For "new physics" specifically: you're eventually looking at general relativity (Schutz's *A First Course in General Relativity*) and quantum field theory (Peskin & Schroeder) — both need real comfort with Phase 7–8 math (differential geometry, group theory) first.

### Track C — Low-Level Computer Systems

- *The Elements of Computing Systems* ("Nand2Tetris") by Nisan & Schocken — build a working computer from logic gates up to an OS. Free course at nand2tetris.org. Nothing demystifies "how computers actually work" faster than this.
- *Computer Systems: A Programmer's Perspective* by Bryant & O'Hallaron — the standard systems textbook (CMU's famous course).
- *Operating Systems: Three Easy Pieces* — free at ostep.org, excellent and famously readable.
- *Computer Organization and Design* by Patterson & Hennessy — computer architecture.
- This connects back to Track A more than it looks: understanding how hardware actually executes computation is what lets you eventually design *efficient* new algorithms, not just correct ones.

### Track D — Computational Psychology & Neuroscience

Your most direct AI × psychology × physics-style-math bridge — and a smaller, more specialized field than the other three, worth knowing going in.

- *Computational Modeling of Cognition and Behavior* by Farrell & Lewandowsky — a real textbook on building mathematical models of how people think and decide.
- *Theoretical Neuroscience* by Dayan & Abbott — mathematical models of the brain; this book alone sits almost exactly at the intersection you're describing.
- Your Phase 6 probability work pays off directly here — a huge amount of modern cognitive modeling is Bayesian.

**And "many more":** once the spine is solid, picking up a new quantitative field later — economics, computational biology, linguistics, whatever catches your interest — is mostly a matter of learning that field's specific models. The hard, transferable skill, mathematical maturity, is already built.

## Extreme practice (this runs the whole time, not just one phase)

- **Competition math** — AMC/AIME-style problems, or Art of Problem Solving's Alcumus platform, from Phase 2 onward. Once you're through Phase 4, Putnam-style problems are a serious, worthy challenge.
- **Project Euler** (projecteuler.net) — hundreds of free problems combining math and programming; a great ongoing gauge of growth.
- **200 Puzzling Physics Problems** by Gnädig & Honyek, once you're into Track B — deceptively hard, excellent for real physical intuition.
- **Pólya & Szegő's *Problems and Theorems in Analysis*** — legendary and brutal, exactly what "extreme practice" means once you're deep into Phase 7.
- The rule underneath all of these: **give every hard problem real time before looking at a solution**, then write your own solution in full, in your own words, before reading anyone else's.

## How long will this actually take, honestly?

Phases 1–8 (the spine) run roughly **4–7 years** of serious, consistent study starting from your stated level — comparable to an undergraduate math major's pace, just self-directed. Going deep in a track after that is another **2–5+ years** each, though useful, applied competence in a track — enough to build real things, not just publish research — comes sooner than "true depth" does.

Original research contributions typically show up **8–12+ years** into a serious math/science journey, and for most people that happens during or after some form of formal study — not because self-study can't get you there, but because research (especially in physics) usually needs mentorship, collaborators, and community that's hard to fully replace alone. Self-study *before* that point still makes you a genuinely formidable student the moment you do formalize — a real, valuable outcome on its own, even if you never go further.

## How to actually use this document

- A phase isn't "done" when you've read the book — it's done when you can solve problems you haven't seen before using it, without help.
- Revisit earlier phases on purpose. Linear algebra means more once you've used it in ML; calculus means more once you've done real analysis. Understanding isn't a straight line.
- Find community — Math Stack Exchange, r/math, AoPS forums, ML/physics Discord servers. Self-study doesn't have to mean alone.
- Write things up as you go: proofs, implementations, small explanations. It's the best way to know if you actually understood something, and it becomes a real portfolio over time.

## One last thing

You said you want to be unstoppable — not for school, just for math itself. That's the right motivation for this path; it's too long to sustain on grades or gold stars alone. Chase the "why" relentlessly, let problems beat you for a while before you cave and check the answer, and revisit this document in a year. You'll be amazed how different it looks once you're inside it.
