# KOA — Knowledge Construction and Exploration for Decision Support

A research methodology for modeling complex decision domains, constructing ontology-grounded knowledge, and enabling explainable neuro-symbolic decision support.

KOA originates from the doctoral research of Antony Seabra de Medeiros at PUC-Rio, presented in the thesis *Constructing and Exploring Knowledge for Decision Support* (2026).

**[Read the full doctoral thesis (PDF)](docs/Constructing_and_Exploring_Knowledge_for_Decision_Support.pdf)**

## Overview

In complex decision domains, the central challenge is not simply accessing information. It is making the semantics of a decision explicit — its concepts, criteria, relationships, axioms, constraints, and evaluation conditions — and connecting those semantics to evidence distributed across heterogeneous information sources.

KOA separates the construction of decision knowledge from the construction of organizational knowledge and establishes executable semantic relationships between them. The resulting knowledge can be explored through symbolic reasoning and selective neural complementation, supporting better-informed, explainable, and auditable decisions.

## Methodology

![Knowledge Construction and Exploration Methodology: decision and organizational inputs, independent construction flows, ontological enrichment, semantic bridging, hybrid knowledge base, and neuro-symbolic exploration.](assets/methodology.svg)

The methodology comprises complementary knowledge construction and exploration processes:

| Process | Purpose |
|---|---|
| **Semantic Unpacking** | Makes decision semantics explicit, formalizing domain concepts, criteria, conditions, constraints, and decision rules. |
| **Semantic Onboarding** | Transforms heterogeneous information sources into formally represented knowledge while preserving source semantics and provenance. |
| **Ontological Unpacking** | Enriches both construction flows through appropriate foundational, reference, or domain ontologies. Ontological grounding can be incorporated where applicable. |
| **Semantic Bridging** | Establishes executable inferential relationships that characterize when organizational facts constitute evidence for decision conditions. |
| **Knowledge Exploration** | Applies symbolic reasoning and selective neural complementation to obtain justified conclusions, preserving their distinct inferential origins. |

Human review supports the validation and refinement of the constructed knowledge.

### Formal knowledge models

| Model | Role |
|---|---|
| **Decision Model (DM)** | Explicitly describes what must be determined, independently of specific organizational instances. |
| **Formal Knowledge Model (FKM)** | Represents available organizational knowledge and its provenance, without embedding decision-specific assessment rules. |
| **Semantic Bridging Model (SBM)** | Formalizes executable conditions connecting decision requirements to organizational evidence through semantic signatures. |

The three models can evolve independently and are combined in a **Hybrid Knowledge Base**, which also preserves access to information not incorporated into the formal models.

## Scientific Contributions

- **Explicit decision semantics:** a formal representation of decision requirements rather than a decision process implicitly embedded in prompts or data structures.
- **Independent knowledge construction:** separation of decision semantics from organizational knowledge, enabling reuse across instances and decision objectives.
- **Executable Semantic Bridging:** inference over contextual and relational evidence, beyond conventional ontology alignment or simple concept correspondences.
- **Ontology-grounded reasoning:** enrichment of independently constructed models without requiring their underlying ontologies to be merged.
- **Traceable neuro-symbolic exploration:** integration of formal reasoning and neural interpretation while preserving evidential grounding, uncertainty, and inferential provenance.

## Architecture and Implementation

![Knowledge Construction and Exploration Architecture: knowledge base construction pipeline, LLM semantic transformation service, hybrid knowledge base, and neuro-symbolic inference engine.](assets/architecture.svg)

The architecture separates **Knowledge Construction** and **Knowledge Exploration**, supported by two independently evolvable components:

- **LLM Semantic Transformation Service:** semantic extraction, formalization, ontological mapping, and rule generation, assisted by validation and human review.
- **Neuro-Symbolic Inference Engine:** executable symbolic assessment and selective neural interpretation of unresolved or partially supported decision conditions.

The experimental implementation uses Python notebooks, LLM-assisted knowledge construction, and **SWI-Prolog** for formal knowledge representation and reasoning. Ontological models, predicates, and semantic signatures are represented in Prolog.

