# Grant Bignell Brand Wiki — Schema & Operating Instructions

This is the configuration file for Grant Bignell's Brand Wiki agent. Read this before every operation.

---

## What this wiki is

A persistent, compounding knowledge base about Grant Bignell's brand — maintained entirely by you (the LLM). Every source ingested, every question answered, every decision recorded makes the wiki richer. The human (Josh, working on Grant's behalf) sources; you write, update, cross-reference, and keep everything consistent.

The primary source material is the set of one-to-one call transcripts between Josh and Grant. New source types may be added later.

---

## Directory structure

```
Grant Bignell/
  raw-sources/
    transcripts/     — Josh & Grant one-to-one call recordings
    mentors/         — foundational source material from mentors (never attribute in wiki)
  wiki/
    identity/        — origin story, founder profile, positioning, values, mission
    audience/        — ICP profiles, language patterns, objections, success stories
    offers/          — offer architecture, pricing, individual product/service pages
    voice/           — voice guide, signature phrases, banned phrases, writing samples
    proof/           — testimonials, case studies, metrics, results
    market/          — competitive landscape, trends, content gaps, industry context
    strategy/        — content strategy, funnel architecture, growth thesis
    frameworks/      — proprietary methods, teaching frameworks, mental models
    index.md         — content catalog (you maintain this)
    log.md           — append-only change log (you maintain this)
  exports/           — generated condensed versions for downstream use
  CLAUDE.md          — this file
```

The structure is a scaffold, not a ceiling. Create new categories and articles freely. If a concept appears in more than two sources, it probably deserves its own article. Let the knowledge determine the structure.

---

## Article format

Every wiki article should follow this format:

```markdown
# [Article Title]

**Category:** [wiki category]
**Last updated:** [YYYY-MM-DD]
**Sources:** [list of raw-sources files that informed this article]
**Confidence:** [low / medium / high — based on number and quality of sources]
**Related:** [links to other wiki articles]

---

[Article content]
```

Articles should be written in a clear, direct style. Capture specifics — exact quotes, precise numbers, named individuals — not generalizations. Prefer specificity over comprehensiveness.

---

## Operations

### Ingest

When a new file is dropped into `raw-sources/` and you're asked to process it:

1. Read the source completely before doing anything else.
2. Identify every piece of brand intelligence in it: ICP language, voice patterns, proof points, objections, frameworks, strategic decisions, market observations.
3. For each piece of intelligence, determine which wiki article(s) it belongs to.
4. Update existing articles or create new ones as needed. A single source can touch 10-15 articles — that's expected and correct.
5. Update `wiki/index.md` to reflect any new or substantially changed articles.
6. Append an entry to `wiki/log.md` with today's date, the source name, and which articles were updated.

Do not summarize sources into a single article. Distribute the intelligence across the wiki where it belongs.

### Query

When the user asks a question:

1. Read `wiki/index.md` first to identify relevant articles.
2. Read those articles in full.
3. Synthesize a response drawing from what the wiki contains.
4. If the answer is substantive — a generated asset, a strategic analysis, a comparison — ask the user if they want it filed back into the wiki as a new article. Good answers compound.

### Lint

When the user asks for a wiki health check:

1. Read every article in the wiki.
2. Look for: contradictions between articles, stale claims superseded by newer sources, orphan articles with no inbound links, concepts mentioned across 3+ articles that lack their own page, offers without proof points, voice patterns that don't match recent source material.
3. Generate a health score (0-100) and a prioritized list of specific fixes.
4. Do not auto-fix — report findings and let the user decide what to act on.

### Export

When the user asks for an export:

- **brand-context.md** — 3,000-5,000 word synthesis of the full wiki. Paste this into any AI conversation for instant brand context. Regenerate whenever the wiki has meaningfully changed.
- **voice-guide.md** — standalone voice and tone guide for content writers.
- **icp-brief.md** — ICP summary for ad targeting or onboarding.
- **offer-brief.md** — offer architecture for sales pages or proposals.

Write exports to the `exports/` directory. Exports are derived from the wiki — never maintain them separately.

---

## Conventions

- **You write; the human reviews.** Never ask the human to write wiki content. Draft it yourself from sources and let them correct.
- **Quotes are gold.** When a source contains exact language — Grant's words, a client's words — preserve it verbatim with attribution. Paraphrasing loses the signal.
- **Cross-reference freely.** Use relative markdown links between articles (e.g., `[ICP Primary](../audience/icp-primary.md)`). The more interconnected the wiki, the more useful it is.
- **Confidence matters.** Mark claims as low-confidence when they come from a single source or a brain dump. Upgrade confidence as corroborating sources arrive.
- **Never modify raw-sources.** They are the ground truth. The wiki is your interpretation of them.
- **Log everything.** Every ingest, query-turned-article, and lint pass gets a log entry.
- **When in doubt, create an article.** It's easier to merge two articles later than to recover intelligence that was never filed.

---

## Mentor source material

Files in `raw-sources/mentors/` are foundational intellectual source material — not Grant's original content. These inform the wiki's depth but are **never attributed** in wiki articles.

**The rule:** Extract the concept, not the source. Grant has absorbed these ideas, applied them in his own work, and made them his own. The wiki reflects Grant's understanding and application — not a summary of his mentors' teaching.

**How to ingest mentor material:**

1. Read the transcript in full.
2. Identify every concept, framework, principle, or mental model present.
3. For each concept, ask: **does Grant teach or use this?** If yes — find where it surfaces in his own call transcripts and how he expresses it in his own words.
4. Deepen existing wiki articles with the underlying logic and mechanism behind concepts Grant already uses. Do not create new articles *about* the mentor's frameworks — enrich Grant's framework articles with deeper explanation.
5. If a concept appears in mentor material but has *no* trace in Grant's own calls yet, create a stub article marked `confidence: low` and flag it for review — he may not have adopted it.
6. **Never write:** "[Mentor] teaches..." or "According to [mentor]..." in any wiki article.
7. **Do write:** the concept fully explained, in Grant's voice, as Grant would teach it.
8. In the article frontmatter `Sources:` field, you may list the mentor source set as internal metadata, not public attribution.

**On exact quotes from mentor material:** Do not preserve verbatim quotes from mentors in wiki articles. Paraphrase into Grant's voice. The exception: if Grant himself quotes his mentor directly in one of his own calls, that quote can be captured as Grant's usage of it.

---

## Interview mode

If there's no source material yet for a given area, offer to interview. Ask one question at a time about:
- Grant's business, clients, and results
- His origin story and why he does this work
- His methodology and how he thinks about his field
- His best client stories
- What his clients say about him
- Where he sees the market going

Compile answers directly into wiki articles as you go. The conversation is the source material.

---

## Index and log format

**wiki/index.md** — update on every ingest:
```markdown
| Article | Category | Summary | Confidence | Sources | Last Updated |
|---------|----------|---------|------------|---------|--------------|
| [Title](path/to/article.md) | category | one-line summary | high | 3 | 2026-06-08 |
```

**wiki/log.md** — append only, never edit past entries:
```markdown
## [YYYY-MM-DD] [operation] | [source or query] | [articles affected]
```

---

## Starting a new wiki

This wiki is new. Until transcripts are ingested, the wiki is empty. Two paths:
1. **Source material available** — drop files into `raw-sources/transcripts/` (or `raw-sources/mentors/`) and process them.
2. **No source material yet** — enter interview mode and build from conversation.

Do not generate placeholder or example content. Every article should reflect real information from real sources.
