# Biological Model

## Purpose

Rather than have a basic CV/portfolio, the idea behind this "research genome" is to have a comprehensive, dynamic, interconnected representation of the skills and projects I have worked on through my career. By using the biological metaphor of a genome, it can better represent the way projects, skills, different times and more are related to each other, and is a fun way to conceptualise and visualise them. Furthermore, this also allows the genome to "evolve" and grow as I add on different skills and work on new projects.

## Design Principles

- Easy to understand but scientifically accurate concepts
- Each concept should have a single, well-defined responsibility.
- New projects, skills, and experiences should fit naturally into the model without requiring new metaphors.
- As this project builds, each iteration can be meaningful, however it should always have a goal of being functional, and not a half-done project which is left due to being overwhelmed. MVP is most important.

## Genome

### Biological Meaning

A genome is the complete set of genetic information that an organism has. Not every gene is expressed all the time, but every cell contains the same genome.

### Represents in Research Genome

Within research genome it represents the entirety of my professional "DNA". It is the reference manual of everything I have done, with possible extensibility to more aspects of my life, if the analogy fits.

The Genome represents the complete professional blueprint from which every project, skill, and professional identity emerges. It is the reference model of my career rather than a chronological record of it.

Contains
- Chromosomes
- Genes
- Pathways

Expressed through
- Cells (within Tissues)

Contributes to
- Phenotype

## Chromosomes

Chromosomes organise the genome into distinct structures that contain groups of genes.

### Represents in Research Genome

Chromosomes are broad, mutually exclusive domains representing *the primary domain to which a skill belongs within the portfolio** — not what it's used for.

Examples:
- Wet Lab & Genetics
- Computational Biology
- Software Engineering
- Science Communication

A gene belongs to exactly one chromosome (its origin domain). A chromosome contains many genes.

> **Design Note**
>
> Chromosomes should represent broad, mutually exclusive domains wherever possible. They are organisational structures rather than tags — answering "where did I learn this," not "what do I use this for."

Keep the chromosome list small (4–6) and stable. Resist the urge to add a chromosome per tool or technology — that's what Pathways are for.


## Genes

### Biological Meaning

Genes are units of inherited information that encode functional products. Different combinations of genes contribute to different biological functions.

### Represents in Research Genome

Genes represent reusable skills or capabilities that can be expressed in different projects.

Examples:
- Python
- Docker
- React
- Git
- Snakemake
- FastAPI
- Scientific Writing
- Experimental Design

Genes are intentionally independent of projects. A single gene may be expressed across many different projects, often at different expression levels. A gene belongs to one chromosome and may belong to multiple pathways.

## Tissues

### Biological Meaning

A tissue is a collection of similar cells that work together to perform a shared function.

While individual cells are the fundamental functional unit of life, tissues organise those cells into higher-level structures.

### Represents in Research Genome

Tissues represent professional contexts.

Just as biological tissues group together cells that operate within the same biological environment, Research Genome groups together projects that were developed within the same professional context.

Examples include:

- MSc Programme
- Strand Life Sciences
- Personal Projects
- Future PhD

Each tissue contains multiple project cells that collectively describe work completed within that environment.

Within the interface, tissues act as the primary organisational view for projects.

Selecting a tissue filters the visible cells without changing the underlying genome.

This mirrors how different biological tissues express the same genome while exhibiting different functional characteristics.

> **Design Note**
>
> For Version 1, every cell belongs to exactly one tissue.
>
> Although projects may naturally span multiple professional contexts, restricting each project to a single primary tissue simplifies both the biological model and the user experience.
>
> This decision can be revisited in a future version if the need arises.

## Cells

### Biological Meaning

Almost every cell in an organism contains the same genome, but will express different genes depending on their function.

### Represents in Research Genome

Cells represent individual projects.

Every project has access to the complete professional genome but only expresses the genes required to fulfil its purpose. This mirrors how biological cells contain the same genome while expressing different subsets of genes depending on their function.

Examples:
- Research Genome
- PhD Scout
- MSc Dissertation
- Variant Analysis Pipeline
- White Papers

## Gene Expression

### Biological Meaning

Gene expression determines which genes are active within a particular cell. Expression levels vary depending on context.

### Represents in Research Genome

Expression describes both whether a gene is expressed and how strongly a particular skill contributes to a project.

Expression is **not** a measure of competence. Instead, it represents the importance of that capability within a specific project.

