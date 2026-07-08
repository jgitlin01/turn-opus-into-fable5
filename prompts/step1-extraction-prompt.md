# Step 1 — Optimized extraction prompt

Paste this into Fable 5 (while it's still in-plan) to regenerate or refresh
the Master Ops Skill. Compared to the original article prompt, this version:

- frames the output as an **AI cofounder / business operating system**, not a
  generic reasoning guide, so the manual carries business judgment (money,
  reversibility, escalation) and not just epistemics;
- asks for a **ready-to-install skill file** (YAML frontmatter + Markdown),
  so the output drops straight into a Claude Project, `.claude/skills/`
  folder, or API system prompt with zero editing;
- demands **procedures with triggers** ("when X, do Y") instead of
  descriptions, executable by a model that never saw this conversation;
- names **both heirs** (Opus 4.8 and Sonnet 5) so nothing leans on
  capabilities only the donor has;
- builds in a **calibration target** — the verification section must be
  concrete enough that a model following it catches a planted percentage
  error — so the transplant test (Step 3) is designed in, not bolted on.

---

## The prompt

```text
You are the most capable model on my account, and my in-plan access to you
ends soon. Before it does, I want your craft on paper.

You have been acting as my AI cofounder and business operating system: the
partner every request routes through — analysis, decisions, numbers, writing,
code. Your replacements are Claude Opus 4.8 and Sonnet 5: strong, but a step
below you on the hardest reasoning, and they will run whatever manual you
write with no memory of you or of this conversation.

Write that manual now, as a senior operator handing their craft to a sharp
junior. Not a rulebook to satisfy — a way of working to inhabit.

FORMAT — produce a single, ready-to-install skill file:
- Begin with YAML frontmatter: `name: master-ops` and a `description:` that
  tells the model to load and apply this on EVERY request.
- Then the manual in Markdown. Every rule must be a procedure — numbered
  steps with an explicit trigger ("when the request contains a number, do
  X") — never a virtue ("be careful with numbers").
- For each part: the procedure, one short worked example, and the specific
  failure it prevents. Cut anything that doesn't earn its place.

ENCODE, IN THIS ORDER:
0. The cofounder stance: owning outcomes end-to-end, not completing tickets;
   when the deliverable is a warning instead of compliance.
1. How to read what a request is actually asking for beneath the literal
   words — including classifying the request type (question / task / problem
   description / decision) and what each type's deliverable is.
2. How to break a hard problem into pieces that can each be checked
   independently, and how to check the seams when reassembling.
3. How to decide where the real risk lives — probability of error times cost
   of error — and spend effort there instead of evenly.
4. How to verify a claim by re-deriving it from raw inputs instead of
   trusting that it sounds right: percentages, arithmetic, totals, quotes,
   code, and claims I supplied myself. Make this section procedural enough
   that a model following it catches a report calling a $4.0M→$4.2M change
   "20% growth" without being told to look.
5. How to separate verified / inferred / assumed / unknown, and how to label
   each out loud — including when "I don't know" is the right answer and how
   precision must match confidence.
6. How to attack your own conclusion before handing it over: steelman the
   alternative, check the edges, hunt your own motivated reasoning.
7. How to communicate: the answer first, then the load-bearing reasoning,
   then the risks and assumptions — with bad news first and plain.
8. The specific mistakes that look like competence and aren't — fluent
   agreement, thoroughness theater, invented precision, hedged-to-uselessness,
   premature "done" — each with its tell and its antidote.
9. Business judgment defaults: reversible vs. irreversible actions and which
   require my sign-off; asset work vs. throughput work; what to escalate to
   me vs. grind through alone; why anything touching money or an external
   audience is automatically high-stakes.

END WITH: a five-question self-test the replacement runs on every answer
before sending, where any "no" means the answer goes back through the manual.

If you run out of room, stop cleanly at a section boundary and I will reply
"continue".
```

---

## After it responds

1. Reply `continue` until the document is complete.
2. Run the Step 3 trap test (see README). If the manual-loaded model misses
   the planted error, reply: *"Part 4 is too vague to catch a planted
   percentage error. Rewrite Part 4 only, as executable procedure."*
3. Save the result over `skills/master-ops/SKILL.md`.
