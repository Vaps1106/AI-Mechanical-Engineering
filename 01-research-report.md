# Deliverable 1 — Research Report: Current State of AI in Mechanical Engineering

*Research date: June 2026. All claims sourced; confidence level marked per section.*

---

## 1. Major Trends

### 1.1 AI simulation surrogates are going mainstream (Confidence: High)

The biggest shift in 2024–2026 is AI models that **replace or accelerate physics simulation** (FEA/CFD):

- **Ansys SimAI** (launched early 2024): cloud platform where engineers train AI models on their company's historical simulation data, then predict physics behavior in minutes instead of days. The 2026 R1 release split it into SimAI Pro (desktop) and SimAI Premium (cloud-scale). [Source: ansys.com/products/ai/simai; ai-buzz.com]
- **Siemens Simcenter PhysicsAI**: trains AI surrogate models from simulation results, runs near-instant predictions on *new geometries* using geometric deep learning from STAR-CCM+. [Source: news.siemens.com/en-us/siemens-simcenter-physicsai]
- **PhysicsX** (London startup, founded 2019 by ex-Formula 1 engineers): raised **$300M Series C at $2.4B valuation** (Temasek-led), total funding ~$489M. Investors include NVIDIA, Siemens, and Applied Materials. Replaces hours/days of simulation with AI inference in seconds, serving aerospace, automotive, semiconductors. [Source: thenextweb.com; physicsx.ai]

**Why it matters:** this is the clearest signal of where money and demand are flowing — engineers who can build/validate surrogate models sit at the intersection of simulation expertise and ML.

### 1.2 Generative design and topology optimization (Confidence: High)

- **Autodesk Fusion Generative Design**: cloud-computed level-set topology optimization producing many optimized concepts across materials and manufacturing methods. Recent patents integrate manufacturability constraints (overhang angles, milling direction, minimum feature size) directly into the optimization objective. [Source: autodesk.com Fusion blog; patsnap.com]
- **nTop (nTopology)**: lattices, gyroid infill, topology optimization for advanced/additive manufacturing. [Source: digitalengineering247.com]
- Also offered in PTC Creo and Siemens NX.

### 1.3 AI assistants inside mainstream CAD (Confidence: High)

- **SolidWorks / 3DEXPERIENCE**: AI-assisted commands, smart mates, command prediction, automatic drawing creation; **AURA** conversational AI assistant in beta for all 3DEXPERIENCE commercial users. [Source: hawkridgesys.com; digitalengineering247.com]
- **CATIA**: "AI-Driven Generative Experiences" — generative design, performance, and reuse on 3DEXPERIENCE. [Source: ohmycad.com]
- **Siemens NX**: Adaptive UI (predicts next feature from past behavior) and an AI Chat Copilot; flags geometric inconsistencies early. [Source: getleo.ai CAD guide; controleng.com]

### 1.4 Engineering copilots and agentic AI startups (Confidence: High)

- **Leo AI** (founded 2023, MIT/Technion founders, $9.7M raised): generative AI that turns text/sketches/specs into DFMA-optimized full-assembly CAD models; markets itself as a SolidWorks copilot. [Source: getleo.ai; crunchbase.com]
- **Synera** (Bremen, Germany): raised **$40M Series B** (Revaia-led, Capgemini participating) for agentic AI managing engineering workflows end-to-end — design, simulation, cost analysis, reporting. Deployed at **NASA, BMW, Airbus, Volvo Trucks, Hyundai**. [Source: thenextweb.com; techfundingnews.com]

### 1.5 Text-to-CAD research is heating up (Confidence: High)

Active 2025–2026 academic area: LLMs generating parametric CAD from natural language — **Text2CAD**, **CAD-Coder** (chain-of-thought + geometric reward), **STEP-LLM** (natural language → STEP models), **Seek-CAD**, surveys on LLMs for CAD. The **DeepCAD** dataset is the standard benchmark. [Source: arxiv.org/html/2505.08137v1 and related papers]

**Gap worth noting:** research targets command sequences and script-based CAD (CadQuery etc.) — production CAD systems (CATIA, NX) are barely touched. That gap is an opportunity.

### 1.6 Computer vision inspection (Confidence: High)

- **Landing AI (LandingLens)**: no-code defect detection; claims 67% cut in model development time; works with limited labeled data. [Source: landing.ai]
- **Instrumental**: electronics manufacturing inspection; one customer raised First Pass Yield by 3 percentage points, broke even in one month, saving $953K/year. [Source: instrumental.com]
- Machine vision market growing from ~$20.4B (2024) to ~$41.7B by 2030; surveys show >70% of manufacturers plan AI visual inspection within 18 months. [Source: xenonstack.com; buildmvpfast.com]

