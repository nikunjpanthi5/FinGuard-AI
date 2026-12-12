# Project Documentation

This directory stores the formal and technical documentation for FinGuard AI.

## Planned documents

- **Software Requirements Specification (SRS):** approved scope, functional and non-functional requirements, interfaces, constraints, assumptions, and acceptance criteria.
- **Project proposal:** motivation, problem statement, objectives, literature review, methodology, feasibility, project plan, and expected outcomes.
- **System design:** architecture, data-flow diagrams, use-case diagrams, ER diagram, activity diagrams, and API design.
- **Dataset documentation:** data dictionaries, dataset cards, provenance, licensing, and preprocessing decisions. Dataset-specific guidance begins in [../datasets/README.md](../datasets/README.md).
- **Model documentation:** experiment plans, feature definitions, evaluation protocols, limitations, and model cards.
- **User and developer guides:** setup, operation, testing, and contribution instructions.

## Documentation principles

1. Keep requirements traceable to design, implementation, and tests.
2. Use stable identifiers for requirements and test cases.
3. Distinguish proposed functionality from implemented and verified functionality.
4. Cite original sources and record access dates for external datasets and research.
5. Never invent experimental results, citations, approvals, or compliance claims.
6. Record material changes to scope and design.

## Suggested layout

```text
docs/
├── README.md
├── requirements/
├── proposal/
├── architecture/
├── design/
├── api/
└── user-guide/
```

Formal university submissions should be maintained in the appropriate documentation workflow and reviewed by the project supervisor and team before being treated as approved.
