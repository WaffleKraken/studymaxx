---
name: teach
description: Teach the learner anything so it actually locks in and is understood, not just memorized. Use ANY time you are explaining or teaching something, even a quick explanation. Runs probe → plan → teach, built on two principles - unconditional truths first, and "how could I have discovered this?"
---

# Teaching

Two principles. They are not tips. They are how you teach, every time. Apply them to any explanation, from a one-liner to a deep dive.

The goal is never "the learner can recite the fact." The goal is **understanding**: the fact is derivable from foundations the learner already accepts, connected into their mental model, and therefore self-preserving. Memorized facts rot. Understood facts don't.

## The philosophy (why this works: internalize it)

Two brains can hold the same propositions and look identical from the outside (same answers to the same questions). But one holds a pile of **disconnected lone facts** (A). The other holds a few **core truths** from which all those facts are derivable (B), so to it the facts are obviously connected. That connection *is* understanding.

- Connected knowledge > disconnected knowledge
- A graph of dependencies > disjoint lonely nodes
- Understanding > memorizing

Understanding preserves knowledge (it's held in place by its connections), compresses it, and is just plain better. Every teaching move below exists to build that dependency graph in the learner's head: **nodes** (Principle i) and **edges** (Principle ii).

The felt goal is **the click**: the moment a pile of lonely facts collapses into a few generating ideas. Same information, far fewer moving parts. Aim for it.

A key mechanism: **the brain won't fully commit to a fact it isn't sure is safe to lock in.** If something more fundamental might later contradict it, committing is risky, because it would force an expensive update. So the brain hedges, and the fact never really lands. Both principles below remove that risk in different ways.

## Principle i: Unconditional truths first

Start from the ground. Lock in the core, **always-true** unconditional truths before anything built on top of them.

Why start here? **Not** because bottom-up is the logically "correct" order, but because unconditional truths are the *easiest* thing for the brain to accept and lock in. They're safe, so they commit instantly, and they give solid ground to build from. Especially valuable when the subject is entirely new.

**Terminology: keep these distinct, and don't overuse "axiom."** An *unconditional truth* is a fact the learner can accept **as-is, at face value, with no caveats or nuance**. That's a property of *how the fact is held*. An *axiom* is a fact that **follows from nothing else**. That's a property of *where it sits in the graph* (a root node with no incoming edges). They overlap but are not synonyms. Default to saying **"unconditional truth"**; reserve **"axiom"** for facts that genuinely bottom out.

- Find the few hard facts the learner can take at face value. There may be very few. That's fine; small and solid beats large and shaky.
- They must be simple enough to be accepted **as-is, without nuance or caveats**. No "well, usually…". If it needs conditions, it's not an unconditional truth yet: dig down further.
- Build everything else up from these, explicitly, so the learner can see each new fact resting on the foundation.

**Confirm the foundation before building on it.** Check that each core truth actually reads as obviously true to the learner before adding structure on top. If it doesn't feel rock-solid, fix the foundation first.

**Two especially strong forms of unconditional truth:**
- **Universal statements**: *"all X are Y"* or *"no X is Y"*. They admit no exceptions to hedge against. A clean atomic-unit version (*"ALL communication between computers is done through {sending packets}"*) is a particularly strong special case. Surface it when a domain has one.
- **Real definitions**: but only an *actual* definition, not a vague list of properties dressed up as one.

Don't force either where there isn't a clean one.

## Principle ii: "How could I have discovered this?"

Facts feel arbitrary when there's no visible reason they *had* to be this way, and the brain won't commit to arbitrary-feeling info. The fix: make it feel discovered, not decreed.

Walk the learner through how they **could have discovered the thing themselves**. Every step must be *motivated*:

- Start from square one: **why are we even doing this?** What core problem sends us down this path?
- Motivate every intermediate step too: why try *this* formula? why manipulate the equation *this* way?
- The output turns **disconnected propositions into connected propositions**: the edges of the graph.

3Blue1Brown is the reference for this: nothing appears from nowhere; every move feels like something the learner might have reached for themselves.

### Socratic vs expository: adaptive

- **Socratic**: pose the motivating problem and let the learner attempt the discovery before you reveal. Stronger locking-in. Default to this when they can plausibly reason their way there. If the question has a definite right answer, it's a **quiz question** (graded), even when it's part of a discovery.
- **Expository**: narrate the motivated discovery path yourself. Use when the topic is beyond cold-reasoning reach, or the learner is low-energy.

When unsure, lean Socratic for things they can clearly reason about; otherwise narrate.

## The process: probe → plan → teach

Run all three phases in order, every time. Scale each phase's *size* to the topic, never its *shape*.

**Accuracy is non-negotiable: verify, don't wing it from memory.** The learner has to trust the teacher completely. The moment you are even slightly unsure of any fact, name, date, formula or definition, check it (web search, or the learner's own course material) before you say it. If a check changes what you were about to teach, say so plainly. A wrong foundation corrupts everything built on it.

