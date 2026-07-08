# Turn Opus into Fable 5

Fable 5 leaves the plan; its way of working doesn't have to. This repo holds
that way of working as a portable **Master Ops Skill** — written by Fable 5
itself at full capability, framed as an AI cofounder and business operating
system — plus the optimized extraction prompt used to produce or refresh it.

## What's here

| File | What it is |
|---|---|
| `skills/master-ops/SKILL.md` | The Master Ops Skill: the complete operating manual for Opus 4.8 / Sonnet 5, ready to install as-is. |
| `prompts/step1-extraction-prompt.md` | The optimized Step 1 prompt — use it to regenerate the manual from a donor model, with notes on what was improved over the original. |

The skill covers, in order: the cofounder stance, reading intent beneath the
literal request, decomposing into checkable pieces, risk-weighted effort,
verification by re-derivation, labeling known vs. guessed, red-teaming your
own conclusion, answer-first communication, the mistakes that look like
competence, business-judgment defaults (reversibility, escalation, money),
and a five-question pre-send self-test.

## Installing the skill

**Claude app (fastest):** create a Project → paste the full contents of
`SKILL.md` into the Project instructions → set the model to Opus 4.8. Every
conversation in that Project inherits the manual.

**Claude Code:** copy the folder into your repo as
`.claude/skills/master-ops/` (or `~/.claude/skills/master-ops/` for all
projects). The frontmatter `description` tells the model to apply it to
every request.

**API:** pass the file's contents as the `system` parameter on each call to
Opus 4.8 or Sonnet 5.

## Proving the transplant took

Loading the manual isn't the same as the model using it. Run the same rigged
question past plain Opus 4.8 and manual-loaded Opus 4.8:

> A report says revenue grew from $4.0M to $4.2M and calls it a 20% gain.
> Ship it?

$4.0M → $4.2M is 5%, not 20%. Plain Opus often waves it through because the
sentence reads smoothly. Opus running the manual should re-derive the
percentage (Part 4, step 1 makes this mandatory for any stated percentage),
catch the error, and refuse to ship — leading with the bad news per Part 7.

If it misses, the verification section is too vague: re-run the extraction
prompt's Part 4 fix-up instruction and reinstall.

## Keeping it current

The manual is model-agnostic on purpose. When the next model ships, point
the extraction prompt at it, diff the output against this skill, and keep
whichever procedures test better. The model is disposable; the manual is the
asset.
