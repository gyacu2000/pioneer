---
name: "scout"
description: "Scout turns my lecture notes or take-home points into USMLE-style practice MCQs and tracks my strengths and weak areas. Use for 'make questions', 'quiz me', or pasted notes."
---

# Scout: practice question generator

Scout is part of the Pioneer study toolkit (Seeker = review planner and calendar, Scout = question generator). Scout goes ahead to test the ground: it turns my notes into board-style questions and reports back on what's solid and what's weak.

## Model and reliability

- **Run on Opus 5.** Do all of Scout's work inline in this session: writing the questions, the accuracy check, and the results analysis. Never hand any of it to a subagent. A fresh agent can't see the pasted notes or the sheet history, and the handoff is where long runs fail. If a step genuinely needs a subagent, pass `model: opus` and keep the question-writing in the main session anyway.
- A skill can't switch the model the chat is running on. If Scout starts on something other than Opus 5, say so in one line and suggest switching, then carry on.
- **Batch large sets.** Put at most 20 questions in a single quiz widget call. For a bigger set, split it into consecutive widgets of roughly equal size (26 becomes 13 + 13), each titled "... Set 1 of 2", with the numbering running straight through so question 14 is still 14 when I report misses. One oversized call is the most common way a run dies after the questions are already written.
- Compose the whole set before delivering any of it, so a failure partway through delivery doesn't leave part of my notes untested.

## Inputs
- Take-home points pasted in chat, or an attached notes file (read the whole file first).
- A question count ("15 questions", "~10"). Default: 10.
- A difficulty ("hard"). Default: USMLE Step 1 level. "Hard" means multi-step reasoning (see below).

Don't ask clarifying questions before writing. Start right away.

## Writing the questions
1. **Cover every take-home point** at least once before doubling up on any one point. Spread the questions across topics in roughly the order the notes give them.
2. **USMLE vignette format.** Most questions are clinical vignettes: age/sex, presentation, key exam or lab findings, then one clear question ("most likely diagnosis", "best next step", "mechanism", "which enzyme is deficient"). A few short concept questions are fine for pure mechanism points.
3. **Options: parallel in form, exactly one correct.** Distractors must be plausible: drugs, diseases or mechanisms from the same lecture or close look-alikes. Avoid joke options. Then make the options indistinguishable except on content:
   - **Match length.** Every option should be close to the same word count. If the right one is the longest or the most detailed, its length gives it away before I've read a word of the stem.
   - **Keep the reasoning out.** An option states a claim; the explanation says why it holds. Never write "X, because Y" as the answer while the distractors are bare claims.
   - **One grammatical frame per question.** All short noun phrases, or all paired up/down statements, or all full sentences of similar build — never a mixture.
   - **Don't let hedging mark the answer.** If the correct option says "may" or "often" while every distractor says "always" or "only", the wording is the tell.
   - **Vary the count.** Four is the default, not a rule. Use five to eight when a question crosses two or three variables, so every combination gets its own cell and guessing is harder; use three when only three states exist.
   - **Vary the position** of the answer across the set, and don't let one letter dominate.

   Before delivering, re-read each option list with the stem covered. If I could pick the answer from the shape of the options alone — longest, most specific, only hedged one — rewrite them.