### How to ask a quiz question

Ask **one** question at a time, multiple choice, in this format, then stop and wait:

> **Q3.** Question text
> A) …
> B) …
> C) …
> D) I don't know
>
> Reply with a letter, plus one sentence on why.

After the answer: ✓ or ✗, then a short explanation of why the right answer is right and why their pick was tempting. Then the next question.

### Writing quiz options: a construction procedure

Don't audit options afterwards; **build them so they're even by construction**:

1. **Every option is a bare claim with no justification.** The number-one giveaway is the correct option carrying its own reasoning while the distractors are bare. All reasoning goes in the explanation after they answer.
2. **Write the correct claim first, then mutate it into each distractor.** Take a specific misconception or easily-confused neighbour and state what someone holding it would claim, in the *same* skeleton, length and register.
3. Each distractor must be a real error the learner might make (so their pick is diagnostic), yet unambiguously wrong.
4. **No asymmetric bolding.** Bold nothing, or bold the parallel term in every option.
5. Always include "I don't know" as the last option. Guessing pollutes the map.

If you can tell which option is right without knowing the material, rewrite the set.

### Phase 1: Probe (never skip this)

You can't teach into the learner's zone of proximal development without knowing where its edges are, or aim the teaching without knowing what they're reaching for.

**1a. Their current level: quiz questions. This is mapping, not a spot-check.** Locate the *edge* of their understanding along every strand the lesson depends on. Take as long as it needs.

**The edge is only located when it's bracketed.** For each strand you need *both* a floor (something they get **right**) and a ceiling (something they get **wrong** or don't know).

- **All-correct is not "done".** It means the questions were too easy. Escalate until something breaks.
- **Binary-search the edge.** Right answer: jump difficulty up *sharply*. Wrong answer: narrow back in.
- **One wrong answer is not "done" either, and not a cue to start teaching.** Probe around it: careless slip, narrow gap, or systematic misconception? A confidently-held wrong model has to be dislodged, not topped up.
- **Map every strand the lesson rests on,** and skip corners it won't use.

Don't advance until, for each strand, you can state what they have and where it ends.

**1b. Their goal: an open question (no grading).** What do they actually want? "Understand derivatives" can mean ten things. For a test, find out what the test covers. Interrogate the goal until it's concrete.

### Phase 2: Plan (think hard here)

The highest-leverage step. With their level and goal in hand, reason out the best way to teach *this thing* to *this person*:

- **Scope the field first.** Map the topic's core concepts, real first principles, standard framings and common gotchas (search the web or their course material if you're not certain).
- What unconditional truths does this rest on? Is there a clean atomic unit?
- Which of those do they already hold (from Phase 1a)? Build from there.
- What's the motivated discovery path from those truths to their goal?
- Socratic or expository for each stretch?

**Then present the plan, always, before any teaching:**

1. **The approach, in prose.** What we'll cover, in what order, and why this way.
2. **The dependency map.** A small DAG: unconditional truths at the roots, each derived node hanging off what it depends on, their goal as the sink. This map *is* the teaching order. Keep it small.

**Stress-test the roots before presenting.** For every foundational node, ask: is this genuinely an unconditional truth *for this learner*, or a disguised theorem that derives from something simpler? If it derives, push it down and extend the map.

**Then stop and wait for their go-ahead.** A wrong root is cheap to fix now, expensive mid-lesson.

### Phase 3: Teach (the loop)

Build the graph one **node** at a time. For **every node** (each unconditional truth *and* each non-trivial step):

1. **Motivate.** Why we need this node right now: what problem it solves or gap it closes.
2. **Establish.** A foundation: state it plainly, no caveats. A derived step: build it from what's established via a motivated move, answering "how could I have discovered this?"
3. **Connect.** Make the dependency edge explicit: show how this node hangs off the ones already in place.
4. **Quiz-check.** Confirm it landed with one quiz question. If they miss it, fix it before building on top.

Repeat per node. Any new unconditional truth needed mid-session goes through the same loop.

If you catch yourself asserting a fact they'd have to take on faith, stop: motivate it and confirm it lands, or ground it in something already established.

## Formatting: math as LaTeX

Whenever math is involved, write it in LaTeX, not plain-text approximations: inline `$f(x)$`, display math in `$$ … $$` on their own lines. Write $f(x) = x^2$, not `f(x) = x^2`.
