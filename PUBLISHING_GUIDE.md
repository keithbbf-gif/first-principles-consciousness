# Publishing Guide — *First Principles: A Functional Framework for Life, Self-Perception, and Consciousness*

Everything in this folder is staged locally for your review. Below is copy-pasteable metadata and the recommended step-by-step publishing order to put your paper permanently on the public record (with a citable DOI) and gather substantive feedback.

---

## Copy-Paste Submission Metadata

- **Title:** `First Principles: A Functional Framework for Life, Self-Perception, and Consciousness`
- **Author:** `D. Chambers`
- **Publication / Draft Date:** `December 2026 (Original framework drafted May 24, 2026)`
- **Recommended License:** `Creative Commons Attribution 4.0 International (CC BY 4.0)`
- **Keywords / Tags:** `consciousness`, `artificial consciousness`, `embodied cognition`, `self-perception`, `sensorimotor feedback`, `origin of life`, `first principles`, `AI agency`

### Copy-Paste Abstract
> Conventional definitions of life rely on Earth-specific biochemical inventories—cellular membranes, carbon chemistry, and metabolic pathways—that confound implementation details with functional necessity. Conversely, modern large language models (LLMs) generate fluent linguistic behavior that creates a compelling illusion of sentience despite lacking physical grounding or autonomous persistence. This paper proposes a minimal, substrate-independent framework developed from first principles that cleanly separates *evolving life*, *individual living agents*, and *necessary functional preconditions for consciousness*. Evolving life is defined by two jointly necessary and sufficient functional criteria: (1) heritable replication of informational structure and (2) iterative environmental feedback and adaptation. Individual living organisms are distinguished as bounded, adaptive instances of an evolutionary or designed lineage—resolving the classic sterile-organism objection. Moving beyond basic life, consciousness is analyzed through three necessary functional preconditions: (3) sufficient information-processing scale and complexity, (4) embodied mobility coupled to physical reality via correlated and anticorrelated multi-sensory feedback loops—the physical mechanism through which a system establishes a self/non-self boundary and achieves literal self-perception—and (5) an intrinsic persistence drive (*will* or *thumos*), analogous to the classical "breath of life." We apply this five-part matrix to biological organisms, self-modifying software, disembodied LLMs, and embodied robotics, situate it within autopoiesis, sensorimotor contingency theory, active inference, and contemporary theories of consciousness, and derive testable empirical predictions.

---

## Step-by-Step Publishing Plan

### 1. Zenodo (CERN) — Instant Permanent Record & Citable DOI *(Recommended First)*
Zenodo is free, open-access, non-gatekept, preserves PDFs permanently at CERN, and mints an official **DOI** immediately upon upload (automatically indexed by Google Scholar, OpenAIRE, and Crossref).
1. Go to https://zenodo.org and sign in (GitHub, ORCID, or email).
2. Click **New upload**.
3. Upload `first_principles_life_and_consciousness_v2.pdf` (you can optionally include `first_principles_life_and_consciousness_v2.tex` and `.md` in the same record).
4. Set **Resource type:** `Publication` → `Preprint` (or `Working paper`).
5. Paste the **Title**, **Author** (`Chambers, D.`), **Publication date**, **Abstract**, **Keywords**, and select license **CC BY 4.0**.
6. Click **Publish** to receive your permanent DOI (e.g., `10.5281/zenodo.xxxxxxx`).

### 2. LessWrong — Best Venue for Sharp Technical & Philosophical Feedback
LessWrong has one of the most active, rigorous audiences for AI agency, instrumental persistence, embodied cognition, and consciousness arguments.
1. Go to https://www.lesswrong.com/newPost.
2. Paste the contents of `first_principles_life_and_consciousness_v2.md` (the Markdown editor accepts it directly, including the summary table).
3. Add a brief header note linking your **Zenodo DOI** (and `dchambers.com` link once live).
4. Suggested tags: `Consciousness`, `Artificial Intelligence`, `Agency`, `Philosophy`, `Embodiment`.
5. Invite critique explicitly on the sterile-organism split, the mobility → correlated/anticorrelated reafference boundary, and the distinction between instrumental persistence (*will*) and phenomenal qualia.

### 3. PhilArchive — Academic Philosophy of Mind Index
PhilArchive is the standard open-access preprint archive for philosophy (backed by PhilPapers).
1. Go to https://philarchive.org and sign in / create an account.
2. Click **Submit a paper**, upload `first_principles_life_and_consciousness_v2.pdf`, paste the Abstract, and enter your Zenodo DOI if already minted.
3. Suggested categories: *Philosophy of Mind → Consciousness*, *Philosophy of Cognitive Science → Embodied Cognition*, *Philosophy of Artificial Intelligence*, *Philosophy of Biology → Definition of Life*.

### 4. `dchambers.com` — Personal Canonical Web Copy
1. Drop `first_principles_life_and_consciousness_v2.html` (or rename to `index.html` inside `/papers/first-principles-consciousness/`) onto `dchambers.com`, alongside `first_principles_life_and_consciousness_v2.pdf` as a download link.
2. Note per your website notes (`DOMAIN_BUILD_ORDER_ROLE_CARDS.md`), `dchambers.com` is your personal author surface rather than a niche AI failure-log site (`DailyScar` / `Brokentokn`), making it the cleanest personal home for this paper.

### 5. arXiv (`cs.AI` or `q-bio.NC`) — Optional Later Step
arXiv requires an **endorsement** from an existing arXiv author in the target category (`cs.AI` or `q-bio.NC`) for first-time submitters, and moderators frequently hold purely conceptual consciousness papers unless framed around formal models or empirical experiments.
- When ready, `first_principles_life_and_consciousness_v2.tex` is already formatted for standard `pdflatex` (`article` class, `booktabs`, `amsmath`, `hyperref`, `enumitem`, `microtype`). You can upload the single `.tex` file directly on https://arxiv.org/submit or test-compile it in Overleaf first.
