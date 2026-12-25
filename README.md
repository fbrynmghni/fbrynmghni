<img src="assets/banner.gif" width="100%" alt="Pixel art of a galvanizing plant: a crane dips steel beams in a zinc bath while an inspector and a small robot check the result">

# Hi, I'm Febryan Mughni

I'm a QA/QC engineer with 5+ years in hot-dip galvanizing, and I build AI tools for quality management systems (QMS). I work on problems I know from the job: outdated procedures still in use, inconsistent audit grading, and defects found too late.

<h2><img src="assets/title-project.png" width="252" alt="Main project"></h2>

**[QMS Audit & Document Control Copilot](https://github.com/fbrynmghni/qms-copilot)**

An assistant for quality teams that answers questions from controlled documents, grades audit findings, and flags batches likely to need rework.

| Problem | What I built | Result on synthetic data |
|---|---|---|
| People follow a procedure that has been replaced | Document Q&A (RAG) that reads only current revisions and cites its source | 35 of 35 test questions correct, none answered from an obsolete revision |
| Serious audit findings get graded as minor | Text classifier with a tuned threshold for major findings | Finds 35 of 52 major findings, up from 24, by flagging 24% of findings for review |
| Rework is discovered only after coating | Risk score for each batch before coating thickness is measured | Checking 29% of batches catches 73% of those that need rework |

**[Try the live demo](https://qms-copilot.streamlit.app)** (or see the [API docs](https://qms-copilot-y76a.onrender.com/docs)). It runs on free servers that sleep when idle, so the first request can take about a minute.

Work in progress. The results above were measured on my own machine, not on the live server. How each number was measured, and what did not work, is in the [evaluation log](https://github.com/fbrynmghni/qms-copilot/blob/main/docs/EVALUATION_LOG.md).

<h2><img src="assets/title-other.png" width="284" alt="Other projects"></h2>

- **[IT helpdesk assistant](https://github.com/fbrynmghni/assignment-helpdesk-agent-febryan)** (bootcamp): a FastAPI service that answers policy questions with RAG and looks up ticket status with a tool call.
- **[Helpdesk evaluation and safety](https://github.com/fbrynmghni/assignment-ai-evaluation-febryan)** (bootcamp): I tested that assistant, traced the failures and fixed them. Test scenarios passed went from 9 to 11 of 12, and the first response from 11.8 to 3.4 seconds (single runs).
- **[GalvaAI](https://github.com/fbrynmghni/Hot-Dip-Galvanize-AI-Assistant)** (in progress): a galvanizing assistant where tested functions, not the language model, calculate engineering values. The standard values it uses are not verified yet.

<h2><img src="assets/title-tools.png" width="236" alt="Tools I use"></h2>

- **Machine learning:** Python, pandas, scikit-learn, PyTorch, Hugging Face Transformers
- **LLM applications:** LangChain, Chroma, FAISS, Ollama, LangSmith
- **Services and tooling:** FastAPI, Streamlit, Docker, pytest, uv, Git

<h2><img src="assets/title-quality.png" width="348" alt="Quality background"></h2>

- Started the move from clipboard to tablet-based QC inspection, which raised inspection capacity by about 3 to 4 times
- Certified internal auditor for ISO 9001, ISO 14001 and ISO 45001
- Certified galvanizing inspector (BNSP, Indonesia)
- Bachelor's degree in Metallurgical Engineering

<h2><img src="assets/title-contact.png" width="172" alt="Contact"></h2>

[LinkedIn](https://www.linkedin.com/in/fbrynmghni/) · Greater Jakarta, Indonesia