**Modelling note:** expression must be represented as a relationship between a gene and a cell (`gene_id, cell_id, expression_level`) — never as an attribute stored on the Gene or the Cell alone. The same gene will have different expression levels in different cells; storing it on either object independently breaks that.

Example:
```
| Gene | Expression |
|------|------------|
| Python | ██████████ |
| FastAPI | ████████ |
| Docker | ███ |
| React | ██ |
```

or

Scientific Writing (not expressed)

## Phenotype

### Biological Meaning

A phenotype is the observable characteristics of an organism that emerge from the interaction between its genome and its environment.

### Represents in Research Genome

The phenotype represents my professional identity.

It is not entered manually. Instead, it emerges naturally from:
- the genome
- gene expression
- expressed projects (cells)
- tissues (professional contexts)

Possible phenotypes include:
- Computational Biologist
- Software Engineer
- Science Communicator
- Educator

## Relationships

```
Genome
│
├── Chromosomes
│      └── Genes (Skills / Building Blocks)
│
├── Pathways
│      └── Genes (many-to-many, cross-chromosome)
│
├── Tissues (Professional Contexts)
│      └── Cells (Projects)
│
├── Gene Expression (Gene × Cell edge)
│
└── Phenotype (emergent)
```

- The Genome contains Chromosomes, Genes, and Pathways.
- A Chromosome organises Genes by origin domain (one chromosome per gene).
- A Pathway groups Genes by function, cutting across chromosomes (many pathways per gene).
- A Tissue groups Cells by professional context (one tissue per cell).
- Every Cell contains the full Genome.
- Different Cells express different Genes, via the Gene Expression relationship.
- The collection of expressed projects, across tissues, contributes to the overall Phenotype.

## Open Questions

### Chromosome Structure — resolved for v0.2

Chromosomes represent origin domain (where a skill was learned), kept to 4–6 broad, mutually exclusive categories. Cross-cutting functional groupings are now handled separately by Pathways.


### Mutations — split into two concepts for future versions

On reflection, "learning a new skill" and "a career pivot" are different biological events and should not share one concept:

- **Mutation** = acquisition of a genuinely new gene (new genetic material appearing in the genome). Maps to learning a skill that didn't exist in the genome before.
- **Cell Differentiation** = a shift in which existing (and newly acquired) genes are expressed strongly, without the genome itself changing shape. Maps to a career pivot — e.g. MSc → bioinformatics didn't require an entirely new genome, it required existing and new genes to be expressed differently.

Both are postponed past v1, but should be modelled as separate event types when the Evolution phase (Phase 8) begins.

### Regulatory Elements

Potential analogue for motivation, interests, values, mentors, external influences. Still postponed.

**Note for future self:** once Tissues exist as environments, they are already halfway to being regulatory elements — a tissue's environment could plausibly influence expression levels without changing the genome. Revisit this link when Regulatory Elements is picked back up.

---

# Future Concepts


## Pathways

### Biological Meaning

A pathway is a functional network of genes that work together toward a shared outcome (e.g. glycolysis), often drawing on genes located across many different chromosomes.

### Represents in Research Genome

Pathways represent **cross-cutting functional groupings** — what a skill is *used for*, independent of where it was learned.

Examples:
- Data Pipelines (Python, Docker, Snakemake, FastAPI)
- Interactive Interfaces (React, FastAPI, WebSockets)
- Scientific Storytelling (Scientific Writing, Data Visualisation, Content Strategy)

A gene may belong to many pathways. This is what resolves the "Python belongs to bioinformatics, AI, and backend at once" problem without weakening chromosome exclusivity: chromosome = origin (one), pathway = function (many).

### Open Questions

- How many pathways is too many before this becomes an unstructured tag system again? Revisit after Version 1 has real data.

Pathways are intentionally postponed until Version 2.

They solve cross-cutting functional classification without weakening the chromosome model, but are not required for the MVP.

-----

The following concepts may be introduced in future versions if they strengthen the information architecture:
- Evolution
- Regulatory Networks
- Signalling Pathways (distinct from Pathways above — reconsider naming collision if both are introduced)
- Cell Differentiation
- Epigenetics

These are intentionally out of scope for the MVP. Future concepts should only be introduced if they strengthen the information architecture rather than completing the biological metaphor.

## Version

Current Version: 0.2

Status:
Conceptual design. Chromosome/Pathway split and Tissue/Context merge incorporated from review. Mutation vs. Differentiation split noted for future Evolution phase.

The model is expected to evolve throughout the project as the information architecture matures.