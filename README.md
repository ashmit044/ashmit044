# Ashmit Vohra

I build small ML systems that can explain themselves.

I'm a Computer Science (AI & ML) student in India. Most of my projects start with the same irritation: a model gives an answer, but not the reason. So I keep building the version that shows its work — citations, decision paths, the exact words that tipped a classification, the last cent in a split bill.

```text
messy input  →  a small system  →  an answer you can interrogate
```

Lately that means retrieval-augmented generation, NLP, and model interpretability. I'm currently digging into vector database optimization and attention mechanisms, usually by building something until it breaks in an instructive way.

## Questions I've built things to answer

**Can a research paper answer back?**
[PaperMind AI](https://github.com/ashmit044/papermind-ai) — parses academic PDFs, retrieves with FAISS + BM25, and answers with page-level citations. It can also compare papers, check claims against the evidence it found, and draw concept graphs. Summaries are easy; grounded answers are the interesting part.

**Why did the model call this spam?**
[Spam Email Detector](https://github.com/ashmit044/spam-email-detector) — TF-IDF + Naive Bayes in a Streamlit app, with the spam-leaning and ham-leaning words laid out so the verdict isn't a black box.

**What would have to change for this student to pass?**
[Student Pass/Fail Predictor](https://github.com/ashmit044/student-pass-fail-predictor) — a Decision Tree you can actually read, with eligibility rules kept separate from the model and every prediction explained by its thresholds.

**Did I just commit my `.env`?**
[EnvGuard](https://github.com/ashmit044/envguard) — a Git pre-commit guard and GitHub Action that catches tracked or unignored environment files without ever reading what's inside them.

**What breaks when people browse differently?**
[modecheck](https://github.com/ashmit044/modecheck) — local Playwright stress tests for narrow screens, dark mode, reduced motion, and forced colors. The parts of a page that quietly disappear at desktop defaults.

**Can a habit tracker feel like a place?**
[HabitForge](https://github.com/ashmit044/habit-forge) — habits earn progress across five evolving virtual realms, from a garden to a space colony. Less streak guilt, more world-building.

**Can my terminal make me remember things?**
[Flashcard Quiz CLI](https://github.com/ashmit044/flashcard-quiz-cli) — CS, AI, and ML flashcards with custom JSON decks and SM-2 spaced repetition. No account, no feed, just due cards.

**Who owes what, exactly?**
[Tip & Bill Splitter](https://github.com/ashmit044/tip-calculator) — splits restaurant bills down to the last cent, including uneven shares. Rounding errors are where friendships go to die.

## How I like to build

- **Citations over confidence.** If a system can't point to its evidence, it's guessing with good posture.
- **Small and runnable beats grand and theoretical.** A CLI that works today teaches more than an architecture diagram.
- **Local where it counts.** Papers, env files, and accessibility tests shouldn't need to leave your machine to be useful.
- **Exactness is a feature.** The last cent, the page number, the threshold — details are the product.

## Tools I reach for

Python most days, with PyTorch and Scikit-Learn for models, Sentence-Transformers and FAISS for retrieval, Streamlit when something needs a face quickly, and Typer/Rich when it belongs in a terminal. Pandas, NumPy, NetworkX, Plotly, and Matplotlib for looking at data; Docker and GitHub Actions for shipping it without drama. SQL and HTML/CSS when the job calls for them.

---

If something here breaks in an interesting way, open an issue — that's usually where the next project starts.