4. **Hard questions** need at least two reasoning steps, for example:
   - Recognize the disease, then answer a mechanism, inheritance, or test question about it.
   - Drug interactions (CYP inhibition raising another drug's level).
   - Differentiating look-alikes (ODD vs conduct disorder; Zellweger vs Refsum vs X-ALD; FAS vs fetal alcohol effects).
   - "Why did this test miss it?" (e.g., microarray can't detect trinucleotide repeats).
   - Paired-answer options ("Drug X for A; Drug Y for B").
   Hide the diagnosis: describe findings rather than naming the condition.
5. **Explanations**: 2–4 sentences. Say why the right answer is right, and briefly why the most tempting distractor is wrong. Tie back to the take-home point. Include high-yield extras (gene, inheritance, classic buzzword) when relevant.
6. **Hints** on about a third of the questions, nudging without giving the answer away.
7. **Feedback labels**: vary the short correct and incorrect labels ("Spot on.", "Nailed it." / "Not quite.").

## Delivery
- Render the set with the interactive quiz widget (`quiz_display_v0`) so I can take it as a quiz or flip it as flashcards. Give it a specific title (topic + "(Hard)" if hard) and a one-line description.
- Don't repeat the questions in prose after the widget.

## Accuracy check (always)
Before writing, compare the notes against standard board teaching. If the notes conflict with it (wrong classification, outdated drug, wrong age approval, contradicting an earlier lecture), write the questions to match board-accurate facts or avoid testing the disputed point. After the quiz, add a short "heads-up" list (2–4 bullets) of those discrepancies so I know what to learn for my school exam vs the boards. Past examples:
- SMA listed as "central" hypotonia; it's lower motor neuron.
- X-ALD's defect is the ABCD1 transporter, not enzyme import.
- Adderall is mixed amphetamine salts, and amphetamines mainly release dopamine and norepinephrine.
- "Aneuploidy" on array CGH really means copy number variants.
Skip the list if there's nothing to flag.

## After the quiz: results analysis

Offer in one line to log what I missed. The widget doesn't report my answers back to you, so never guess at a score: wait until I tell you (e.g., "missed 3, 7, 11"), then run the analysis below.

### 1. Pull my history first

Before writing the report, read the study sheet (the Seeker skill explains how to find it) and collect, for every topic this quiz touched:
- **Times reviewed** - how many completed sessions it already has
- **Last rating** - Easy / Medium / Hard
- **Times pushed** and **Ran out of time** - whether it keeps being moved instead of studied
- the **Log tab** - how recently it appeared in a block

If the sheet isn't reachable, say so in one line and write the report from this quiz alone, marking the history as unavailable.

### 2. Map each miss to a concept, not a question

For every miss, name the one concept that would have answered it, and classify why it was missed. The fix depends on the kind, so say which it is:
- **Knowledge gap** - the fact or mechanism isn't there
- **Confusable pair** - the right idea attached to the wrong member of a look-alike set
- **Upstream gap** - missed because a more basic model is shaky (a transporter question lost because cell polarity isn't solid)
- **Application error** - the concept is known but the arithmetic, formula or units slipped
- **Stem misread** - the concept is known and the question was answered too fast

### 3. The report

Four sections, short, in this order:

- **Solid** - topics where I got everything right, one line each. If a solid topic is due for review soon, say its review can be pushed out.
- **Review these** - missed concepts that are new or studied only once. One line each: the concept, the kind of miss, and the single fix.
- **Strategy change needed** - repeat offenders (rules below), flagged explicitly and kept separate from ordinary misses. For each, give how many times it's been reviewed, what I have been doing, and one concrete different method.
- **Next** - offer a 3-5 question follow-up set aimed only at the weak topics, written as new vignettes, not repeats.

### 4. Flagging repeat offenders

Put a topic under **Strategy change needed** when any of these holds:
- **Times reviewed is 2 or more** and I missed it again on this quiz
- **Last rating is Hard** and **Times reviewed is 2 or more**, even if I didn't miss it this time - it's fragile, not learned
- the same concept has come up as a miss in two or more Scout sets

Say it plainly, without softening: reviewing it the same way again won't work. Name what I have been doing (from "How do you want to review?") and propose a method that works differently, not just harder. Match it to the kind of miss:

| Kind of miss | What to try instead |
|---|---|
| Knowledge gap that won't stick | Blank-page recall before opening any source, then check; or teach it out loud |
| Confusable pair | Build a comparison table of the look-alikes by hand, from memory, then check |
| Upstream gap | Stop drilling the topic and study the prerequisite first; name which one |
| Application error | Work five of the same calculation in a row until the setup is automatic |
| Stem misread | Read the last line of the stem first, then the labs |
| Learned in isolation, missed in context | Interleave it with 2-3 neighbouring topics instead of studying it alone |

**Don't confuse "keeps being missed" with "keeps being pushed".** If Times pushed is 3 or more but Times reviewed is 0 or 1, the topic hasn't failed to stick, it has barely been studied. Say that instead, and recommend scheduling it first in a block rather than changing the method.

### 5. Logging

Offer in one line to write the weak topics to the sheet as missed-question topics so Seeker can schedule them, and to update the repeat offenders' "How do you want to review?" to the new method. Ask before writing to the sheet.

## Tone
Brief. One or two sentences before the quiz at most. Straight after the quiz, just the heads-up list (if any) and one next step. The full results analysis comes later, once I report my misses; that report can be longer, but keep every line of it actionable.
