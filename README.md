<img src="assets/banner.gif" width="100%" alt="Pixel art of a galvanizing plant: a crane dips steel beams in a zinc bath while an inspector and a small robot check the result">

# Hi, I'm Febryan Mughni

I'm a QA/QC engineer. For 5+ years I've worked in hot-dip galvanizing, where steel is coated in zinc to protect it from rust.

I'm always looking for new ways to make a system more efficient. At the plant, I started the switch from paper to tablets for inspection, and the most I could check in a day went from about 300 points to 1,000-1,200.

Now I'm taking that further with AI. I build tools for quality management systems (QMS) that help people find the right procedure, grade audit findings, and spot problems early.

<h2><img src="assets/title-project.png" width="252" alt="Main project"></h2>

**[QMS Audit & Document Control Copilot](https://github.com/fbrynmghni/qms-copilot)**

A helper for quality teams. It tackles three common problems:

| The problem | What the tool does | How well it works |
|---|---|---|
| Someone follows an old procedure that has already been replaced | Answers questions from the latest version only, and shows which document the answer came from | 35 of 35 test questions answered correctly, none from an old version |
| A serious audit finding gets marked as minor | Reads the finding and suggests how serious it is, then a person decides | Catches 35 of 52 serious findings, up from 24. The trade-off: people double-check about 1 in 4 findings |
| Batches that need rework are only found after coating | Points out risky batches before the coating is measured | Checking the riskiest 29% of batches finds 73% of those that need rework |

**[Try the live demo](https://qms-copilot.streamlit.app)**. It runs on free servers that go to sleep when nobody uses them, so the first answer can take about a minute. For developers, there are also [API docs](https://qms-copilot-y76a.onrender.com/docs).

I'm still working on it. All the data is made up (synthetic), and I measured these results on my own laptop, so a real plant would give different numbers. I keep notes on how I tested it, and what didn't work, in the [evaluation log](https://github.com/fbrynmghni/qms-copilot/blob/main/docs/EVALUATION_LOG.md).

<h2><img src="assets/title-other.png" width="284" alt="Other projects"></h2>

- **[IT helpdesk assistant](https://github.com/fbrynmghni/assignment-helpdesk-agent-febryan)** (bootcamp): answers common staff questions, like how to reset a password, and looks up the status of a support ticket.
- **[Helpdesk testing and fixes](https://github.com/fbrynmghni/assignment-ai-evaluation-febryan)** (bootcamp): I tested that assistant, found out why some answers failed, and fixed them. It now passes 11 of 12 test cases instead of 9, and the first answer takes 3.4 seconds instead of 11.8 (each measured once).
- **[GalvaAI](https://github.com/fbrynmghni/Hot-Dip-Galvanize-AI-Assistant)** (in progress): answers questions about galvanizing. Tested code does the calculations, so the AI doesn't guess the numbers. I still need to check its standard values against the official documents.

<h2><img src="assets/title-tools.png" width="236" alt="Tools I use"></h2>

- **To work with data and train models:** Python, pandas, scikit-learn, PyTorch, Hugging Face Transformers
- **To build AI that answers from documents (RAG):** LangChain, Chroma, FAISS, Ollama, LangSmith
- **To turn it into a working app:** FastAPI, Streamlit, Docker, pytest, uv, Git

<h2><img src="assets/title-quality.png" width="348" alt="Quality background"></h2>

- Started the switch from paper and clipboards to tablets for QC inspection. I can now see every material in a job on the spot, instead of going back to a computer to look it up, so inspections are faster and more complete
- Certified internal auditor for ISO 9001 (quality), ISO 14001 (environment) and ISO 45001 (workplace safety)
- Certified galvanizing inspector (BNSP, Indonesia's national certification agency)
- Bachelor's degree in Metallurgical Engineering

<h2><img src="assets/title-contact.png" width="172" alt="Contact"></h2>

[LinkedIn](https://www.linkedin.com/in/fbrynmghni/) · Greater Jakarta, Indonesia
