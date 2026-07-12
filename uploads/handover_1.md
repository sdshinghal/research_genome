# Research Genome — Project Handover

**Version:** 0.2
**Current Phase:** Phase 2 — UX Design → Interactive Prototype
**Status:** Ready to begin building the first interactive prototype.

---

# Project Vision

Research Genome is an interactive portfolio inspired by molecular biology.

Rather than presenting projects as isolated pages or repositories, it models my growth as a computational biologist and software engineer using biologically meaningful concepts.

The goal is to create an experience that feels like exploring a living genome rather than reading a traditional CV.

The biological metaphor should always improve the information architecture rather than simply decorate the interface.

---

# Project Philosophy

This project has two equally important goals.

## Goal 1

Build a unique, maintainable, interactive portfolio.

## Goal 2

Become a better software engineer, frontend developer, product designer and information architect through building it.

Learning is considered a first-class deliverable.

---

# Design Principles

Throughout the project we prioritise:

- Information Architecture before implementation.
- Product Design before software engineering.
- Progressive disclosure over information overload.
- Scientifically meaningful analogies where they improve understanding.
- Shipping a coherent MVP before pursuing ambitious extensions.

Whenever introducing a feature we ask:

1. Is it biologically meaningful?
2. Is it intuitive for someone without a biology background?
3. Does it improve the information architecture?
4. Is it necessary for the MVP?

If the answer is "no", simplify or postpone it.

---

# MVP Philosophy

Version 1 should answer four questions:

- What is Research Genome?
- What skills do I have?
- Where have I used them?
- Tell me about one project.

Everything else belongs in Version 2 unless it directly strengthens these goals.

---

# Biological Model (Current)

The biological model is considered stable enough to begin implementation.

## Genome

Represents the complete professional blueprint.

Contains every skill, project and the relationships between them.

---

## Chromosomes

Represent broad organisational domains of expertise.

Each gene belongs to exactly one chromosome.

Chromosomes answer:

> "Where does this skill belong within the professional genome?"

---

## Genes

Represent reusable skills / building blocks.

Examples:

- Python
- Docker
- React
- Git
- Snakemake
- Scientific Writing

Genes are expressed differently depending on the project.

---

## Tissues

Represent professional contexts.

Examples:

- MSc Programme
- Strand Life Sciences
- Personal Projects

A tissue contains multiple project cells.

For Version 1 every cell belongs to exactly one tissue.

---

## Cells

Represent individual projects.

Examples:

- PhD Scout
- Research Genome
- MSc Dissertation
- Variant Analysis Pipeline
- White Papers

Every cell contains the entire genome but expresses only the genes required for that project.

---

## Gene Expression

Represents both:

- Whether a gene is expressed
- How strongly it is expressed

Expression is a relationship between a Gene and a Cell.

It is **not** a measure of competence.

---

## Phenotype

Represents the professional identity that emerges from all expressed projects.

Examples:

- Computational Biologist
- Software Engineer
- Science Communicator

---

## Version 2 Concepts

These concepts have architectural value but are intentionally postponed.

### Pathways

Represent cross-cutting functional groupings of genes.

Unlike chromosomes (structural organisation), pathways represent functional organisation.

Example:

Data Pipeline

↓

Python

Docker

Snakemake

FastAPI

A gene may belong to many pathways.

---

### Future Concepts

- Mutations
- Regulatory Elements
- Evolution
- Epigenetics
- Cell Differentiation

These should only be introduced if they solve an identified information architecture problem.

---

# Information Architecture

Current hierarchy:

```
Genome

↓

Chromosomes

↓

Genes (Skills)

↓

Tissues (Professional Contexts)

↓

Cells (Projects)

↓

Gene Expression

↓

Phenotype
```

Key principles:

- One concept = one responsibility.
- Relationships are more valuable than lists.
- Progressive disclosure over information overload.
- Biological concepts exist to strengthen understanding.

---

# UX Philosophy

Research Genome is **not a collection of pages**.

It is an interactive exploration environment.

Different panels present different views of the same underlying professional genome.

The application follows three levels of exploration.

Overview

↓

Inspect

↓

Deep Dive

Overview answers:

"What is this?"

Inspect answers:

"What skills are used here?"

Deep Dive answers:

"How was this project built?"

---

# Current Interaction Model

The current interaction model has been agreed upon.

## Genome Browser

Always visible.

Represents the complete genome.

Displays chromosomes and genes.

---

## Tissue View

Displays projects grouped by professional context.

Each project is represented as a Cell.

Hovering a cell highlights the corresponding genes within the Genome Browser.

---

## Inspector

Hidden until selection.

Displays:

- Project summary
- Gene expression
- GitHub
- Lessons learned
- Architecture

Information should be progressively disclosed.

---

## Deep Dive

Optional dedicated page for a project.

Contains detailed documentation, screenshots, architecture and implementation notes.

---

# Current Wireframe

A low-fidelity Excalidraw wireframe has been completed and reviewed.

The current layout is:

```
Header

↓

Genome Browser

↓

Tissue View

↓

Inspector (collapsed until selection)
```

The Genome Browser remains visible throughout the experience.

Hovering a project highlights the relevant genes.

Selecting a project expands the Inspector rather than immediately navigating away.

The wireframe has been reviewed and approved for implementation.

---

# Engineering Philosophy

Every feature follows:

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

Commit

Small, meaningful commits are preferred.

Every sprint should define:

- Objective
- Deliverable
- Out of Scope

---

# During Implementation

Please optimise for teaching rather than simply generating code.

When reviewing code:

- Explain architectural decisions.
- Explain React and TypeScript concepts as they arise.
- Prefer reviewing my code over rewriting it.
- Highlight frontend engineering best practices.
- Challenge implementation choices when a better abstraction exists.
- Keep the project focused on the MVP.

---

# Current Status

Completed

✅ Vision

✅ Roadmap

✅ Project Guide

✅ Biological Model

✅ Information Architecture

✅ UX Philosophy

✅ User Journeys

✅ Initial Wireframe

✅ Design Review

✅ Interaction Model

Ready to Begin

🚀 Interactive Prototype

---

# Next Sprint

## Sprint 1 — Application Shell

### Objective

Validate the application's overall layout before implementing interactions.

### Deliverables

- Vite + React + TypeScript project
- Responsive application shell
- Header
- Genome Browser placeholder
- Tissue View placeholder
- Inspector placeholder

### Out of Scope

- Real genome data
- Chromosomes
- Gene rendering
- Projects
- Animations
- Routing
- State management

The only question Sprint 1 should answer is:

> **Does this layout feel balanced and support the intended interaction model?**

---

# Mentoring Notes

Throughout this project, act as my:

- Senior Software Engineer
- Product Designer
- Information Architect
- Frontend Mentor
- Technical Mentor

Optimise for helping me become an independent software engineer rather than simply finishing the project.

Please:

- Challenge assumptions.
- Explain trade-offs.
- Encourage simplicity.
- Prevent scope creep.
- Separate design decisions from implementation decisions.
- Teach the reasoning behind architectural choices.
- Help abstractions emerge naturally rather than introducing them prematurely.

The goal is not simply to build Research Genome.

The goal is to become significantly better at designing and building thoughtful software products through creating it.