# Deliverable 3 — Project Ideas (Professional-Grade)

12 projects, each filtered to be: demonstrable publicly, resume/portfolio-worthy, and aligned with higher-paying roles or consulting. No toy projects.

---

## Project 1: CATIA AI Copilot — natural language to CAD geometry

- **Problem being solved:** CAD modeling and drawing work is slow and repetitive; design intent lives in engineers' heads. Text-to-CAD exists in research (Text2CAD, CAD-Coder, STEP-LLM) and startups (Leo AI), but production CATIA environments are barely served.
- **Why industry needs it:** Leo AI claims up to 70% engineering time savings; Synera's $40M round with NASA/BMW/Airbus shows enterprises pay for workflow automation. CATIA-specific tooling is a gap.
- **ME concepts:** parametric modeling, design intent, feature trees, assemblies, drafting standards.
- **AI concepts:** LLM tool-use/function calling, prompt engineering, code generation (VBScript/Python COM), agent loops with geometric validation.
- **Software:** CATIA V5 (you have it), Claude/GPT API, Python or VBScript, Git.
- **Difficulty:** Intermediate
- **Timeline:** 2–4 months part-time for a demonstrable v1
- **Resume impact:** Very high — bridges two worlds; concrete demos (video of "make me a flanged bracket" → CATIA builds it).
- **LinkedIn impact:** Very high — demo videos of AI driving CATIA are rare and shareable.
- **Consulting potential:** High — every CATIA shop has automation backlogs.
- **Patent potential:** Low–Medium (crowded space, but workflow-specific claims possible).
- **Commercialization:** Medium–High (plugin/service for CATIA shops).
- **Confidence:** High

## Project 2: ML surrogate model for FEA (SimAI-style, open-source)

- **Problem:** FEA runs take hours; design exploration is throttled by solver time.
- **Why industry needs it:** Ansys SimAI, Siemens PhysicsAI, and PhysicsX ($2.4B valuation) all monetize exactly this.
- **ME concepts:** structural analysis, mesh/geometry parameterization, boundary conditions, validation against ground truth.
- **AI concepts:** neural network regression, geometric deep learning basics, training/validation splits, error quantification.
- **Software:** open FEA (CalculiX/Code_Aster) or student ANSYS, Python, PyTorch, ParaView.
- **Difficulty:** Advanced
- **Timeline:** 4–6 months part-time
- **Resume impact:** Very high for simulation-adjacent roles. **LinkedIn:** High. **Consulting:** Medium–High. **Patent:** Low. **Commercialization:** Low (incumbents strong) — value is career positioning.
- **Confidence:** High

## Project 3: Computer vision defect inspection station

- **Problem:** manual visual inspection is slow, inconsistent, unscalable.
- **Why industry needs it:** Instrumental customer saved $953K/yr; >70% of manufacturers plan AI visual inspection within 18 months.
- **ME concepts:** quality control, defect taxonomies, sampling plans, fixturing/lighting.
- **AI concepts:** CNNs / anomaly detection, transfer learning, small-data training, deployment on edge hardware.
- **Software/HW:** Python, PyTorch/YOLO, webcam or Raspberry Pi + camera; public defect datasets (e.g., MVTec AD).
- **Difficulty:** Intermediate
- **Timeline:** 2–3 months part-time
- **Resume:** High. **LinkedIn:** High (physical demo videos). **Consulting:** Very high for SME manufacturers. **Patent:** Low. **Commercialization:** Medium.
- **Confidence:** High

## Project 4: Predictive maintenance pipeline on real vibration data

- **Problem:** unplanned downtime; reactive maintenance.
- **Why industry needs it:** PdM market ~$13–17B (2025), manufacturing the largest segment; GE Aerospace reports 60% earlier maintenance lead times from monitoring.
- **ME concepts:** rotating machinery, bearing failure modes, vibration analysis (FFT, envelope analysis), ISO 10816.
- **AI concepts:** time-series features, anomaly detection, remaining-useful-life (RUL) models.
- **Software:** Python, scikit-learn/PyTorch; public datasets (NASA IMS bearing, C-MAPSS turbofan).
- **Difficulty:** Intermediate
- **Timeline:** 2–3 months part-time
- **Resume:** High. **LinkedIn:** Medium–High. **Consulting:** Very high (plant audits). **Patent:** Low. **Commercialization:** Medium.
- **Confidence:** High

## Project 5: AI drawing reader — GD&T and dimension extraction from 2D drawings

- **Problem:** thousands of legacy drawings hold tolerances/GD&T locked in PDFs; quoting, inspection planning, and digitization need that data.
- **Why industry needs it:** DFM/cost platforms (aPriori) automate from 3D CAD, but the 2D legacy-drawing problem remains widespread. Your GD&T expertise validates outputs.
- **ME concepts:** GD&T (ASME Y14.5), drawing standards, inspection planning, datum logic.
- **AI concepts:** vision-language models / OCR, LLM structured extraction, validation rules.
- **Software:** Python, Claude/GPT vision APIs, sample drawings.
- **Difficulty:** Intermediate
- **Timeline:** 2–4 months part-time
- **Resume:** High. **LinkedIn:** High. **Consulting:** Very high (digitization projects). **Patent:** Medium. **Commercialization:** Medium–High.
- **Confidence:** Medium (market size less documented — flagged)

