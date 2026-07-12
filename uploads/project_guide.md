# Research Genome — Project Guide

> *"A portfolio that can evolve like a living genome."*

---

# Vision

Research Genome is an interactive portfolio that models my growth as a computational biologist and software engineer using biologically meaningful concepts.

Rather than presenting projects as isolated repositories, the website should feel like exploring a living genome.

The biological metaphor should organise information rather than simply decorate the interface.

Biological fidelity is important, but subordinate to information architecture.

Where a biologically perfect analogy would make the portfolio harder to understand, we prefer a simpler, clearly documented analogy.

Ultimately, the website should answer:

> **"How has this researcher's genome evolved?"**

rather than

> **"What projects have they completed?"**

---

# Project Philosophy

This project has two equally important goals.

## Goal 1

Build a unique, maintainable, interactive portfolio.

## Goal 2

Become a better software engineer, product designer, information architect and frontend developer through building it.

Learning is considered a first-class deliverable.

---

# Guiding Principles

Whenever introducing a new feature, ask:

1. Is it biologically meaningful?
2. Is it intuitive for someone without a biology background?
3. Does it improve the organisation of information?
4. Does it naturally emerge from the biological model?

Additionally: 
- Avoid introducing biological concepts solely for completeness. 
- Every concept must improve the information architecture or remain an open question for a future version.

If the answer is "no", simplify rather than force the metaphor.


---

# Working Philosophy

We optimise for understanding before implementation.

For every significant feature:

Research

↓

Concept

↓

Critique

↓

Prototype

↓

Implement

↓

Review

↓

Refine

↓

Document

↓

Commit

---

# Roadmap

## Phase 1 — Research & Information Architecture *(Current)*

### Objective

Design the conceptual model before writing code.

### Deliverables

- Biological model
- Information architecture
- Concept diagrams
- Project documentation

### Learning

- Systems Thinking
- Information Architecture
- Product Design

---

## Phase 2 — User Experience Design

### Objective

Design how users explore the genome.

### Deliverables

- User journeys
- Navigation model
- Wireframes

### Learning

- UX Design
- HCI
- Navigation Design

---

## Phase 3 — Data Model

### Objective

Represent the biological model as software.

### Deliverables

- JSON schema
- TypeScript interfaces
- Example genome

### Learning

- Data Modelling
- Software Architecture

---

## Phase 4 — Visual Language

### Objective

Develop a visual language inspired by genome browsers.

### Deliverables

- Design system
- Colour palette
- Typography
- Components

### Learning

- Data Visualisation
- Design Systems

---

## Phase 5 — Static Prototype

### Objective

Validate the design before introducing complexity.

### Deliverables

- Homepage
- Gene Expression View
- Genome Browser
- Chromosome Inspector
- Gene Inspector
- Project (Cell) Inspector
- Phenotype


### Learning

- HTML
- CSS
- Responsive Design

---

## Phase 6 — Interactive Genome

### Objective

Bring the genome to life.

### Features

- Selection
- Highlighting
- Zooming
- Expression overlays
- Search
- Cell switching

### Learning

- JavaScript
- State Management
- Interaction Design

---

## Phase 7 — Populate the Genome

Populate the website with real projects.

Examples:

- PhD Scout
- ADHD Assistant
- MSc Dissertation
- Bioinformatics Curriculum
- White Papers

---

## Phase 8 — Evolution

Represent growth over time.

Examples:

- Timeline
- Mutations
- Skill acquisition
- Genome versions

---

## Phase 9 — Future Ideas

These are intentionally out of scope.

Examples

- GitHub integration
- Google Scholar
- ORCID
- AI Search
- Automatic project summaries

---

# Parallel Learning Track

Every phase should produce learning artefacts alongside code.

Example:

```
docs/

    learning/

        phase-01.md
        phase-02.md
        ...
```

Each learning document should contain:

- New concepts
- New terminology
- Design decisions
- Architectural lessons
- Mistakes made
- Questions for future investigation
- Reflection

The objective is to document how my thinking evolves throughout the project.

---

# Documentation Structure

```
Research-Genome/

│
├── docs/
│
│   ├── concepts/
│   │
│   │   biological-model.md
│   │   information-architecture.md
│   │   ux-principles.md
│   │
│   ├── research/
│   │
│   │   genome-browsers.md
│   │   interaction-design.md
│   │
│   ├── learning/
│   │
│   │   phase-01.md
│   │
│   ├── reviews/
│   │
│   │   review-01.md
│   │
│   └── implementation/
│
│       architecture.md
│       frontend.md
│
└── README.md
```

---

# Definition of Success

Version 1 is successful if someone can:

- Understand the biological metaphor without explanation.
- Explore the website naturally.
- Understand how projects relate to one another.
- Understand how skills combine to produce projects.
- Gain a sense of my evolution as a researcher and engineer.

The biological model should also be **generative**.

New projects, skills, employers and experiences should fit naturally into the model rather than requiring new metaphors.

---
# Insights as it Develops:

Research Genome is not a collection of pages. It is a single, interactive exploration environment where multiple coordinated views present different aspects of the same underlying professional genome. 

Research Genome is an interactive exploration environment rather than a collection of pages. Multiple coordinated views should present different perspectives of the same underlying data.

## Navigation Philosophy

Research Genome follows the principle of progressive disclosure.

The interface should present only the information required for the current level of exploration.

Users should move naturally through three stages:

Overview

↓

Inspect

↓

Deep Dive

Rather than overwhelming users with every available detail, additional information should appear only when curiosity demands it.


## Note: 

Pathways will be implemented in v2

### Design Constraints:

Every screen should answer one primary question.

Overview

"What capabilities exist?"

Hover

"Where is this capability used?"

Inspector

"What is this project?"

Deep Dive

"How was this built?"


# Current Focus

> **Only work on one phase at a time.**

Current Phase:

✅ Phase 2 — UX Design / Interactive Prototype

Current Objective:

Build the first interactive prototype and validate the interaction model.

Ignore everything else until this is complete.


## Version

Current Version: 0.1

Status:
Conceptual design.

The model is expected to evolve throughout the project as the information architecture matures.