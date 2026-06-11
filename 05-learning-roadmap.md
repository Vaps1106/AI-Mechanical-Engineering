# Deliverable 5 — Learning Roadmap

Roadmaps for the top 3 sequenced projects. Timelines assume ~8–10 hrs/week alongside a full-time job.

---

## Project 1: CATIA AI Copilot (Months 1–4)

### Required ME knowledge (you already have it)
Parametric modeling, feature trees, assemblies, drafting standards, design intent.

### Required AI/programming knowledge
| Skill | Why | Resource |
|---|---|---|
| Python fundamentals | Replaces VBScript as your main automation language; needed for LLM APIs | *Automate the Boring Stuff with Python* (free online, automatetheboringstuff.com) — practical, no CS theory |
| CATIA COM from Python | Same API you use from VBScript, via `pywin32` | Your existing CLAUDE.md patterns transfer 1:1 |
| LLM API basics | Send prompt → get structured output → execute | Anthropic docs: docs.anthropic.com (tool use / function calling guide) |
| Prompt engineering & tool use | Make the LLM emit valid geometry commands | Anthropic prompt engineering docs |
| Git/GitHub | Versioning, portfolio visibility | GitHub's own "Git Handbook" |

### Milestones
- **Month 1:** Python basics; rewrite one of your existing VBScript macros in Python.
- **Month 2:** First LLM call that generates a parametric sketch from a text description.
- **Month 3:** Tool-use loop — LLM picks from a library of geometry functions (your skills here already).
- **Month 4:** Demo video: "natural language → CATIA part." Publish repo + LinkedIn post.

### Key references
- *Large Language Models for Computer-Aided Design: A Survey* — arxiv.org/html/2505.08137v1
- CAD-Coder, Text2CAD papers (see 07-sources.md) for what researchers do and where production gaps are.

---

## Project 2: AI Drawing Reader — GD&T extraction (Months 4–7)

### Required ME knowledge (you have it)
ASME Y14.5 GD&T, drawing standards, datum logic, inspection planning.

### Required AI knowledge
| Skill | Why | Resource |
|---|---|---|
| Vision-language model APIs | Send drawing image → structured JSON of dims/FCFs | Anthropic vision docs |
| Structured output / JSON schemas | Reliable machine-readable extraction | API docs (tool use with schemas) |
| Evaluation discipline | Measure extraction accuracy vs. your expert reading | Build a 20-drawing ground-truth set yourself |
| Basic image preprocessing | Handle scans, rotation, resolution | Python `Pillow`/OpenCV tutorials |

### Milestones
- **Month 4–5:** Extract title block + linear dims from 5 clean drawings.
- **Month 6:** Feature control frames; accuracy report against your ground truth.
- **Month 7:** Streamlit web demo; publish with before/after examples.

---

## Project 3: ML Surrogate for FEA (Months 7–12)

### Required ME knowledge (you have it)
Structural analysis, boundary conditions, mesh quality, result validation.

### Required AI knowledge
| Skill | Why | Resource |
|---|---|---|
| ML fundamentals | Regression, overfitting, train/test splits | Andrew Ng, *Machine Learning Specialization* (Coursera) — the standard entry point |
| PyTorch basics | Train neural network surrogates | Official PyTorch tutorials (pytorch.org/tutorials) |
| Deep learning for engineering | Geometry → response prediction | *Deep Learning* course content as needed; FE-PINN paper (arxiv.org/html/2412.07126v1) |
| Open-source FEA | Generate training data without licenses | CalculiX or Code_Aster documentation |

### Milestones
- **Month 7–8:** Andrew Ng course + parametric study: 200 variations of a bracket in open FEA, scripted.
- **Month 9–10:** Train first surrogate (geometry parameters → max stress); quantify error.
- **Month 11–12:** Interactive demo — slider changes geometry, stress predicted instantly; compare to live solve. Publish.

### Books (across all three projects)
- *Automate the Boring Stuff with Python* — Al Sweigart (free online)
- *Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow* — Aurélien Géron (start ~Month 7)

### Software toolchain summary
Python + pywin32 + CATIA V5 (already installed) → Anthropic/OpenAI API → PyTorch + CalculiX → Streamlit + GitHub for demos.

**Total: ~12 months to three portfolio-grade, sequenced projects, each building on the last.**
