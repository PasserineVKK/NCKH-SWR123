# Topic Proposal

## 1. Group Information

- Class: SE2037
- Group: G01
- Leader: Văng Khánh Khuyên
- Members: Văng Khánh Khuyên, Võ Gia Huy, Võ Nguyễn Thiên Phú, Nguyễn Văn Quốc Bảo, Đỗ Thanh Triết

## 2. Proposed Title

English title: Comparing User Story Quality Between Large Language Models and Vietnamese Students: Solutions for Enhancing Competitiveness in Requirements Engineering

Vietnamese title: So sánh chất lượng User Stories giữa các mô hình ngôn ngữ lớn và sinh viên Việt Nam: Giải pháp nâng cao năng lực cạnh tranh trong kỹ nghệ yêu cầu
## 3. Research Methodology

### 3.1. Research Design Overview

This study adopts a mixed-methods, empirical-comparative design to evaluate and compare the quality of User Stories (US) produced by Large Language Models (LLMs) and Vietnamese Software Engineering / Business Analysis / MIS students. The research follows a two-phase structure:

- **Phase 1 – Comparative Evaluation:** Both groups (LLMs and students) are given an identical software project description and tasked with writing a single, pre-selected critical User Story under controlled conditions. All outputs are scored using a standardized rubric by an LLM-based evaluator, validated against a human expert panel on a representative subset.
- **Phase 2 – Intervention & Validation:** Based on Phase 1 findings, the competency gap profile will inform two directions: preliminary curriculum and learning recommendations for students, and directional guidance on productive AI use in RE tasks. The feasibility and depth of these outputs will be determined by what the data and literature support within the scope of this study.

### 3.2. Data Collection Process

#### 3.2.1. Participant Selection (Vietnamese Students)

Student participants will be recruited from 3rd- and 4th-year students enrolled in **Software Engineering (SE), Management Information Systems (MIS), Information Technology (IT), or Computer Science (CS)** programs who have completed at least one Requirements Engineering or Agile Development course. This prerequisite ensures a baseline level of domain knowledge, making the comparison with LLMs meaningful and fair at the entry level.

A target sample of **40 students** will be recruited across three universities in Ho Chi Minh City.

Each student will work individually within a fixed time window. In addition to the writing task, participants will complete a short demographic form capturing a **career intention variable**: *"Do you intend to pursue a BA, PO, or Requirements Engineering role after graduation?"* (Yes / No / Undecided). This variable enables a secondary subgroup analysis comparing motivated versus general participants, allowing the study to yield two layers of findings from a single dataset.

#### 3.2.2. LLM Selection and Setup

Three leading general-purpose LLMs will be evaluated: **GPT-5.5** (OpenAI), **Claude 4.6 Sonnet** (Anthropic), and **Gemini 1.5 Pro** (Google). These models represent the current frontier of instruction-following capability and are widely accessible in the Vietnamese software development context.

All models will operate under a **zero-shot condition** — no examples are provided — using a standardized system prompt: *"You are a senior Business Analyst. Write a User Story following Agile best practices."* Zero-shot is chosen as the baseline condition to reflect realistic out-of-the-box usage and to ensure a fair comparison with students who likewise receive no exemplars. Few-shot prompting is reserved for Phase 2 as part of the LLM improvement intervention.

#### 3.2.3. Case Study and User Story Selection

A single **E-commerce Mobile Application** scenario will serve as the writing task for both groups. This domain was selected because it requires no specialized technical or industry knowledge, ensuring entry-level fairness across all participants and LLMs alike.

Within this scenario, participants are asked to write **one pre-selected critical User Story**: the **checkout flow with multiple payment methods**. This US was selected because it satisfies the following criteria simultaneously:

- A **clearly defined stakeholder** (the buyer), avoiding the generic "user" trap
- **Sufficient business logic** to produce non-trivial Acceptance Criteria (e.g., payment success, failure handling, method switching)
- **No technical implementation knowledge** required to write it well

All participants — students and LLMs — receive the exact same scenario description (~300 words) with the target US explicitly identified. Outputs that address a different feature or scope will be flagged as off-topic and excluded from analysis.

### 3.3. Evaluation Framework

#### 3.3.1. Quantitative Metrics — The INVEST-Derived Rubric

