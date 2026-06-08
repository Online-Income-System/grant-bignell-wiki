# Grant Bignell — Big Talk Brand Wiki

A living knowledge base about Grant Bignell's brand (Big Talk), built from one-to-one call transcripts. It exists to give full, accurate context for working on Grant's projects — writing in his voice, knowing his offers, audiences, frameworks, and proof.

**Maintained by:** Claude, following the operating instructions in `CLAUDE.md`.

---

## What's in here

```
wiki/
  identity/     — Positioning & brand name, origin story, founder profile, values
  audience/     — ICP & segments, buyers vs recipients, language patterns, objections
  offers/       — Offer architecture + Between the 20s, workshops, one-to-one, youth, men's tours
  voice/        — Voice guide, signature phrases
  proof/        — Results & proof points, testimonials
  market/       — Market context, competitive positioning
  strategy/     — Growth thesis, messaging & positioning, digital presence
  frameworks/   — Between the 20s, game plan for life, honest feedback, emotional check-in, build your teams
  index.md      — Full article catalog
  log.md        — Change log (append-only)
exports/        — Generated summaries for use in other AI conversations
raw-sources/    — Source transcripts (ground truth; never edited)
CLAUDE.md       — Operating instructions for the wiki agent
```

---

## Run it locally

```bash
pip install -r requirements.txt
mkdocs serve      # live preview at http://127.0.0.1:8000
mkdocs build      # outputs the static site to ./site
```

## Deploy to Netlify

Two options:

1. **Instant (drag & drop):** run `mkdocs build`, then drop the generated `site/` folder onto https://app.netlify.com/drop — you get a live URL in seconds.
2. **Permanent (continuous deploy):** push this folder to a Git repo and connect it in Netlify. The included `netlify.toml` already sets the build command (`pip install -r requirements.txt && mkdocs build`) and publish directory (`site`), so Netlify rebuilds on every push — the same setup as the main Brand Wiki.