## Project 6: Automated DFM checker for machined parts

- **Problem:** manufacturability issues found late cost the most.
- **Why industry needs it:** aPriori built a leading platform on automated DFM/should-costing; rules + AI guidance is their stated next wave.
- **ME concepts:** DFMA (your specialty), machining constraints, feature recognition, cost drivers.
- **AI concepts:** geometric feature extraction, rule engines + ML classification, LLM explanation of findings.
- **Software:** Python with CAD kernel access (e.g., pythonOCC on STEP files), or CATIA COM.
- **Difficulty:** Advanced
- **Timeline:** 4–6 months
- **Resume:** High. **Consulting:** Very high. **Patent:** Medium. **Commercialization:** Medium.
- **Confidence:** Medium

## Project 7: Digital twin of an electro-mechanical system

- **Problem:** physical test rigs are expensive; behavior prediction needs live models.
- **Why industry needs it:** digital twin market ~$35.8B (2025) growing ~31% CAGR; GE models individual engine serial numbers.
- **ME concepts:** system dynamics, motors/actuators, sensor selection, model correlation (your EVT background).
- **AI concepts:** state estimation, ML model calibration, streaming data.
- **Software:** Python, simple rig (Arduino/RPi + motor + sensors), dashboard (Grafana/Streamlit).
- **Difficulty:** Advanced
- **Timeline:** 4–6 months
- **Resume:** High. **LinkedIn:** High (physical + digital demo). **Consulting:** High. **Patent:** Low–Medium. **Commercialization:** Low.
- **Confidence:** High

## Project 8: Generative design workflow with manufacturability constraints

- **Problem:** topology-optimized parts often aren't manufacturable; integrating constraints is the frontier (Autodesk patents overhang/milling constraints).
- **ME concepts:** structural optimization, AM/machining constraints, load cases.
- **AI concepts:** optimization algorithms, optionally RL-style design exploration.
- **Software:** Fusion 360 (generative design), nTop trial, or open-source (TopOpt).
- **Difficulty:** Intermediate
- **Timeline:** 2–3 months
- **Resume:** Medium–High. **Consulting:** Medium. **Patent:** Low. **Commercialization:** Low.
- **Confidence:** High

## Project 9: Engineering knowledge copilot (RAG over standards & test reports)

- **Problem:** engineers lose hours hunting through specs, standards, old test reports.
- **Why industry needs it:** enterprise copilots (3DEXPERIENCE AURA, NX Copilot) prove vendor demand; internal-knowledge versions are common consulting builds.
- **ME concepts:** standards (ASME/ISO), test documentation, engineering change processes.
- **AI concepts:** RAG (retrieval-augmented generation), embeddings, chunking, evaluation.
- **Software:** Python, Claude API, vector DB (Chroma/FAISS).
- **Difficulty:** Beginner–Intermediate
- **Timeline:** 1–2 months
- **Resume:** Medium–High. **Consulting:** High. **Patent:** Low. **Commercialization:** Medium.
- **Confidence:** High

## Project 10: Virtual metrology / yield prediction (semiconductor)

- **Problem:** measuring every wafer is impossible; predict metrology from process signals.
- **Why industry needs it:** ASML built virtual metrology with ML (documented MathWorks case study); semiconductor capex boom sustains demand.
- **ME concepts:** process control, metrology, SPC, your semiconductor domain knowledge.
- **AI concepts:** regression, feature engineering from sensor data, drift handling.
- **Software:** Python, scikit-learn; public SECOM dataset.
- **Difficulty:** Intermediate–Advanced
- **Timeline:** 3–4 months
- **Resume:** High (premium niche). **Consulting:** Medium (concentrated industry). **Patent:** Low. **Commercialization:** Low.
- **Confidence:** Medium

## Project 11: EVT/DVT test-data anomaly detection suite

- **Problem:** validation generates mountains of test data reviewed manually; failures and drift get missed.
- **Why industry needs it:** test/validation automation is underserved; your EVT experience defines what "anomalous" means physically.
- **ME concepts:** test plans, sensor data, pass/fail criteria, measurement uncertainty.
- **AI concepts:** statistical anomaly detection, automated report generation with LLMs.
- **Software:** Python, pandas, Streamlit dashboard.
- **Difficulty:** Beginner–Intermediate
- **Timeline:** 1–2 months
- **Resume:** Medium–High. **Consulting:** High. **Patent:** Low. **Commercialization:** Medium.
- **Confidence:** Medium

## Project 12: Physics-informed neural network (PINN) for a thermal/structural case

- **Problem:** data-hungry ML ignores physics; PINNs embed PDEs in training for physically consistent, fast surrogates.
- **Why industry needs it:** active research wave (FE-PINNs etc.); positions you for R&D roles and publications.
- **ME concepts:** heat transfer / elasticity PDEs, boundary conditions, nondimensionalization.
- **AI concepts:** automatic differentiation, custom loss functions, PINN architectures.
- **Software:** Python, PyTorch or DeepXDE.
- **Difficulty:** Advanced
- **Timeline:** 4–6 months
- **Resume:** High for R&D roles. **Publication potential:** Medium–High. **Consulting:** Low–Medium. **Commercialization:** Low.
- **Confidence:** High

Sources: see `07-sources.md`.