Each User Story will be scored using a simplified rubric derived from the INVEST framework, rated on a **5-point Likert scale** (1 = Very Poor, 5 = Excellent):

| Criterion | Description | Example of Failure |
|-----------|-------------|-------------------|
| **Clarity** | The US is immediately understandable without further clarification | Vague verbs such as "manage" or "handle" with no defined scope |
| **Completeness** | The US contains role, goal, benefit, and Acceptance Criteria | Missing "so that" clause or no AC provided |
| **Testability** | Acceptance Criteria are specific and verifiable | AC uses non-measurable terms like "fast" or "user-friendly" |
| **Business Value** | The reason for the feature is explicit and meaningful | Value statement is generic or absent |
| **Scope Appropriateness** | The US fits within a single sprint and is not epic-level | US spans multiple unrelated functional areas |

Each US also undergoes a **template compliance check** verifying: (1) adherence to the *"As a [role], I want [goal], so that [benefit]"* format, (2) specificity of the role (not just "user"), and (3) presence of measurable Acceptance Criteria.

Maximum score per US = **25 points** (5 criteria × 5 points).

#### 3.3.2. Qualitative Analysis — Error Taxonomy

Beyond scores, a structured error taxonomy will be applied to classify recurring quality issues into four categories:

1. **Structural errors** — missing role, missing benefit clause, or no Acceptance Criteria
2. **Semantic errors** — ambiguous verbs, non-specific personas (e.g., "the user")
3. **Scope errors** — US too broad (epic-level) or artificially fragmented
4. **Domain errors** — technically inaccurate constraints or missing context-specific requirements

This taxonomy enables a richer comparison by revealing *how* each group fails, not only *how much*.

### 3.4. Evaluation Process — LLM Evaluator with Human Validation

Given the constraint of 40 student outputs plus 3 LLM outputs (43 total), and the limited availability of expert reviewers, this study adopts an **LLM-as-evaluator approach** validated against a human expert subset.

#### Primary Evaluation (LLM Evaluator)
A designated LLM evaluator — distinct from the three models being tested — will score all 43 User Stories using the rubric defined in Section 3.3.1. The evaluator will receive a structured system prompt specifying each criterion, the scoring scale, and instructions to provide a brief justification for each score. This ensures transparency and auditability of the automated scoring process.

#### Human Validation Subset
A subset of **6–8 User Stories** will be independently scored by **2–3 human experts** drawn from practitioners with a minimum of 2–3 years of hands-on Agile experience (BA, PO, or Scrum Master roles in Vietnamese software companies). This subset will be selected deliberately to cover the full quality spectrum: 2–3 high-scoring student outputs, 2–3 low-scoring student outputs, and all 3 LLM outputs.

The degree of agreement between LLM evaluator scores and human expert scores will be assessed using **Pearson correlation (r)**:

- If **r ≥ 0.70**, the LLM evaluator scores will be accepted as the primary data source for all 43 outputs, and descriptive analysis will proceed accordingly.
- If **r < 0.70**, the LLM evaluator scores will be treated as secondary. The study will pivot to a **qualitative case study design**, using the 6–8 human-scored outputs as primary data and supplementing with thematic analysis of expert comments. In this scenario, the low correlation itself becomes a finding — indicating that LLM-based automated evaluation is not yet a reliable substitute for human judgment in requirements quality assessment.

All identifying information — student name, university, and LLM model — will be removed before submission to human reviewers to ensure blind evaluation.

### 3.5. Data Analysis Plan

#### If LLM-Human Correlation is Sufficient (r ≥ 0.70)

All 43 outputs will be analyzed using the LLM evaluator scores. The following procedures will be applied:

