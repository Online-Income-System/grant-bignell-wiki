# Grant Bignell Brand Wiki — Change Log

Append-only. Never edit past entries.

## 2026-06-08 | setup | scaffold created | Directory structure, CLAUDE.md, empty index.md and log.md created. Awaiting first transcript ingest.

## 2026-06-08 | ingest | 11 call transcripts (Feb–Nov 2025: Planning Sessions, Science of Selling, Connect, Grow By Chat) | First full ingest. Moved transcripts into raw-sources/transcripts/. Created 28 articles across all 9 categories.
- identity/: origin-story, founder-profile, positioning, values
- audience/: icp-and-segments, buyers-vs-recipients, language-patterns, objections
- offers/: offer-architecture, between-the-20s-presentation, workshops, life-plan-one-to-one, youth-program, mens-health-tours
- voice/: voice-guide, signature-phrases
- proof/: results-and-proof-points, testimonials
- market/: market-context, competitive-positioning
- strategy/: growth-thesis, messaging-and-positioning-strategy, digital-presence
- frameworks/: between-the-20s, game-plan-for-life, honest-feedback, emotional-check-in, build-your-teams
- index.md populated with all 28 articles.
- Per Josh's instruction: deliberately EXCLUDED Josh's personal details, the exact Josh↔Grant commercial offer/engagement (funnel/ads/coaching pricing, course), and Grant's login credentials (present in Feb 24 transcript). Wiki captures Grant's brand only.

## 2026-06-08 | sanitise + deploy-prep | (no new sources) | Per Josh: removed/softened candid internal notes about Grant so the published wiki is comfortable for him to read — affected objections (removed "internal objections" section), founder-profile, buyers-vs-recipients, origin-story, growth-thesis, offer-architecture, index. Added MkDocs + Netlify config (mkdocs.yml, netlify.toml, requirements.txt, README.md, .gitignore) to publish the wiki as a permanent GitHub→Netlify site, mirroring the main Brand Wiki. raw-sources/ gitignored (keeps transcripts + credentials local).
