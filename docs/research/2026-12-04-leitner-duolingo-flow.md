# Leitner, Duolingo, and what makes repetition feel like flow

## Question

What does the Leitner system actually do, how did Duolingo move past it, and which parts of Duolingo's scheduling, content flow, and engagement design are worth copying in a conversational tutor that teaches for understanding rather than vocabulary drill?

Scope: spacing and retrieval evidence, Duolingo's published research and engineering writing, their efficacy studies, and the independent critique.
The last section is a concrete, small change set for `skills/teach/SKILL.md` and the review queue.

## 1. What the Leitner system actually is

Sebastian Leitner published the system in 1972 in *So lernt man lernen* ("How to learn to learn").
It is a physical card box with five compartments.
A card starts in compartment 1.
Recall it correctly and it moves one compartment forward; miss it and it goes back to compartment 1.
Each compartment is reviewed less often than the one before.

The detail most retellings drop: in the original, the review schedule was governed by the physical size of the compartments, which were 1, 2, 5, 8 and 14 cm deep.
You did not review on a calendar.
You reviewed compartment 1 when it filled up, then moved cards forward or back.
The familiar "box 1 daily, box 2 every 3 days, box 3 every 5 days" version is a modern simplification, not the 1972 method.

Three properties matter more than the box metaphor:

1. **State is coarse.** An item's history collapses to one integer.
2. **Intervals are implicit.** Nothing computes a due date; the box determines the rhythm.
3. **Failure is expensive.** A miss from the top box sends the item all the way back, discarding everything learned about it.

Leitner's own framing was about rationalising study effort, not about memory science, which barely existed in a usable form at the time.
The method is a good UI for spacing, and a weak model of memory.

## 2. What the spacing evidence supports, and what it does not

The spacing effect is one of the most replicated findings in learning research.
Ebbinghaus documented it in 1885, and the modern meta-analytic picture is stable.

Cepeda et al. (2006) synthesised 317 experiments from 184 articles and found a robust benefit for distributed over massed practice.
Cepeda et al. (2008) then mapped the shape of the effect over real retention intervals using more than 1,350 participants.
Final recall rose as the gap between study sessions increased, peaked, then fell.
The optimal gap scaled with how long the material needed to be retained: roughly 20-40% of a one-week retention interval, falling to about 5-10% of a one-year interval.
The common rule of thumb is 10-20% of the target retention horizon.

Two consequences follow, and both cut against a naive Leitner ladder:

- **There is no universal interval.** The same item deserves a 1-day gap if it must survive a week, and a 3-week gap if it must survive a year.
- **Longer is not automatically better.** Past the optimum, retention declines. "Just keep widening the interval" is wrong.

The other pillar is retrieval.
Karpicke and Roediger (2008) had students learn Swahili-English pairs, then either restudy or re-test items after a correct recall.
A week later, students who were repeatedly tested recalled about 80% of pairs; students who dropped items from testing recalled 36% and 33%, even though they had restudied everything.
Repeated study after a successful recall produced no measurable benefit.
That is the strongest single argument that a review queue must ask the learner to produce an answer, not re-read the explanation.

