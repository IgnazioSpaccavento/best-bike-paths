# Best Bike Paths (BBP) — RASD & DD

> Software Engineering 2 — A.Y. 2025/2026 · Politecnico di Milano

**Authors:** Ignazio Spaccavento, Nicola Attanasio, Christian Miele

---

## Project Description

**Best Bike Paths (BBP)** is a mobile application designed to help cyclists find, record, and share optimal bike paths. The system leverages crowdsourced data from its community to build a continuously updated inventory of routes, scoring each path based on quality, safety, and freshness of user feedback.

Key features of the BBP platform:

- **Automatic trip tracking** — GPS and sensor data collected in real time during a ride
- **Manual trip registration** — users can log a completed trip retroactively
- **Path search** — find routes between two points, ranked by a composite path score
- **Community feedback** — anonymous reports on potholes, traffic, and foot traffic
- **Personal statistics** — track cycling performance and progress over time
- **Weather integration** — route scoring enriched with meteorological data

The architecture adopts a **microservices** approach deployed on a two-tier client–server model, with a mobile fat client for the presentation layer and independently scalable backend services for business logic.

---

## Documents

The `DeliveryFolder/` directory contains the final submitted versions of all documents.

| Document | Version | PDF |
|---|---|---|
| Requirements Analysis and Specification Document (RASD) | v1 | [`DeliveryFolder/RASDv1.pdf`](DeliveryFolder/RASDv1.pdf) |
| Requirements Analysis and Specification Document (RASD) | v2 | [`DeliveryFolder/RASDv2.pdf`](DeliveryFolder/RASDv2.pdf) |
| Design Document (DD) | v1 | [`DeliveryFolder/DDv1.pdf`](DeliveryFolder/DDv1.pdf) |

### RASD Contents
- Functional and non-functional requirements
- Use case scenarios and UML diagrams (use case, sequence, state, activity, class)
- Domain assumptions and world/shared phenomena
- Formal analysis using Alloy
- Effort estimation

### DD Contents
- Architectural design (microservices, component and deployment diagrams)
- User interface design and UX flowcharts
- Requirements traceability matrix
- Implementation, integration, and test plan
- Effort estimation

---

## Repository Structure

```
.
├── DeliveryFolder/          # Final PDF deliverables
│   ├── RASDv1.pdf
│   ├── RASDv2.pdf
│   └── DDv1.pdf
├── RASDv2_latex/            # LaTeX source for RASD v2
│   ├── main.tex
│   ├── main.bib
│   ├── commandsFile.tex
│   ├── Files/               # Section source files
│   └── Images/              # Diagrams and UI mockups
└── DDv1_latex/              # LaTeX source for DD v1
    ├── main.tex
    ├── main.bib
    ├── commandsFile.tex
    ├── Files/               # Section source files
    └── Images/              # Diagrams, UC diagrams, UI mockups
```

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| LaTeX | Document typesetting |
| PlantUML | UML diagram modeling |
| Alloy Analyzer | Formal specification and verification |
| Lovable | AI-assisted UI prototype generation |
| Google Docs | Real-time collaborative drafting |

---

## Use of AI

For the design of the user interface, we used AI exclusively as a supporting tool. Specifically, we used [Lovable](https://lovable.dev) to streamline UI generation. Our workflow:

1. **Initial input** — we provided core scenarios, functional requirements, and a general visual style direction.
2. **Iterative refinement** — we adjusted the generated interface through targeted prompts to align with technical specifications.
3. **Consistency check** — the final result was validated against the requirements defined in the RASD and DD.

AI acted as a collaborative accelerator; all design decisions and consistency checks remained under human control.

---

## Academic Context

This project was developed as part of the **Software Engineering 2** course (A.Y. 2025/2026) at **Politecnico di Milano**, under the guidance of the course instructors. The assignment required producing a full RASD and DD following standard software engineering methodologies.

---

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE).  
You are free to share and adapt this material for any purpose, provided appropriate credit is given.
