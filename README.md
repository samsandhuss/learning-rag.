# learning-rag

**I'm a platform product owner who learns AI by building it.** This repo holds hands-on prototypes covering retrieval-augmented generation (RAG), evaluation and platform engineering. I build them to understand the trade-offs my engineering teams face, not just talk about them.

**Headline result:** retrieval over my own learning notes (6 notes, 44 chunks) scores **hit rate @3 = 100%** and **MRR = 1.00** on 8 test questions, measured automatically on every run.

| Project | What it shows |
|---|---|
| **This folder** | Learning notes → ChromaDB vector database, with retrieval evaluation built in |
| [`sleep-slo/`](sleep-slo/) | My sleep run like a production service: Service Level Objectives, error budget, evaluation gate, ChromaDB, Kubernetes, Terraform and CI/CD |

## Learning notes → ChromaDB

One command loads my notes, splits them into chunks, embeds them, stores them in ChromaDB, runs a set of test questions, scores how well the search found the right note, and opens an HTML report.

![Report](docs/report.png)

## Run it

```bash
pip install -r requirements.txt
python run_pipeline.py
```

Ask your own question:

```bash
python run_pipeline.py --ask "what is ALCOA+?"
```

Use a neural embedding model (downloads once, needs internet):

```bash
python run_pipeline.py --embed minilm
```

## What happens

| Step | What it does |
|---|---|
| 1. Load | Reads every `notes/*.md` file (first line `# Title`) |
| 2. Chunk | Splits into 2-sentence chunks with 1 sentence of overlap, so ideas aren't cut in half |
| 3. Embed | Turns each chunk into a vector. Default is LSA (TF-IDF + SVD), which runs offline; `--embed minilm` uses all-MiniLM-L6-v2 |
| 4. Store | Saves chunks, vectors and source metadata in a local ChromaDB collection (cosine distance) |
| 5. Evaluate | Runs `questions.json` and scores **hit rate @3** (right note in the top 3) and **MRR** (how high it ranked) |
| 6. Report | Writes `report.html`: pipeline stats, scores, a 2D map of the vector space, and the top chunks per question |

## Why the eval step

A retrieval system you can't measure is one you can't trust or improve. Each test question names the note that should answer it, so every change to chunking, embeddings or notes gets a score you can compare with the last run.

## What I learned

- **Evaluation comes first.** Without a test set, "it feels better" is the only signal, and that's how AI products drift.
- **A perfect score on a small set isn't the finish line.** 100% on 8 questions means the test set needs harder, paraphrased questions before the score means much.
- **Offline vs neural embeddings is a product trade-off.** LSA is free, fast and private; a neural model like MiniLM handles meaning better but adds a download and a dependency.

## Next

- Grow the test set with harder, paraphrased questions and compare LSA with MiniLM
- Add an LLM answer step on top of retrieval, with answer-quality evals
- Run the eval as a CI gate so a drop in score blocks the change

## Add your own notes

Drop a `.md` file into `notes/`, add a question to `questions.json` with the note it should find, and run it again.
