# CLAUDSH

CLAUDSH is an exploratory research project for computational analysis of Quranic text. It combines a small Arabic/English corpus with Python utilities for text lookup, normalization, root-oriented analysis, word frequencies, character-based similarity, Markov transition counts, and Shannon entropy. A React/Vite interface provides a home page and a dashboard prototype for presenting analysis concepts.

The project is best understood as a research prototype and codebase for experimentation. It does not currently provide a complete Quran corpus, a production analysis service, or a validated scholarly interpretation engine.

## Current status

The repository is in active prototype development. The checked-in dataset currently contains 2 surahs, 9 verses, and 32 word instances. The Python modules contain working utilities, while several functions and the end-to-end pipeline remain partial. The web dashboard uses embedded sample values and is not connected to the Python analysis modules.

## What is implemented

- **Corpus access:** `python/quran_data.py` loads `data/quran.json`, builds word and root indexes, retrieves surahs and verses, searches words, and reports corpus statistics.
- **Arabic text utilities:** `python/linguistic_analysis.py` provides diacritic removal, character normalization, simplified prefix/suffix root extraction, word analysis, morphological summaries, and character-based related-word helpers.
- **Frequency and similarity analysis:** `python/mathematical_analysis.py` calculates word/root frequencies, per-surah statistics, repeated-word patterns, and Levenshtein, Jaccard, cosine, and combined character-based similarity scores.
- **Information theory:** `src/information_theory/entropy_calculator.py` implements Shannon entropy and redundancy calculations. Conditional entropy is still a placeholder, and KL divergence assumes compatible, non-zero distributions.
- **Markov counts:** `src/local_analysis/markov_chains.py` builds N-order transition counts and normalized transition matrices and identifies a limited class of absorbing states. Stationary-distribution calculation is still a placeholder.
- **Web prototype:** `client/` contains React pages at `/` and `/dashboard`; `server/` contains the Express server, OAuth plumbing, and a tRPC router with system and authentication procedures.

## Repository structure

```text
CLAUDSH/
├── data/quran.json             Checked-in corpus used by the Python utilities
├── python/                     Corpus, linguistic, frequency, and similarity modules
├── src/                        Preprocessing, Markov, entropy, and pipeline prototype
├── client/                     React/Vite frontend and dashboard prototype
├── server/                     Express/tRPC server and authentication plumbing
├── docs/                       Project and existing technical documentation
├── config.yaml                 Analysis and output configuration draft
├── package.json                Node.js scripts and dependencies
├── requirements.txt            Python dependencies
└── ROADMAP.md                  Longer-term planned work
```

## Setup

Prerequisites:

- Node.js compatible with the repository dependencies (Node.js 22 is used in the existing setup notes)
- pnpm
- Python 3.11 or newer
- A MySQL/TiDB database only if you are working on the database-backed server configuration

Install dependencies from the repository root:

```bash
git clone https://github.com/badreddine023/CLAUDSH.git
cd CLAUDSH
pnpm install
python3 -m pip install -r requirements.txt
```

The server reads environment variables through `dotenv`. Authentication and database-backed features require the corresponding project environment configuration; do not commit credentials. The checked-in Python corpus utilities can be used without a database.

## Usage

Start the web development server:

```bash
pnpm dev
```

The server chooses an available port beginning with `3000` (the Vite development setup may expose the frontend on its configured port). The available routes are `/` and `/dashboard`. The current dashboard is a presentation prototype and displays embedded sample data.

Run the implemented Python utilities directly:

```bash
python3 python/quran_data.py
python3 python/mathematical_analysis.py
```

Use the modules from Python for focused analysis, for example:

```python
from python.quran_data import QuranData
from python.mathematical_analysis import analyze_quran_file
from src.information_theory.entropy_calculator import calculate_shannon_entropy

quran = QuranData("data/quran.json")
print(quran.get_statistics())
print(analyze_quran_file("data/quran.json").keys())
print(calculate_shannon_entropy(["a", "b", "a"]))
```

The `src/main_pipeline.py` file is an early orchestration prototype. It is not presented as a supported end-to-end command because its preprocessing assumptions do not yet match the checked-in dataset schema and its result-saving step is incomplete.

## Validation

The Node.js scripts supplied by the repository are:

```bash
pnpm check   # TypeScript type check
pnpm test    # Vitest tests under server/
pnpm build   # Vite frontend build and server bundle
```

The repository currently contains one server test file. Run the Python smoke checks or module entry points after installing the requirements. See [`docs/PROJECT_OVERVIEW.md`](docs/PROJECT_OVERVIEW.md) for the latest audit notes and known validation issues.

## Roadmap

Near-term work is to align the corpus schema with preprocessing, complete the unfinished entropy and Markov calculations, add tests for the Python modules, connect the dashboard to real analysis results, and expose only verified server procedures. Longer-term items in [`ROADMAP.md`](ROADMAP.md) include cross-surah analysis, semantic-field methods, visualizations, exports, and optional research integrations. Those items are plans, not current capabilities.

## Explicit limitations

- The checked-in corpus is a small development dataset rather than the complete Quran.
- Simplified root extraction and character-level similarity are heuristics; they are not a substitute for a validated Arabic morphological or semantic analysis.
- The dashboard charts and headline metrics are sample presentation data and should not be read as computed findings.
- The server tRPC router does not currently expose Quran or analysis endpoints; the older API document describes intended interfaces rather than routes verified in the current code.
- Conditional entropy, stationary distributions, and several roadmap modules are incomplete or placeholders.
- No scholarly conclusions or claims about religious meaning are established by this software. Results require independent linguistic, statistical, and scholarly review.

## License

The repository metadata declares MIT, but a `LICENSE` file is not currently present in the checkout. Add and review a license file before distributing the project as an MIT-licensed work.
