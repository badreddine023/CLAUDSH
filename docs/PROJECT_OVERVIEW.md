# Project overview

This document records the implementation boundary of the current CLAUDSH checkout. It complements the root README with an audit of the data model, executable areas, and gaps that affect reproducibility.

## Project scope

CLAUDSH is organized around two related experiments:

1. A Python corpus and analysis layer for Quranic text. It supports lookup and indexing, Arabic normalization, simplified root-family heuristics, word/root frequency summaries, character-based word similarity, Markov transition counts, and Shannon entropy.
2. A TypeScript web prototype. It provides a React home page and dashboard, an Express server, OAuth plumbing, and a small tRPC router for system and authentication procedures.

The repository also contains a roadmap for broader information-theoretic, semantic, network, and visualization work. The roadmap should not be read as an inventory of completed features.

## Data and reproducibility

`data/quran.json` is the input used by the Python modules. At the time of this audit it contains 2 surahs, 9 verses, and 32 word instances, with Arabic text, English translation, transliteration, word records, roots, and part-of-speech fields. `config.yaml` describes a larger intended analysis configuration, but its paths and settings are not all consumed by the current code.

The Python data model is internally uneven: `QuranData` reads `verseList`, while `src/preprocessing/text_processor.py` iterates `verses`. The preprocessing function also leaves roots, part-of-speech, roles, and themes unset. This is why the orchestration file is documented as a prototype rather than a reproducible full-corpus pipeline.

## Web surface

The frontend defines routes for `/` and `/dashboard`. The dashboard includes charts labelled for entropy, Markov chains, glocality, and semantic fields, but its arrays are literals in the React component. It does not fetch results from the Python modules.

The current tRPC router exposes `system` and `auth.me`/`auth.logout`. `server/routers.ts` contains no Quran or analysis procedures. The endpoint examples in `docs/API_DOCUMENTATION.md` therefore describe intended API shape, not routes verified in this checkout.

## Useful local checks

From the repository root:

```bash
pnpm check
pnpm test
pnpm build
python3 python/quran_data.py
python3 python/mathematical_analysis.py
```

The Python entry points operate on the checked-in JSON file. Node checks depend on the local installation and environment. TypeScript checking currently reports an invalid `HeatmapChart` import from `recharts` in `client/src/pages/AnalysisDashboard.tsx`; the current test installation also reports a missing platform-specific Rollup optional dependency before Vitest starts. These are repository/environment issues, not documentation failures.

## Suggested next steps

- Choose one canonical corpus schema and make preprocessing, analysis, and tests use it consistently.
- Replace heuristic root extraction with a documented, validated morphology source or clearly label all derived fields.
- Add unit tests for corpus lookup, frequency calculations, entropy edge cases, and Markov transitions.
- Connect the dashboard to computed data or label every example as illustrative in the UI.
- Implement server procedures only after their request and response contracts are tested.
- Add the declared license file and contribution guidance if the project is intended for external contributors.
