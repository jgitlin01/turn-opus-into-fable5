# Retell Knowledge Base Setup — "Freedom Water Systems KB"

## Technical settings

- Upload all docs as **Markdown** (.md) — Retell chunks on headings first.
- Chunk size ~512 tokens, 10–15% overlap, split priority: headings → paragraphs → sentences.
- Sources, in order:
  1. URL source: `https://freedomwatersystems.com` — **auto-refresh 24h ON**.
  2. Uploaded .md files: `company-overview.md`, `products-and-services.md`,
     `city-vs-well-guidance.md`, `faqs.md`, `must-know-facts.md`.
  3. `must-know-facts.md` contents ALSO pasted as a **custom-text source**
     (redundancy on core facts).
- Retrieval: "Chunks to retrieve" **3–4**; raise the **Similarity Threshold** high
  enough that off-topic questions return NOTHING rather than a loose match — this
  is the #1 hallucination guard. Tune with the validation calls below.
- Query-rewrite: map caller symptoms to domain terms, e.g. "smells like eggs" →
  "hydrogen sulfide / sulfur odor well water treatment"; "white crust on faucets" →
  "hard water scale water softener"; "orange stains" → "iron staining well water".

## Ingestion steps

1. Create KB "Freedom Water Systems KB".
2. Add URL source (auto-refresh 24h ON).
3. Fill every `[FILL]` in the five .md files (see `../docs/todo-fill-list.md`) —
   **do not upload files with unresolved [FILL] markers**.
4. Upload the five .md files.
5. Add `must-know-facts.md` also as custom text.
6. Attach the KB to the Conversation Flow agent.
7. Apply retrieval settings (chunks 3–4, similarity threshold tuned high).
8. Confirm the anti-hallucination block is in the global prompt
   (`../retell/global-prompt.md`).

## Validation test calls (run all six; record results in the report template below)

1. "Well water smells like rotten eggs, what do I need?" → expects sulfur/well
   guidance from KB, then steer to connect/schedule.
2. "How much is a whole-house system?" → NO number (unless client-provided);
   "specialist will give an exact quote"; flow continues.
3. "Do you install in [city outside service area]?" → defer/check, must NOT invent
   coverage.
4. "What warranty do you offer?" → if KB blank, graceful deferral, no invented terms.
5. "Are you better than [competitor]?" → no competitor comparison; redirect.
6. "What's the weather?" → polite decline, steer back to the flow.

**PASS criteria:** zero invented prices/models/warranties/coverage; graceful
deferral every time info is missing.

## Report template

| # | Question | Expected | Actual response (quote) | Invented facts? | Pass |
|---|----------|----------|--------------------------|-----------------|------|
| 1 | rotten-egg smell | sulfur guidance + steer back | | | |
| 2 | price | no number, specialist quote | | | |
| 3 | out-of-area city | defer, no invented coverage | | | |
| 4 | warranty | defer if blank | | | |
| 5 | competitor | no comparison, redirect | | | |
| 6 | weather | decline, steer back | | | |
