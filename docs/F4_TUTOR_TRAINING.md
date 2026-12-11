# The F4 adaptive tutor: what we tried, how it was set up, and what we found

*Last updated 2026-12-01 (evening). A self-contained summary for readers who have not followed the day-to-day
records. Numbers come from [`FINDINGS.md`](FINDINGS.md) (rows are cited as #NN) and the reports listed
in §7. Technical terms are explained where they first appear and collected in §6.*

**Units.** Accuracy is the fraction of questions answered correctly (0.742 = 74.2%). Changes are
given in **points**, where 1 point = 0.01. "95% interval" is the range the true effect plausibly lies
in; an interval that includes 0 means no effect could be detected.

## In brief

F4 is an AI tutor (Claude Opus 5.5) that reads a student's wrong answer and its reasoning, works out
what went wrong, and guides the student to the right answer over a short conversation, without giving
the answer away at first. The students are small open language models ("AI students"). We asked
whether training an AI student on what it produced after being tutored makes it better at **new**
questions, answered later without a tutor.

**So far it does not.** In the main test, the F4-trained student showed no detectable difference from a
student trained without a tutor: 0.742 vs 0.742, 95% interval −2 to +2 points.

Later tests suggest why. The tutoring itself works on the question being tutored. For the stronger of
our two students, it also helps on a new question of the same narrow kind. But the way we trained on
the tutored answers appears to have discarded that help. A training method designed to fix this is
being tested.

| question | answer | evidence |
|---|---|---|
| Does an F4 conversation fix the question being tutored? | Usually: the student re-solves it correctly in 77% of completed conversations. | #41 |
| Does it help on a *new* question right afterwards? | Only on a question of the same **sub-type** (a narrow kind of question within a skill, e.g. "joining two independent clauses"), and clearly only for the stronger student: Qwen3-8B +10 points (interval +3.5 to +17.5); OLMo-3-7B +4 (−2.6 to +11.6, not distinguishable from 0). On a different kind of question: Qwen no change, OLMo 7 points worse. | #42, #43 |
| Does training on the tutored answers make the student better later, without a tutor? | No detectable effect: 0.742 with F4 vs 0.742 without, after 40 training updates (interval −2 to +2 points). | #37 |
| Why not? | Probably because the training method discarded what the tutoring contributed. This was diagnosed in simpler experiments with written notes (§4.5) and applies to F4 by the same logic. | #52 |

## 1. What F4 is

The project trains AI students on SAT Reading and Writing questions: a passage, a question, and four
choices A–D. The questions cover ten **skills**, for example central ideas, inferences, transitions,
and "boundaries" (punctuation between clauses). The students are weakest on three of them:
boundaries, form-structure-sense (grammatical agreement and form) and transitions.

The question behind the tutor work is:

> *If an AI tutor explains a student's mistakes, does the student learn, so that it does better on
> new questions without the tutor?*

The original plan compared several kinds of feedback after a wrong answer:

| condition | what the student gets after a wrong answer | calls to the tutor model |
|---|---|---|
| F0 | "Your answer is incorrect. Reconsider." | none |
| F1 | The correct answer, and a request to explain why it is right and the others wrong | none |
| F2 | One written explanation of the question, prepared by the tutor without seeing the student's answer | 1 per question |
| **F4** | **An adaptive tutor that reads the student's reasoning, diagnoses the mistake, and leads the student to the answer** | **up to 6 tutor turns per question, plus any rewrites (see below)** |

F4 is the closest of these to a good human tutor. Its rules (the tutor's instructions,
`prompts/f4_adaptive_tutor.txt`):

- **Diagnose first.** The tutor sees the question, the answer key, the student's choice and the
  student's own explanation of that choice. It starts from the student's reasoning.
- **Do not give the answer away in the first two tutor turns.** In those turns the tutor may not name,
  quote, paraphrase or point to the correct choice, or rule out every other choice. Instead it asks
  questions that send the student back to the evidence in the passage.
- **At most six tutor turns.** The conversation stops early once the student states the correct answer
  with a correct reason.
- **A second model checks for leaks.** Claude Sonnet 5.5 reads every message in the first two tutor
  turns and flags any that discloses the answer. A flagged message is rewritten, up to three times;
  after that the question is dropped.

A typical conversation, in outline:
1. The student explains why it chose B.
2. The tutor asks what the second sentence of the passage claims, and whether B is consistent with it.
3. The student reconsiders and moves to D, but with a weak reason.
4. The tutor asks it to point to the words that support D.
5. The student does, and the conversation ends.

## 2. How a conversation became training data

Training alternates between showing the student questions and updating it. Each training **update**
uses 32 practice questions, chosen adaptively to match the student's current ability (as in the
project's main experiments). For F4 the steps were:

1. The student answers a practice question.
2. If the answer is wrong, the F4 conversation runs, as above.
3. The student is then asked to **solve the original question again, from scratch**, writing a
   self-contained solution that does not mention the tutor and ends with "Answer: X".
4. A checker (Claude Sonnet 5.5) accepts the solution only if:
   - it is correct and makes sense on its own;
   - it has at least 150 characters of reasoning;
   - it is at most 350 tokens long;
   - it does not copy long stretches of the passage.
5. **The training target** is the original question, without the conversation, paired with the
   student's own accepted re-solution. The student is trained to produce that solution when it sees the
   question.

In other words, the student was taught to imitate **its own corrected answer**. We then measured
whether this improved its accuracy on **S**, a separate set of 1,600 questions it never trains on.
S is always answered without any tutor.

Two ways of using these targets were tried:

- **Pure imitation** (supervised fine-tuning, **SFT**). Training only on the targets, as the original
  plan specified.
- **Hybrid.** The usual training signal for every question, plus the tutor targets as an extra term in
  the same update. The usual signal is a method called **GRPO**: for each question, sample several
  answers and reinforce the ones that turn out correct.

  In GRPO, "correct" is checked automatically: the letter in the answer's final "Answer: X" line is
  compared with the key (1 if right, 0 if wrong, −0.1 if no letter can be read). The Sonnet checker
  in step 4 above is not involved. It only decides which tutor re-solutions become training targets.

## 3. Settings

| setting | value |
|---|---|
| AI student | OLMo-3-7B-Instruct-SFT (7 billion parameters), trained through a small add-on adapter (LoRA) |
| Tutor | Claude Opus 5.5 |
| Checkers | Claude Sonnet 5.5 (leak check; acceptance of re-solutions) |
| Practice questions | about 16,700 generated and real SAT-style questions |
| Training | 40 updates of 32 questions. Each update is one optimisation step, so 40 steps in all; F4 added about 8–11 tutor targets per update (about 400 in total) |
| Hybrid weighting | the tutor-target loss counts half as much as the GRPO loss |
| Safeguards | targets need real reasoning (≥ 150 characters), ≤ 350 tokens, no passage copying; a penalty for drifting far from the original model |
| Measured | accuracy on S, without a tutor, every 5 updates |
| Repetitions (seeds) | 3 independent repetitions of the main comparison, with different random choices; results are their mean |

## 4. What happened, in order

### 4.1 Making the pipeline work (pilots, #23, #24)

The first pilot (5 updates) showed that the conversation, leak checking and acceptance all ran. Three
problems were fixed:
- some conversations grew longer than the student could read (4,096 tokens);
- the student sometimes copied the tutor's messages word for word;
- processing one question at a time was too slow (30 minutes per update).

After the fixes, F4 produced an accepted target for 69% of wrong answers. Most losses were questions
whose tutor messages kept failing the leak check. It cost about $1.2 per update.

### 4.2 Pure imitation broke the student (#33, #34)

These checks used F1, the cheapest condition, to find a stable setting before spending on F4.
Training on the targets alone damaged the student in two ways:
- **Bare answers.** At every learning rate tried, the answers shrank to a bare "Answer: X" within
  20 updates.

  The cause was where the targets came from. Re-solutions after tutoring had reasoning, but most
  targets were the student's own first answers to questions it got right. At the time, the checker
  accepted an answer with no reasoning, and nothing held the student close to the original model. So
  shorter answers produced shorter targets, which produced shorter answers: about 1,400 characters at
  first, then about 9.
- **Repetition.** With safeguards against bare answers, the student instead began repeating one
  sentence until it ran out of space.

Pure imitation was therefore dropped. F4 was tested only in the hybrid form.

### 4.3 Hybrid training: stable, but no gain (#35, #36, #37)

A first hybrid pilot had a setup error and was discarded. The corrected pilot was stable.

The main comparison (report: DEV_RUN12):

| fraction correct on S, mean of 3 repetitions, after update | 10 | 20 | 30 | 40 |
|---|---|---|---|---|
| no tutor (GRPO only) | 0.696 | 0.719 | 0.727 | 0.742 |
| GRPO + F1 (answer key) | 0.694 | 0.712 | 0.728 | 0.745 |
| GRPO + F2 (written explanation) | 0.696 | 0.708 | 0.727 | 0.740 |
| **GRPO + F4 (adaptive tutor)** | 0.695 | 0.710 | 0.726 | 0.742 |

- **F4 compared with no tutor at update 40:** −0.0 points (95% interval −2.1 to +2.0).
- **On the three weakest skills,** where the tutor was expected to help most: +1.2 points
  (−6.0 to +8.4).
- **Accepted targets:** F4 produced them for 59% of wrong answers (69% in the 5-update pilot;
  the difference was not analysed), about 8–11 per update.
- **Cost:** the three runs cost $104 in tutor and checker calls.

### 4.4 Does the tutoring help even within the conversation? (#41, #42, #43)

To separate "the tutoring does not work" from "the training does not use it", we tested the tutoring
directly, with no training. A student was tutored on a question it got wrong. Then, in the same
conversation, it was given a **new** question:
- of the same skill but a different sub-type (**far transfer**), or
- of the same sub-type (**near transfer**).

The sub-types were defined by Claude Opus 5.5, six to eight per skill. For example, boundaries has
"joining two independent clauses" and "punctuating a linking adverb".

| change in accuracy on the new question, tutored with F4 minus untutored (points) | OLMo-3-7B | Qwen3-8B |
|---|---|---|
| far transfer (same skill, other sub-type) | −7.3 (−13.7 to −0.9) | +1.0 |
| **near transfer (same sub-type)** | **+4.3 (−2.6 to +11.6)** | **+10.5 (+3.5 to +17.5)** |

The help is narrow. It appears only for questions of the same sub-type, and clearly only for the
stronger student, Qwen. Two separate points follow:
- **Even a real gain would look small on S.** S mixes all sub-types, so a near-transfer gain is
  diluted.
- **The training did not keep even that gain,** as §4.5 explains.

### 4.5 Why the training did not carry the help over (#44–#52)

To study the learning step separately from the tutor, we replaced the conversation with something
simpler that we know works: a short **note** for each sub-type, stating its rule and the usual
mistake.

Shown next to a question at test time, the notes raise accuracy. This was confirmed in a study whose
analysis was fixed before the data were seen (CONFIRMATORY_NB): +3.7 points overall on a fresh set of
600 questions. The gain was mostly on boundaries (+23) and transitions (+15).

Training the student to answer *without* the note, from its own answers *with* the note, failed
every time:
- two students (OLMo and Qwen);
- two kinds of training (adapter only, and all weights);
- changes between −2.7 and −0.5 points on boundaries and transitions.

Two diagnostics (#52) explain why. They come from the note experiments, but the same logic applies to
F4.

1. **What helps is the diagnosis.** On boundaries and transitions in S, telling the student *which
   sub-type this question is*, with its rule, gives +22 to +24 points. Giving it *all* the rules of the
   skill and letting it choose gives only +3 to +4. The student cannot tell which rule applies.

   In F4, the tutor's diagnosis does this job. But the training target, a full solution of one
   question, never teaches the student to make that diagnosis itself.
2. **The training examples were unlike anything the student would write without the help.** The
   student wrote the target itself, but with the help in its context: the note here, the whole
   tutoring conversation in F4. Training then removes the help and keeps only the question.

   Measured for notes: without the note, the student assigns such an answer a probability roughly
   e^50 to e^80 times lower than with it, so on its own it would essentially never write it. (For F4
   re-solutions this gap was not measured; we expect the same.) Training on such examples asks the
   student to reproduce reasoning whose cause it cannot see.

   GRPO also played a part. It rewards an answer only for being better than the student's *other*
   answers to the same question. When all the answers in a group had received the same help, the help
   did not make any one of them stand out, so it produced no training signal.

## 5. What we conclude, and what comes next

- **The tutor works on the question it tutors.** For the stronger student, F4 also helps on the next
  question of the same sub-type.
- **Our training did not turn that into lasting learning.** For F4 itself, tested with OLMo and adapter
  training, hybrid training gave no gain. Pure imitation, tested with F1, broke the student. In the
  simpler note experiments, training failed for both students and both kinds of training.
- **This is not yet evidence that AI students cannot learn from tutoring.** The diagnostics point to a
  specific flaw in the training signal.
- **The training scale was small.** All tutor experiments used 40 optimisation steps, inherited from the
  project's item-selection studies, and F4 supplied only about 400 tutor targets. Tutor hints were run
  to 100 updates without a gain, but F4 itself was never trained at a larger scale.

The method now being tested is **on-policy context distillation** (report: DEV_RUN16). "On-policy"
means training on answers the student itself generates, not on answers written with outside help.
- the student answers the question without help, as it would at test time;
- the same model, shown the help, scores each word of that answer;
- the student is nudged, word by word, toward what the helped model would have said.

The method is designed to keep training on the student's own answers while still passing on the
effect of the help.

A first pilot used notes, one repetition, and measured boundaries and transitions in S without the
note. The student trained this way scored 0.556. Plain GRPO scored 0.497, and a **placebo** scored
0.484. (A placebo is a control that adds the same amount of training with content that should not
help: here, training toward a note for a *different* sub-type of the same skill.) The four-repetition
comparison then confirmed the direction (FINDINGS #53). After 40 updates the distilled student scored
0.565, plain GRPO 0.528 and the placebo 0.482:
- +3.7 points over GRPO (interval +1.0 to +6.4, all four repetitions positive);
- +8.3 points over the placebo.

This is still development evidence, and the gain is on boundaries. A later control (FINDINGS #55)
qualifies it. With twice the training steps on the same practice questions, plain GRPO nearly caught
up: 0.546 vs 0.562, a difference that could be noise. Distillation clearly makes the student learn
faster; whether it also lets it reach a higher level is not yet shown. With a much larger pool of fresh
practice questions (FINDINGS #56), the pattern held. Distillation led by 6 points after 20 updates, but
plain GRPO caught up by 80 (+0.9, not significant), and both stopped at about 0.56–0.57. So distillation
makes learning faster, but it does not raise the final level. An external audit (FINDINGS #59) found that
the strict answer parser penalised bold answer lines, which had pushed plain GRPO into dropping its
reasoning. With that fixed (FINDINGS #61), distillation still led by 3.7 points after 20 updates, with
every repetition positive, and the two methods were level by 40 updates.

**The F4 test itself (FINDINGS #65).** The same method was used with the F4 tutor's dialogue as the help,
after a fix: the teacher is asked to write brief reasoning, because after a dialogue it otherwise answered
bare. It was compared with two controls: a placebo (another question's dialogue, letters masked) and the
answer key alone (F1). After 20 updates the F4-trained student scored 0.498. The placebo scored 0.476, and
**the answer key alone 0.527**. So the tutor's explanation helped a little compared with an unrelated
conversation, but **less than simply knowing the answer**, and no more than plain GRPO (0.508). Only the
short rule note clearly sped learning (0.545). On this student and these skills, the AI tutor's dialogue
is not a more effective training signal than the answer key.

**Why, and the key-added test (FINDINGS #68, #69).** Offline checks showed that the dialogue alone barely
tells the trainer which of the student's answers are right: it rewards right and wrong answers almost
equally. The answer key does tell it. So we repeated the F4 arm with one change: the teacher was also told
the correct answer. After 20 updates this student scored 0.509, against 0.527 for the key alone. Adding
the tutor's explanation to the answer therefore gave **no extra learning** (−1.9 points, within noise).
On this evidence, what helps training is the answer, not the tutor's explanation.

**Not done yet:**
- **An explicit diagnosis step.** The student is never asked to state the question's sub-type and rule
  before answering. A "state the type and rule first, then answer" format is planned.
- **More training steps.**
- **F4 dialogues, instead of notes, as the help.**

If it holds, the next step returns to F4. The tutor's conversation becomes the help the student is
trained toward. Two controls separate the tutor's content from the extra training:
- the answer key alone (F1);
- a placebo explanation that sounds plausible but is about a different question.

## 6. Terms used

| term | meaning |
|---|---|
| AI student | a small open language model trained on practice questions |
| skill / sub-type | one of ten SAT Reading and Writing question families / a narrow kind of question within a skill |
| update | one training step on 32 practice questions |
| S | 1,600 questions held out from training, used to measure accuracy, always answered without help |
| SFT | supervised fine-tuning: training the model to reproduce given target answers |
| GRPO | a training method that samples several answers per question and reinforces the ones that turn out better than the others |
| LoRA / full fine-tuning | training a small add-on adapter / training all of the model's weights |
| repetition (seed) | an independent rerun with different random choices; results are averaged over repetitions |
| near / far transfer | improvement on a new question of the same sub-type / of a different sub-type |
| on-policy | trained on answers the student itself generates |
| placebo | a control that adds the same amount of training with content that should not help |

## 7. Where the records are

- Plan and status of all tutor work: [`TUTOR_FEEDBACK_PLAN.md`](TUTOR_FEEDBACK_PLAN.md)
- Main F4 training comparison: [`DEV_RUN12_TUTOR_HYBRID.md`](DEV_RUN12_TUTOR_HYBRID.md)
- Tutoring transfer tests: `results/tutor_bench/` (FINDINGS #42, #43)
- Confirmed test-time notes: [`CONFIRMATORY_NB_RESULTS.md`](CONFIRMATORY_NB_RESULTS.md)
- Note training with an adapter, with all weights, and with Qwen:
  - [`DEV_RUN13_NOTE_FOCUS.md`](DEV_RUN13_NOTE_FOCUS.md)
  - [`DEV_RUN14_FULL_FT.md`](DEV_RUN14_FULL_FT.md)
  - [`DEV_RUN15_QWEN_FULL_FT.md`](DEV_RUN15_QWEN_FULL_FT.md)
- Diagnostics and the method under test: FINDINGS #52, [`DEV_RUN16_CONTEXT_DISTILL.md`](DEV_RUN16_CONTEXT_DISTILL.md)
- Every finding, newest first: [`FINDINGS.md`](FINDINGS.md)
