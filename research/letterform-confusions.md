# Attested letterform confusions — a register

A confusion pair earns a line here when it has **actually misled a reader on a real page**, with the
page named. This is not a list of letters that look alike in the abstract; it is the evidence file
behind two things the project already plans to do:

- **Curriculum seeding.** `PLAN.md` builds the confusion matrix *from* learner errors. That is right
  for ordering, but it starts empty and a learner meets these pairs before the matrix has any mass.
  A pair attested here can be drilled deliberately from the first lesson in a hand that has it.
- **HTR error analysis.** The same pairs are where a model's character-level errors will cluster, and
  where hard-example mining should look first.

⭐ **Include confusions met in early printed type, not just manuscript hands.** Incunable and
sixteenth-century founts were cut to imitate the hands this project teaches, and they inherit the
same letterforms — the r-rotunda, the long s, the two-compartment a. A confusion that bites in
Trechsel's 1495 gothic is the same confusion that bites in the textura it copies, and the printed
page is often the cheaper place to demonstrate it because the letterform is uniform across every
occurrence.

---

## 1. Gothic **x** ↔ **r-rotunda (ꝛ)**

**Attested 2026-09-06**, Ockham, *Ordinatio* I d.17 q.1, Lyon: Johannes Trechsel, 1495
(archive.org `A336059`, leaf n376, right column) — during source work for
[[sententiae-daf]]. Full record: `~/wroot-press/sentences/raw/ockham/PROVENANCE.md`.

**The word was *maxime*. Two readers independently transcribed it as the non-word "marie".**

Why it happens: in this fount the **x** is cut with a descending tail curving left below the
baseline, and the **r-rotunda** — the round-shouldered *r* used after *o*, *b*, *p* and other bowed
letters — has a near-identical descending stroke. At the shoulder they differ by little more than
whether the upper element closes. Compress the following *-me* into a ligature-tight cluster, as this
compositor does, and *ma·x·i·me* reads convincingly as *ma·ꝛ·i·e*.

**What makes it dangerous rather than merely hard:**
- ⛔ **It produces a plausible non-word, not an obvious garble.** The reader gets a five-letter string
  that looks like a Latin word and simply is not one, so the error presents as *"the source has a
  compositor's slip"* rather than *"I have misread"*. In the case above it was very nearly recorded
  as a `[sic]` against the print — a public claim about another text that the print never made.
- ⛔ **It inverts sense when the word is an adverb of degree.** *Maxime recedit ab errore Pelagii*
  ("departs as far as possible from Pelagius's error") had been provisionally glossed with candidates
  like *modice* / *parum* ("departs little"), which is the opposite claim, about the opposite party.
  A single letterform decided who was accused of Pelagianism.

**Where to expect it:** any word where *x* follows a bowed letter or sits between minims —
*maxime, proximus, exemplum, dixit, existens* — in textura, rotunda, and the incunable founts cut
from them. The r-rotunda's own environment (after *o, b, p, d, h*) is the tell: if the preceding
letter is **not** bowed, a rotunda has no business there, and the glyph is far more likely an *x*.
That contextual rule is teachable in one screen and is the drill this pair wants.

**How it was actually resolved — and the general method:**
⭐⭐ **Not by magnification.** The 1495 scan was already at its ceiling (1120×1600 is the master;
`page/n.jpg`, IIIF `full/full` and the jp2 all return it). It was resolved by reading the *same
sentence in a different fount*: Gabriel Biel's *Collectorium* quotes Ockham almost verbatim, and the
Brescia 1574 print is **roman type**, where *maxime* is unambiguous
(`bub_gb_BBOVAlqWQBUC` n297, right column).

⚑ **Two readers of one plate are one reading, not two.** Both transcribers converged on "marie"
because they were looking at the same pixels — that is the same evidence twice, not corroboration
([[feedback_briefed-agents-are-not-independent]]). **A control has to differ in its evidence class:**
a different copy, a different edition, a different fount, or a dependent author quoting the passage.
For the learner product this is a lesson in its own right — *check the letter against a witness that
does not share the hand* — and for HTR it is the argument for scoring a model against a second
exemplar of the same text rather than a second run over the same image.

### As a drill

- **Hand:** gothic textura / rotunda, and incunable founts cut from them.
- **Minimal pair:** *maxime* vs. a made-up *marie*; then *proximus* vs. *promus*.
- **The rule to teach:** r-rotunda occurs **only after a bowed letter**. Elsewhere, the tailed glyph
  is an *x*.
- **Cue to withhold at first:** the word itself. If the learner is shown the word, the lexicon does
  the work and the letterform is never actually read — the failure mode
  [[feedback_paleography-scaffold-the-learner]] warns about, where the gap must sit in the text.