Symbolic assessments explicitly distinguish four epistemic states: satisfied (S), contradicted (C), partially satisfied (P), and undetermined (U). Operational decision policies are distinguished from evidential conclusions; lack of evidence is not automatically interpreted as factual contradiction.

## Application Domains

KOA is designed for decision support in domains where complex decision semantics must be connected to heterogeneous evidence.

- **Risk assessment:** cybersecurity criticality assessment of IT service contracts, the primary empirical case study of the doctoral research. See the [ESWC 2027 research artifacts](https://github.com/aseabramedeiros/eswc2027).
- **Recommendation systems:** ontology-grounded commercial decision support, including personalized offers, product bundles, and discount prioritization. See the [ISWC 2026 research artifacts](https://github.com/aseabramedeiros/iswc2026).
- **Academic research and evaluation:** an application under development involving knowledge exploration over scientific publications, courses, researchers, and related academic information.

Related work on ontology-driven semantic ETL has also explored knowledge construction from health-domain documents. This is distinct from clinical decision support and does not constitute clinical validation of KOA.

## Experimental Evaluation

The extended cybersecurity criticality assessment experiment uses complementary ontological foundations: the Common Ontology of Value and Risk (COVeR) for decision requirements and a UFO-based Service Contract Ontology for contractual knowledge.

| Experimental indicator | Result |
|---|---:|
| IT service contracts | 91 |
| Assessment units per contract | 40 |
| Contract–assessment pairs | 3,640 |
| Formal Knowledge Models | 91 |
| Declared evidence signatures in the SBM | 264 |
| Contracts receiving a symbolic operational classification | 91 |
| Classifications retained after neural complementation | 67 |
| Classifications with proposed neural refinements | 24 |

A single Decision Model and Semantic Bridging Model were applied across the 91 contract-specific FKMs. All 434 symbolically satisfied or contradicted assessment pairs were preserved during neural complementation.

These results characterize the applicability, scale, reuse, and traceability of the constructed knowledge. Proposed neural refinements are complementary interpretations, not independently validated gains in classification accuracy. The inventory of formal knowledge does not measure extraction accuracy.

## Repository Organization

This repository is being consolidated as the central research and implementation reference for KOA. The repository contains the full doctoral thesis and the methodology and architecture documentation; additional research artifacts will be incorporated progressively.

| Directory | Intended contents |
|---|---|
| `assets/` | Methodology and architecture figures |
| `docs/` | Full doctoral thesis and technical and methodological documentation |
| `ontology/` | Ontological resources and mappings |
| `src/` | Knowledge construction and exploration components |
| `examples/` | Self-contained examples and sample knowledge models |
| `evaluation/` | Experimental protocols, results, and evaluation scripts |
| `notebooks/` | Executable demonstrations and reproducibility notebooks |

The project will prioritize reproducible examples and artifacts that can be publicly disclosed. Organizational source material may be subject to access or redistribution restrictions.

## Publications and Research Artifacts

- Antony Seabra de Medeiros. [*Constructing and Exploring Knowledge for Decision Support*](docs/Constructing_and_Exploring_Knowledge_for_Decision_Support.pdf). Ph.D. thesis, PUC-Rio, 2026. The full thesis presents the theoretical and methodological foundations of KOA, including knowledge construction, executable semantic bridging, neuro-symbolic exploration, and its doctoral evaluation.
- [Thesis repository](https://github.com/aseabramedeiros/thesis_repository) — experimental artifacts associated with the doctoral thesis.
- **Ontology Unpacking and Semantic Bridging for Enterprise Decision-Making** — ISWC 2026. [Paper and research artifacts](https://github.com/aseabramedeiros/iswc2026).

## Citation

If you use the methodology in academic work, please cite the doctoral thesis:

> Medeiros, Antony Seabra de. (2026). *Constructing and Exploring Knowledge for Decision Support*. Ph.D. thesis, Pontifical Catholic University of Rio de Janeiro (PUC-Rio), Brazil.
