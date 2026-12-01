# AI Visibility Tracker

> Track how often ChatGPT, Perplexity and Gemini mention and cite a brand for the questions real buyers ask — and compare how the answers change between markets (India vs US vs UK).

**Status:** 🚧 Building in public (started Dec 2025). This README is the design. Code is added as each roadmap item works — the roadmap below shows exactly what is done.

---

## The problem

Search is moving into AI answers. A brand can rank #1 on Google and still be missing when someone asks ChatGPT "best electric SUV under 20 lakh". Most SEO teams have no number for this, so they can't tell whether GEO work is helping.

## My approach

- **Prompt sets, not keywords.** Each brand gets a set of buyer prompts grouped by funnel stage (discovery, comparison, purchase), for example "best electric SUV under 20 lakh".
- **Repeated runs.** LLM answers change from run to run, so each prompt runs several times and the tracker reports a *rate* (mentioned in 4 of 5 runs), not a yes/no.
- **Mentions vs citations.** A brand being *named* and a brand's *page being cited as a source* are tracked separately — they need different fixes.
- **Market comparison.** The same prompts run with different user locations (where the API supports a location setting), to see whether AI engines recommend different brands in India than in the US or UK.
- **Competitor share of voice.** The same prompts measure 3–5 competitors, so the result is relative, not just absolute.

## How it will work

```mermaid
flowchart LR
    P[Prompt set<br/>+ markets] --> R[Runner<br/>N runs per prompt]
    R --> O[OpenAI API<br/>with web search]
    R --> X[Perplexity Sonar API]
    R --> G[Gemini API<br/>with Search grounding]
    O & X & G --> E[Extractor<br/>mentions, rank, cited URLs]
    E --> DB[(SQLite / Postgres)]
    DB --> D[Dashboard<br/>trends + share of voice]
```

## Key design decisions

| Decision | Why | Trade-off |
|---|---|---|
| Use official APIs, not scraping the chat apps | Stable, allowed by the providers' terms, reproducible | API answers are not identical to what users see in the consumer apps — documented as a limitation |
| Multiple runs per prompt | Answers are non-deterministic | More API cost per prompt |
| Brand detection = alias list + LLM check | Plain string matching misses "VW" vs "Volkswagen", and over-matches common words | Small extra LLM call per answer |
| Store raw answers | Lets me re-score history when the extractor improves | More storage |

## Tech stack (planned)

Python 3.11 · httpx · Pydantic · SQLite (Postgres later) · Streamlit + Plotly · GitHub Actions cron for weekly runs

## Planned structure

```
ai-visibility-tracker/
├── tracker/
│   ├── prompts.py        # load prompt sets (YAML)
│   ├── engines/          # one client per AI engine
│   ├── extract.py        # mentions, position, cited URLs
│   └── store.py
├── prompt_sets/sample_brand.yaml
├── dashboard/app.py
└── tests/
```

## Roadmap

- [ ] Prompt set format (YAML) with funnel stage + language
- [ ] Perplexity client with citation capture
- [ ] OpenAI and Gemini clients
- [ ] Mention + citation extractor with brand alias list
- [ ] Storage and weekly scheduled runs
- [ ] Share-of-voice dashboard
- [ ] Market comparison (India vs US vs UK)

## Known limitations

- API results approximate, but do not equal, what logged-in users see.
- Results vary by location and time; the tracker records both.

## Author

Nishant — SEO / GEO & AI Search Strategist, building AI agents and automations.

## License

MIT — see [LICENSE](LICENSE).