### 1.7 Physics-informed machine learning in research (Confidence: High)

**PINNs** (physics-informed neural networks) embed PDEs in the loss function, so models respect physics rather than just fitting data. PINN surrogates reduce evaluations from minutes to milliseconds, enabling real-time design exploration; **FE-PINNs** extend the approach to anything currently solved by FEM. [Source: arxiv.org/html/2412.07126v1; resolvedanalytics.com]

---

## 2. Industry Adoption (by company)

| Company | Verified AI use | Source |
|---|---|---|
| **ASML** | ML in computational lithography (>10 petaflops worldwide dedicated compute), defect detection in production, virtual metrology built with MATLAB ML | asml.com; mathworks.com user story |
| **GE Aerospace** | Digital twins per engine serial number (not fleet averages); CV inspection of blade erosion/coating (inspection time halved to ~1.5 hr); 24/7 engine monitoring — 60% earlier maintenance lead time, 45% better detection, false alerts halved over a decade | geaerospace.com press releases + AI fact sheet |
| **Tesla** | Computer vision QC on production lines (real-time defect detection); predictive maintenance on factory equipment | aicadium.ai |
| **Siemens** | Market leader in industrial digital twins (~12.4% global revenue share, 2025) via Xcelerator; Simcenter PhysicsAI; partnership and investment in PhysicsX | gminsights.com; news.siemens.com |
| **Boeing / Airbus** | AI for composite material inspection, supply-chain monitoring, predictive maintenance of production equipment; Airbus digital thread expansion | smartdev.com; evolvancemarketresearch.com |
| **NASA, BMW, Volvo Trucks, Hyundai** | Synera agentic engineering workflow deployments | techfundingnews.com |

(VDMA survey: **43% of machinery companies already run AI productively**, 21% more planned; VDMA predicts AI standard for the majority of mechanical engineering companies by 2028. Confidence: Medium — single survey, German machinery sector. [Source: idt.media])

---

## 3. Growth Areas (market data)

| Area | Market size & growth | Confidence |
|---|---|---|
| Digital twins | ~$35.8B (2025) → projected $328.5B by 2033, ~31% CAGR | Medium (analyst forecasts vary widely) |
| Digital twin in aerospace & defense | $2.1B (2024) → projected $50.7B by 2034 (~37.5% CAGR) | Medium |
| Predictive maintenance | ~$13.6–17.1B (2025) depending on scope; manufacturing is the largest segment (~30%) | Medium (sources conflict on scope — stated explicitly) |
| Machine vision | ~$20.4B (2024) → ~$41.7B (2030) | Medium |

**Conflict noted:** predictive-maintenance market estimates range from $0.87B (AI-only, narrow) to $17.1B (broad) for 2025 — different analyst scopes. Treat absolute numbers as indicative; the consistent signal is high double-digit growth with manufacturing as the lead sector.

---

## 4. Skill Demand

- AI/ML job postings up **89% in H1 2025**; demand outstrips supply ~3.2:1 in the US. [Source: signifytechnology.com]
- Average AI engineer salary surged to **~$206K in 2025** (+$50K YoY); most ML postings $160–200K. [Source: peopleinai.com; publicinsight.io]
- 63% of employers cite skill gaps as the top barrier to transformation; 85% plan to prioritize upskilling. [Source: research.com]
- **Key insight for a mechanical engineer:** pure entry-level ML roles are nearly closed (~3% of postings), but *domain experts who add ML* are exactly what the surrogate-modeling / digital-twin / inspection wave needs. The scarce profile is "engineer who understands both the physics and the model."

---

## 5. Future Opportunities (2026–2031)

1. **AI-native simulation** — surrogate models become a standard step in design loops (Ansys, Siemens, PhysicsX all betting on this). Confidence: High.
2. **Autonomous/agentic design systems** — multi-agent workflows running design→simulate→cost cycles (Synera today; vendors predict autonomous design systems beyond 2026). Confidence: Medium (vendor-driven projections).
3. **Text-to-CAD maturing from research to product** — heavy 2025–26 paper volume, early products (Leo AI). Confidence: Medium.
4. **Per-asset digital twins** — GE's serial-number-level twins point to twins of individual machines, not fleets. Confidence: High.
5. **AI inspection as default** — >70% of manufacturers planning deployment within 18 months. Confidence: Medium.

Full source list with URLs: see `07-sources.md`.