Interleaving is the third piece, and it is more conditional than the other two.
Brunmair and Richter (2019) meta-analysed 59 studies and found a moderate overall interleaving effect (Hedges' *g* = 0.42).
The effect was small for mathematics (*g* = 0.34) and ambiguous for expository text.
For word-like materials, blocking actually beat interleaving (*g* = -0.39).
The beneficial case is discriminating between similar categories: interleave when the learner must tell two confusable things apart, not as a default shuffle.

The last relevant idea is "desirable difficulty" (Bjork and Bjork).
Conditions that make practice feel harder and slower often improve long-term retention, while conditions that make it feel fluent often do not.
Learners are systematically bad at noticing this: Karpicke and Roediger found students' predicted recall was uncorrelated with actual recall.

So the design goal is not "make practice feel smooth."
It is "make practice land at the edge of what the learner can currently do, and make the feedback fast enough that the struggle is productive."

## 3. How Duolingo replaced Leitner: half-life regression

Duolingo launched in 2012 with Leitner-like skill strength meters.
By 2016 the company had concluded the meters did not reflect what learners actually knew, and users complained about exactly that.

Settles and Meeder (2016) introduced half-life regression (HLR) as the replacement.
The model assumes an Ebbinghaus forgetting curve:

```text
p(recall) = 2^(-Δ / h)
```

where Δ is time since last practice and *h* is the item's half-life in the learner's memory.
Instead of a hand-set box, the half-life is predicted from features:

```text
ĥ = 2^(Θ · x)
```

The feature vector includes word identity, exercise type, learner history, lag time, and how often the word was seen and answered correctly.
The weights are fit on real review logs.
Pimsleur's fixed schedule and Leitner's box ladder are both special cases of this equation with hand-picked weights, which is the cleanest way to see what Leitner is: a very small, fixed model.

Results on 12.9 million student-word traces:

| Model | MAE (lower better) | AUC |
|---|---|---|
| HLR | **0.128** | 0.538 |
| Leitner | 0.235 | 0.542 |
| Pimsleur | 0.445 | 0.510 |
| Logistic regression | 0.211 | 0.513 |
| Constant baseline | 0.175 | - |

HLR cut prediction error by about 45% against Leitner and by about 71% against Pimsleur.
In an operational user study, deploying it increased daily engagement by 12%.

Two findings in that paper are more useful than the headline numbers.

First, the authors report that lexeme-specific features overfit and seemed to hurt the learner experience.
A word-level model can be worse than a coarser model of the learner's skill.
More granularity is not automatically better.

Second, the model's weights were interpretable: rare words, irregular forms, and complex grammar got shorter half-lives.
The system learned which material is intrinsically hard, rather than assuming every item is equally difficult.
That is the main thing a box ladder cannot express.

Current status: the 2016 pages do not promise HLR still runs unchanged today.
Duolingo's later writing attributes scheduling to "Birdbrain" plus a separate vocabulary model, and a 2026 workshop paper revisits HLR as a reference point for explainable scheduling.
Treat HLR as the documented design lineage, not as a claim about the current production stack.

## 4. Birdbrain: difficulty at the edge of ability

Birdbrain is Duolingo's student model for exercise difficulty, described publicly from 2020 onward.
It predicts the probability that a specific learner answers a specific exercise correctly.
The first version used a logistic model inspired by item response theory: one parameter for learner ability, one for exercise difficulty, where exercise difficulty is the sum of its component features.
Every completed exercise performs one step of stochastic gradient descent on the relevant parameters, so the model updates online and trains nightly at scale.

The product behaviour is the interesting part.
If a learner is getting everything right, the session generator serves items the model thinks they have roughly a 70% chance of getting right.
If they are missing a lot, it serves easier items.
The target is not 100% success; it is a calibrated band where the learner is usually right but not always.

The theoretical anchor is the "Eighty Five Percent Rule" (Wilson et al., 2019).
For a broad class of stochastic gradient descent learners, the fastest learning occurs at about 15.87% error, i.e. 85% accuracy.
Duolingo's whitepaper cites the adjacent ideas instead: Vygotsky's zone of proximal development and Bjork's desirable difficulty.
The 85% figure is a machine-learning result, demonstrated on artificial and biologically plausible networks, not a proven human classroom optimum.
It is best used as a directional heuristic: aim for high but imperfect success, and adjust.

Duolingo also does something simpler and cheaper than Birdbrain: on a mistake, it gives a hint, then resurfaces an exercise targeting the same concept at the very end of the lesson.
That single loop, immediate correction followed by a delayed same-session retry, is where most of the perceived "flow" comes from.
It converts an error into a second chance instead of a verdict.

## 5. How Duolingo sequences content

The Duolingo Method whitepaper (2023) names five principles: learn by doing, learn in a personalized way, focus on what matters, stay motivated, feel the delight.
The sequencing rules underneath them are concrete:

- **Bite-sized lessons.** Short enough to start without negotiation. This is a motivational design choice as much as a cognitive-load one.
- **Recognition before production.** Within a unit, earlier exercises ask the learner to recognise a word; later ones require typing or speaking it.
- **Implicit pattern first, explicit rule second.** Lessons are built so learners notice patterns through varied examples; grammar tips are a supplement for concepts that can be stated concisely.
- **Adaptive difficulty within a lesson, not just between lessons.** The session generator picks from a pool of candidate exercises using predicted success probability.
- **Mistake resurfacing at lesson end**, as above.
- **A linear path with gating.** Duolingo's older "Tree" let learners complete only the first level of a skill and move on. The company says this let people advance quickly but left gaps that surfaced later, so the Path made progression more sequential.
- **Separate review surface.** Personalized practice sessions resurface previously seen content when the model thinks it is due, distinct from new-content lessons.

The curriculum is aligned to CEFR, so "what to teach next" is externally constrained rather than invented by the model.
That matters: adaptivity operates inside a fixed, standards-based scope and sequence, not over an open corpus.

The flow, in one line: a fixed spine, adaptive difficulty on each rung, and a deliberate error loop that ends the session on a success.

## 6. The engagement layer

This is where Duolingo is most imitated and least understood.
The mechanics are real and their measured effects are real. They are also explicitly business mechanics.

**Streaks.**
Duolingo reported that learners who reach a 7-day streak are 2.4 times more likely to return the next day than learners without one.
Separating the streak from the daily goal (one lesson extends the streak, regardless of goal) increased Day-14 retention by 3.3%, daily active learners by 1%, and the share of daily learners on a streak by 10.5% within 20 days.
A "Weekend Amulet" that lets learners preserve a streak over a weekend produced a 4% higher return rate a week later and 5% fewer lost streaks.
Duolingo's own conclusion was that letting people take a break made them do more in the long run.

**Loss aversion is a double-edged tool.**
The old Hearts system removed a heart per mistake, and five mistakes ended the lesson for free users.
Duolingo's own retrospective concedes the flaw: beginners were twice as likely to run out of hearts mid-lesson, meaning the learners who most needed practice got the least of it.
In 2025 Hearts were replaced by Energy, which drains per exercise regardless of correctness and refills for correct streaks.
Duolingo's investor letter reports increased DAUs, median learning time, and subscriber conversion from the change, which is a rare triple.
Free-user reaction was substantially negative, with complaints that even perfect lessons now run out and that the system pushes subscription.
Both things are true: Energy is better for beginners and better for the business, and it is still a pacing mechanism that limits free learning.

**Social and competitive layers**: leagues, XP, friend quests, badges.
Independent qualitative work documents "gamification misuse": learners optimising for XP or streak maintenance rather than learning, including choosing easy activities to preserve a streak.
That is the predictable failure mode of any points economy.

**What is actually evidence-backed here**: frequent short sessions, immediate feedback, and a visible progress signal.
**What is not**: the specific point economies, league structures, and loss-framed mechanics.
Those are engagement engineering, and the learning evidence does not endorse them.
Duolingo's own data shows the tension: time on app correlates weakly with proficiency gains, and learners who binge are more likely to abandon.

For a tutor whose job is understanding, the transferable part is the habit scaffolding, not the casino.

## 7. Efficacy: what the studies actually show

Duolingo funds and staffs most of its own efficacy research, often with external co-authors.
That does not make it invalid, but it changes how much weight to give each claim.

**Reading and listening.**
Jiang et al. (2021, *Foreign Language Annals*) tested 225 US adults with little prior Spanish or French who used Duolingo as their only tool.
After the first five units they reached Intermediate Low in reading and Novice High in listening on ACTFL, comparable to university students after four semesters, in roughly half the time.
A follow-up report with 340 learners after seven units found Intermediate Mid/High reading and Intermediate Low listening, comparable to five semesters.

**Speaking.**
A 2021 report found beginner-level learners scored at or above beginner level on speaking tests, and a 2024 study of 48 learners over three months and about 27 hours found significant gains across receptive and productive measures, including speaking and writing.

**Usage patterns.**
Sudina and Plonsky (2024) ran a six-month natural experiment with 287 learners.
Total minutes of app exposure correlated with written but not oral proficiency gains.
Frequency and curriculum-oriented measures (lessons completed, level reviews) were more dependable correlates than raw time.
In the earlier efficacy study, correlations between usage and gains were tiny (ρ ≈ .01-.14).
Translation: what you complete matters more than how long you sit there, and Duolingo time is a weak proxy for learning.

**Limitations to keep in view:**

- Most designs are cross-sectional or self-selected; there is little random assignment to Duolingo versus alternatives.
- Reading and listening are the best-measured outcomes; speaking and writing are thinner.
- "Comparable to four semesters" compares to benchmark data from other studies, not a head-to-head trial.
- Participants had to complete a defined amount of content, which selects for persistence.
- The company's own researchers are authors on most papers, and at least one external co-author also appears on company reports.

The honest summary: Duolingo demonstrably teaches reading and listening to a real, measurable level for motivated self-study learners, and it is probably better than its critics claim and less settled than its marketing implies.

## 8. What transfers to a conversational tutor

`teacher_sab` is not Duolingo.
It teaches concepts, procedures, and build projects through dialogue; it has one learner, no exercise bank, and no millions of traces.
So the useful transfer is structural, not algorithmic.

**Transfers well:**

1. **State per reviewable item, not per topic.** A topic is too coarse to schedule. One retrievable claim, step, or distinction per item.
2. **A deliberate error loop.** Correct immediately, then re-ask the same target on a changed surface before the session ends.
3. **Success-band targeting.** Aim for high but imperfect accuracy; raise difficulty after a streak of correct answers, lower it after repeated misses.
4. **Separate new learning from review.** New material wants blocked, scaffolded, explanation-heavy treatment. Review wants retrieval-first, interleaved where concepts are confusable.
5. **Recognition to production.** Same target, progressively harder surface: recognise, cued recall, free recall, transfer.
6. **Short sessions, visible progress.** A review queue with explicit due dates is the honest version of a streak.

**Does not transfer:**

- HLR or Birdbrain as built. Both need population-scale logs. With one learner, fitting per-item curves is noise dressed as science.
- Streaks, leagues, XP, hearts or energy. These are retention and monetisation mechanics. They also create the exact failure mode the tutor is meant to avoid: performing the ritual instead of doing the work.
- Implicit-first, explanation-light instruction. Duolingo can rely on thousands of varied examples. A dialogue tutor cannot, and its goal is understanding, where explanation and elaboration carry more weight.

## 9. Design proposal for teacher_sab

Minimal change set, in order of value per line changed.

### 9.1 Give each review item an explicit box and a due date

Today the skill says "adaptive spacing" with a "short-to-long interval ladder" and leaves the exact state to prose.
Make the state explicit and small: five boxes, stored with each review-queue entry in the study artifact.

| Box | Default interval | Meaning |
|---|---|---|
| 0 | tomorrow | introduced, not yet retrievable |
| 1 | 3 days | fragile |
| 2 | 8 days | retrievable with effort |
| 3 | 21 days | stable on one surface |
| 4 | 60 days | stable across surfaces and delay |

Intervals are defaults, not law: scale them to the learner's stated retention horizon, roughly 10-20% of it, per Cepeda.
If the learner has no horizon, use 3-4 weeks as the working assumption for "still know it next month."

### 9.2 Use asymmetric transitions

- Unaired correct retrieval on a changed surface: box + 1.
- Correct after a hint: stay.
- Miss: box - 1, floor 0, due tomorrow, and record the misconception.
- Miss twice in a row: box 0.
- Miss from box 3 or 4: demote to 1, not 0. The item was once durable; the harsh reset throws away that evidence.

The demote-by-one rule is a deliberate departure from classic Leitner, and it is the single highest-value change.
The classic reset makes a bad day look like a blank slate.

### 9.3 Resurface today's misses at session close

This is Duolingo's cheapest good idea.
After the transfer task, re-ask every item missed today once, on a changed surface, before closing.
Only if it fails again does it go into the queue as fragile.

### 9.4 Target roughly 85% success, and treat it as a dial

Do not add a score or a model.
Use it as a rule of thumb for choosing the next check:

- Three unaided correct answers in a row on a node: raise the surface (recognition to cued recall, or same concept with new values).
- Two misses in a row: lower the surface (worked example, completion problem, or a narrower question).

State the heuristic in the skill, not a numeric target the tutor has to compute.
Caveat to write down: the 15% figure comes from machine-learning optimisation, not from human tutoring trials.

### 9.5 Split the two session modes explicitly

- **New material:** one node at a time, explanation, immediate check, second node, then error loop. Blocked, not shuffled.
- **Review warm-up:** 3-5 due items, oldest first, plus one item from before the last session.
  Interleave only when the learner must discriminate between similar ideas; otherwise keep related items together (Brunmair: words favour blocking).

### 9.6 Cap the queue

If more than about 8 items are due, shorten new teaching for that session instead of silently letting the queue grow.
This is the one real insight from queueing analyses of Leitner systems: above a critical injection rate, the lowest deck explodes and nothing reaches mastery.
Review debt is the failure mode, not forgetting.

### 9.7 No loss-framed mechanics

No streak that can break, no XP, no "you lost your progress."
If continuity support is wanted, the review queue's due dates and one bridge line per session are enough.
Write the rejection down so it does not get reinvented later.

### 9.8 Measure calibration, not compliance

Keep one line per review event: date, item, box, surface, result.
Once every few weeks, compare predicted to observed: of items the queue said were box 3, how many were actually recalled?
If the observed rate is far off, adjust intervals, not the learner.

Only consider HLR or FSRS if this learner accumulates hundreds of item-reviews across domains.
FSRS needs a few hundred reviews to fit parameters meaningfully, and its advantage over a sane Leitner ladder is smaller than the gap between reviewing consistently and not.
The scheduler is the least interesting part of the system.

### 9.9 Implementation status (2026-12-04)

Shipped in `skills/teach/SKILL.md`: the five-box table with scaled-default intervals (9.1), asymmetric transitions including the box 3/4 demote-to-1 rule (9.2), the close-of-session miss loop (9.3), the bounded warm-up and queue cap (9.5, 9.6), and the explicit no-loss-framed-mechanics statement (9.7).
`skills/teach/references/build-mode.md` now points at the boxes instead of keeping a second ladder.
Pinned by `test/unit-learning-policy.sh` (phrase-level contract) and two model evals, `review-boxes` and `review-queue-cap`.

Deliberately skipped: the 85% dial as a numeric rule (9.4), because the skill already adapts scaffolding up and down and a number would add prose for no behaviour change; and the calibration log (9.8), because there is no consumer for it yet and a single learner's event log will not support a meaningful check.

The first eval runs failed on the same two points, and both were real gaps rather than check quirks: the tutor graded a warm-up item without stating the new box, and it logged a mid-session misconception without saying the item returns at close.
The fix was two clauses in `SKILL.md` (state the new box when grading; say the item comes back at close), not a looser check.

## 10. What not to build

- A trained student model. One learner is not a dataset.
- An adaptive exercise generator. The tutor's questions are already generated per node; the missing piece is state, not generation.
- Streaks, leagues, or points. They optimise return visits, and the tutor already has a return reason: the learner's goal.
- Hearts-style access gating. Duolingo's own data says it punishes the beginners who need practice most.
- A fixed Pimsleur schedule. It is the weakest baseline in the HLR comparison and ignores item difficulty.

## References

- Leitner, S. (1972). *So lernt man lernen*. Verlag Herder. Summary and box dimensions: https://en.wikipedia.org/wiki/Leitner_system
- Ebbinghaus, H. (1885). *Über das Gedächtnis*.
- Cepeda, N. J., Pashler, H., Vul, E., Wixted, J. T., & Rohrer, D. (2006). Distributed practice in verbal recall tasks: A review and quantitative synthesis. *Psychological Bulletin, 132*(3), 354-380. https://doi.org/10.1037/0033-2909.132.3.354
- Cepeda, N. J., Vul, E., Rohrer, D., Wixted, J. T., & Pashler, H. (2008). Spacing effects in learning: A temporal ridgeline of optimal retention. *Psychological Science, 19*(11), 1095-1102. https://doi.org/10.1111/j.1467-9280.2008.02209.x
- Karpicke, J. D., & Roediger, H. L. (2008). The critical importance of retrieval for learning. *Science, 319*(5865), 966-968. https://doi.org/10.1126/science.1152408
- Bjork, R. A., & Bjork, E. L. (2011). Making things hard on yourself, but in a good way. In *Psychology and the real world*.
- Brunmair, M., & Richter, T. (2019). Similarity matters: A meta-analysis of interleaved learning and its moderators. *Psychological Bulletin, 145*(11), 1029-1052. https://doi.org/10.1037/bul0000209
- Settles, B., & Meeder, B. (2016). A trainable spaced repetition model for language learning. *ACL 2016*, 1848-1858. https://aclanthology.org/P16-1174
- Duolingo half-life regression code and data: https://github.com/duolingo/halflife-regression
- Settles, B. (2016). How we learn how you learn. Duolingo Blog. https://blog.duolingo.com/how-we-learn-how-you-learn
- Duolingo (2020). Learning how to help you learn: introducing Birdbrain. https://blog.duolingo.com/learning-how-to-help-you-learn-introducing-birdbrain
- IEEE Spectrum (2023). How Duolingo's AI learns what you need to learn. https://spectrum.ieee.org/duolingo
- Freeman, C., Kittredge, A., Wilson, H., & Pajak, B. (2023). The Duolingo Method for app-based teaching and learning. Duolingo Research Report. https://duolingo-papers.s3.amazonaws.com/reports/duolingo-method-whitepaper.pdf
- Wilson, R. C., Shenhav, A., Straccia, M., & Cohen, J. D. (2019). The Eighty Five Percent Rule for optimal learning. *Nature Communications, 10*, 4646. https://doi.org/10.1038/s41467-019-12552-4
- Jiang, X., Rollinson, J., Plonsky, L., Gustafson, E., & Pajak, B. (2022). Evaluating the reading and listening outcomes of beginning-level Duolingo courses. *Foreign Language Annals, 54*(4), 974-1002. https://doi.org/10.1111/flan.12600
- Jiang, X., Chen, H., Portnoff, L., Gustafson, E., Rollinson, J., Plonsky, L., & Pajak, B. (2021). Seven units of Duolingo courses comparable to 5 university semesters. Duolingo Research Report DRR-21-03. https://duolingo-papers.s3.amazonaws.com/reports/duolingo-intermediate-efficacy-whitepaper.pdf
- Sudina, E., & Plonsky, L. (2024). The effects of frequency, duration, and intensity on L2 learning through Duolingo: A natural experiment. *Journal of Second Language Studies, 7*(1), 1-43. https://doi.org/10.1075/jsls.00021.plo
- Smith, B., Jiang, X., & Peters, R. (2024). The effectiveness of Duolingo in developing receptive and productive language knowledge and proficiency. CALICO Journal. https://cdnprodwpv2.avantassessment.com/wp-content/uploads/The-effectiveness-of-Duolingo-in-developing-receptive-and-productive-language-knowledge-and-proficiency.pdf
- Yu, A. (2020). Improving the streak: Forming habits one lesson at a time. Duolingo Blog. https://blog.duolingo.com/improving-the-streak
- Duolingo Blog (2017). How streaks keep Duolingo learners committed to their language goals. https://blog.duolingo.com/how-streaks-keep-duolingo-learners-committed-to-their-language-goals
- Duolingo Blog (2025). Why Duolingo switched to Energy and how it helps you learn. https://blog.duolingo.com/duolingo-energy
- Duolingo Q2/FY2025 shareholder letter. https://investors.duolingo.com/static-files/0b55110c-2eb9-466d-8549-5459e0851290
- When gamification spoils your learning: A qualitative case study of gamification misuse in a language-learning app. *L@S 2022*. https://doi.org/10.1145/3491140.3528274
- Reddy, S., Labutov, I., Banerjee, S., & Joachims, T. (2016). Unbounded human learning: Optimal scheduling for spaced repetition. *KDD 2016*. https://arxiv.org/pdf/1602.07032
- Ye, J., et al. (2022). FSRS / DSR memory model. Anki docs: https://docs.ankiweb.net/faqs/what-spaced-repetition-algorithm
- FSRS benchmark: https://github.com/open-spaced-repetition/fsrs4anki/wiki/The-Benchmark
- Duolingo Handbook, "The Path". https://handbook.duolingo.com/
