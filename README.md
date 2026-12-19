<div align="center">

<img width="100%" src="assets/hero.svg" alt="Ashmit Vohra — systems that show their work, with his projects mapped in orbit around a core" />

<sub><a href="#systems">SYSTEMS</a> &nbsp;·&nbsp; <a href="#operating-principles">PRINCIPLES</a> &nbsp;·&nbsp; <a href="#stack">STACK</a></sub>

<br /><br />

<img src="assets/badges/focus-ai-ml.svg" alt="AI / ML" />
<img src="assets/badges/focus-nlp.svg" alt="NLP" />
<img src="assets/badges/focus-rag.svg" alt="RAG systems" />
<img src="assets/badges/focus-python.svg" alt="Python" />
<img src="assets/badges/focus-open-source.svg" alt="Open source" />

</div>

I'm a Computer Science (AI & ML) student in India. Most of my projects start with the same irritation: a model gives an answer, but not the reason. So I keep building the version that shows its work — citations, decision paths, the exact words that tipped a classification, the last cent in a split bill.

Lately that means retrieval-augmented generation, NLP, and model interpretability. I'm currently digging into vector database optimization and attention mechanisms, usually by building something until it breaks in an instructive way.

<img width="100%" src="assets/signal.svg" alt="Signal path: input, retrieve, reason, cite, answer" />

## Systems

<img width="100%" src="assets/banners/systems.svg" alt="Eight questions. Eight machines." />

Each one starts as a question. Expand a module to see how it answers.

<details>
<summary><b>PaperMind AI</b> — can a research paper answer back?</summary>
<br />

Parses academic PDFs, retrieves with FAISS + BM25, and answers with page-level citations. It can also compare papers, check claims against the evidence it found, and draw concept graphs. Summaries are easy; grounded answers are the interesting part.

<a href="https://github.com/ashmit044/papermind-ai">Open repository →</a>

</details>

<details>
<summary><b>Spam Email Detector</b> — why did the model call this spam?</summary>
<br />

TF-IDF + Naive Bayes in a Streamlit app, with the spam-leaning and ham-leaning words laid out so the verdict isn't a black box.

<a href="https://github.com/ashmit044/spam-email-detector">Open repository →</a>

</details>

<details>
<summary><b>Student Pass/Fail Predictor</b> — what would have to change to pass?</summary>
<br />

A Decision Tree you can actually read, with eligibility rules kept separate from the model and every prediction explained by its thresholds.

<a href="https://github.com/ashmit044/student-pass-fail-predictor">Open repository →</a>

</details>

<details>
<summary><b>EnvGuard</b> — did I just commit my <code>.env</code>?</summary>
<br />

A Git pre-commit guard and reusable GitHub Action that catch tracked or unignored environment files — without ever reading what's inside them.

<a href="https://github.com/ashmit044/envguard">Open repository →</a>

</details>

<details>
<summary><b>modecheck</b> — what breaks when people browse differently?</summary>
<br />

Local Playwright stress tests for narrow screens, dark mode, reduced motion, and forced colors. The parts of a page that quietly disappear at desktop defaults.

<a href="https://github.com/ashmit044/modecheck">Open repository →</a>

</details>

<details>
<summary><b>HabitForge</b> — can a habit tracker feel like a place?</summary>
<br />

Habits earn progress across five evolving virtual realms, from a garden to a space colony. Less streak guilt, more world-building.

<a href="https://github.com/ashmit044/habit-forge">Open repository →</a>

</details>

<details>
<summary><b>Flashcard Quiz CLI</b> — can my terminal make me remember things?</summary>
<br />

CS, AI, and ML flashcards with custom JSON decks and SM-2 spaced repetition. No account, no feed, just due cards.

<a href="https://github.com/ashmit044/flashcard-quiz-cli">Open repository →</a>

</details>

<details>
<summary><b>Tip &amp; Bill Splitter</b> — who owes what, exactly?</summary>
<br />

Splits restaurant bills down to the last cent, including uneven shares. Rounding errors are where friendships go to die.

<a href="https://github.com/ashmit044/tip-calculator">Open repository →</a>

</details>

## Operating principles

<img width="100%" src="assets/banners/principles.svg" alt="Rules the systems obey" />

> **Citations over confidence.** If a system can't point to its evidence, it's guessing with good posture.

> **Small and runnable beats grand and theoretical.** A CLI that works today teaches more than an architecture diagram.

> **Local where it counts.** Papers, env files, and accessibility tests shouldn't need to leave your machine to be useful.

> **Exactness is a feature.** The last cent, the page number, the threshold — details are the product.

## Stack

<img width="100%" src="assets/banners/stack.svg" alt="Tools in orbit" />

<div align="center">

<img src="assets/badges/pytorch.svg" alt="PyTorch" />
<img src="assets/badges/scikit-learn.svg" alt="Scikit-Learn" />
<img src="assets/badges/faiss.svg" alt="FAISS" />
<img src="assets/badges/pandas.svg" alt="Pandas" />
<img src="assets/badges/streamlit.svg" alt="Streamlit" />

<br />

<img src="assets/badges/typescript.svg" alt="TypeScript" />
<img src="assets/badges/playwright.svg" alt="Playwright" />
<img src="assets/badges/docker.svg" alt="Docker" />
<img src="assets/badges/github-actions.svg" alt="GitHub Actions" />
<img src="assets/badges/sql.svg" alt="SQL" />

</div>

```text
models      Sentence-Transformers · Naive Bayes · Decision Trees
retrieval   BM25 · PyMuPDF
interfaces  Typer · Rich · HTML/CSS
data        NumPy · NetworkX · Plotly · Matplotlib
also        Python 3.12+ · Git
```

---

<div align="center">

<sub>IF SOMETHING HERE BREAKS IN AN INTERESTING WAY, OPEN AN ISSUE — THAT'S USUALLY WHERE THE NEXT PROJECT STARTS.</sub>

</div>