- **Descriptive statistics** (mean, standard deviation, score distribution) for each group (students vs. each LLM) and each rubric dimension, visualized using radar charts and bar charts for direct comparison.
- **Mean score comparison** across groups, with differences interpreted using **effect size (Cohen's d)** to convey practical significance without overclaiming on a small sample.
- **Subgroup analysis** comparing students who indicated a BA/PO career intention versus those who did not, using the same descriptive approach.
- **Error taxonomy frequency distributions** per group, visualized using heatmaps to highlight systematic weakness patterns.

#### If LLM-Human Correlation is Insufficient (r < 0.70)

The study will shift to a qualitative-primary design:

- **Thematic analysis** of human expert comments on the 6–8 validation outputs.
- **Descriptive comparison** of human scores across the quality spectrum subset.
- **Analytical discussion** of the divergence between LLM and human evaluator scores as an additional research finding.

University affiliation will be retained as a control variable in all quantitative analyses.

---
## 4. Proposed Intervention & Improvement Framework

### 4.1. Competency Gap Analysis and Curriculum Recommendations

Based on the findings of Phase 1, this section will identify the specific dimensions in which Vietnamese students consistently underperform relative to LLMs, as measured by the INVEST-derived rubric. Rather than prescribing a fixed intervention in advance, the recommendations will be data-driven: the gap profile emerging from Phase 1 will determine which competencies require the most urgent attention in RE education.

Expected outputs of this analysis include:

- Identification of the rubric dimensions (e.g., Testability, Business Value, Scope Appropriateness) where the student–LLM performance gap is widest
- Diagnosis of whether the gap is primarily structural (e.g., missing AC), semantic (e.g., vague language), or conceptual (e.g., poor understanding of business value)
- Preliminary recommendations for RE curriculum adjustments, which will be informed by both the Phase 1 gap profile and a review of related literature on RE pedagogy and Agile education

### 4.2. AI-Assisted Learning Recommendations for Students

Drawing on the competency gap identified in Phase 1, this section will offer **preliminary, literature-informed suggestions** on how students can use LLMs as a learning reference to improve their User Story writing.

The scope of these suggestions will be determined by what the data and literature support. At minimum, this section aims to provide directional guidance on how students might productively engage with LLM outputs in a self-study or classroom context. More specific workflows or prompting strategies will only be proposed if sufficiently grounded in both the Phase 1 findings and existing literature on AI-assisted learning in software engineering education.

---

## 5. Expected Outcomes and Contributions

### 5.1. Academic Contributions

This study is positioned as an early empirical investigation into the competency gap between Vietnamese software engineering students and Large Language Models in the context of Requirements Engineering — a gap that has not yet been systematically measured in the Vietnamese educational context.

Expected academic contributions include:

- **Empirical benchmark data** on the current quality of User Stories written by Vietnamese SE/MIS/IT students, measured against a standardized rubric and compared with LLM outputs
- **Evidence-based identification** of the most common and most severe quality gaps in student-written User Stories, categorized by error type and rubric dimension
- **A validated evaluation methodology** combining LLM-based automated scoring with human expert validation, which may serve as a replicable instrument for future RE education research
- Preliminary insights into whether career intention (BA/PO-oriented vs. general) correlates with US writing quality among Vietnamese students

### 5.2. Educational Implications

As a study oriented toward improving RE education, the practical contributions of this research are directed primarily at two audiences: **educators** and **students**.

For educators and curriculum designers, the findings are expected to inform:

- Which specific RE competencies are most underdeveloped in current Vietnamese SE curricula and therefore merit greater instructional attention
- How LLM outputs can be responsibly incorporated into RE coursework as learning references, peer comparison tools, or formative assessment aids
- Evidence-based adjustments to Agile and Requirements Engineering courses to better prepare students for industry expectations

For students, the AI-assisted pedagogical framework proposed in Section 4.2 aims to provide:

- A practical, accessible method for self-directed improvement in US writing quality
- Awareness of how their outputs compare to current AI capabilities, enabling more informed and strategic use of AI tools in professional contexts

---

## 6. Project Timeline

The research will be conducted over **6 weeks** following proposal approval, structured as follows:

| Week | Phase | Key Activities |
|------|-------|---------------|
| 1 | Preparation | Finalize scenario description, US prompt, rubric, and data collection forms; recruit student participants across three universities |
| 2 | Data Collection | Administer writing task to 40 students (30 minutes); generate LLM outputs (GPT-5.5, Claude 4.6 Sonnet, Gemini 1.5 Pro) under zero-shot condition |
| 3 | Evaluation | Run LLM-based automated scoring on all 43 outputs; conduct human expert validation on selected subset (6–8 outputs); compute LLM–human correlation |
| 4 | Data Analysis | Perform descriptive analysis; apply error taxonomy; conduct subgroup analysis by career intention; assess LLM evaluator reliability |
| 5 | Writing | Draft findings, discussion, gap analysis, and preliminary framework recommendations based on Phase 1 results |
| 6 | Review & Finalization | Internal group review, revision, and submission of final report |

--- 