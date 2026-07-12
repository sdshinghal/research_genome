# Biological Model

## Purpose

Rather than have a basic CV/ portfolio the idea behind this "research genome" is to have a comprehensive, and dynamic, an interconnected representation of the skills and projects I have worked on through my career. By using the biological metaphor of a genome, it can better represent the way projects, skills, different times and more are related to each other, and is a fun way to conceptualise and visualise them. Furthermore, this also allows the genome to "evolve" and grow as I add on different skills and work on new projects. 

## Design Principles

- Easy to understand but scientifically accurate concepts
- Each concept should have a single, well-defined responsibility.
- New projects, skills, and experiences should fit naturally into the model without requiring new metaphors.
- As this project builds each iteration can be meaningful, however it should always have a goal of being functional, and not a half done project which is left due to being overwhelemed. MVP is most important

## Genome

### Biological Meaning

A genome is the complete set of genetic information that an an organism has. Not every gene is expressed all the time, but every cell contains the same genome.

### Represents in Research Genome

Within research genome it represents the entirety of my professional "DNA". It is the reference manual of everything I have done, with the possible extensibility to more aspects of my life, if the analogy fits. 

The Genome represents the complete professional blueprint from which every project, skill, and professional identity emerges. It is the reference model of my career rather than a chronological record of it.

Contains
- Chromosomes
- Genes

Expressed through
- Cells

Contributes to
- Phenotype

### Open Questions

--

## Chromosomes

Chromosomes organise the genome into distinct structures that contain groups of genes.

## Represents in Research Genome
Chromosomes are high-level domains of expertise.

They provide organisation without changing the meaning of individual genes.

Examples include:

- Programming
- Bioinformatics
- Artificial Intelligence
- Frontend Development
- Backend Development
- Research
- Science Communication

A gene belongs to one chromosome, while a chromosome contains many genes.

One thing to keep track of here is what are the high level organisational choices going to be, for instance programming would involve many skills that also come under bioinformatics, AI, etc. And so better defining the chromosomes may make more sense, perhaps as 3/4 more generic domains, that can be further subdivided as loci

> **Design Note**
>
> Chromosomes should represent broad, mutually exclusive domains wherever possible.

They are organisational structures rather than tags.

The exact chromosome structure remains intentionally undecided until more projects have been modelled.

# Genes

## Biological Meaning

Genes are units of inherited information that encode functional products. Different combinations of genes contribute to different biological functions.

## Represents in Research Genome

Genes represent reusable skills or capabilities that can be expressed in different projects.

Examples include:

- Python
- Docker
- React
- Git
- Snakemake
- FastAPI
- Scientific Writing
- Experimental Design

Genes are intentionally independent of projects.

A single gene may be expressed across many different projects, often at different expression levels.

## Cells

## Biological Meaning

Almost every cell in an organism contains the same genome, will express different genes depending on their function.

## Represents in Research Genome

Cells represent individual projects.

Every project has access to the complete professional genome but only expresses the genes required to fulfil its purpose.

This mirrors how biological cells contain the same genome while expressing different subsets of genes depending on their function.

Examples include:

- Research Genome
- PhD Scout
- MSc Dissertation
- Variant Analysis Pipeline
- White Papers

# Gene Expression

## Biological Meaning

Gene expression determines which genes are active within a particular cell.

Expression levels vary depending on context.

## Represents in Research Genome

Expression describes, both whether a gene is expressed and how strongly a particular skill contributes to a project.

Expression is **not** a measure of competence.

Instead, it represents the importance of that capability within a specific project.

For example:
```
| Gene | Expression |
|------|------------|
| Python | ██████████ |
| FastAPI | ████████ |
| Docker | ███ |
| React | ██ |
```

or 

Scientific Writing

(not expressed)


# Phenotype

## Biological Meaning

A phenotype is the observable characteristics of an organism that emerge from the interaction between its genome and its environment.

## Represents in Research Genome

The phenotype represents my professional identity.

It is not entered manually.

Instead, it emerges naturally from:

- the genome
- gene expression
- expressed projects
- professional contexts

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
│      └── Genes (Skills/ Building Blocks)
│
├── Cells (Projects)
│
├── Gene Expression
│
└── Phenotype
```

- The Genome contains Chromosomes.
- Chromosomes organise Genes.
- Every Cell contains the Genome.
- Different Cells express different Genes.
- Gene expression determines which skills are used within a project.
- The collection of expressed projects contributes to the overall Phenotype.

# Open Questions

### Chromosome Structure

What is the best way to organise chromosomes?

Should they represent:

- Technical disciplines?
- Research domains?
- Types of work?
- Something else?

No decision has been made.

---

### Contexts

Professional contexts (e.g. MSc, Strand Life Sciences, Personal Projects) are important for navigating the portfolio.

However, no biological concept has yet been identified that improves the information architecture.

Contexts therefore remain metadata in Version 1.

---

### Tissues

Can tissues meaningfully represent collections of projects?

This concept remains intentionally undecided until a stronger analogy emerges.

### Mutations

Potential analogue for:

- Learning new skills
- Career pivots
- Major breakthroughs

To be explored after Version 1.

### Regulatory Elements

Potential analogue for:

- Motivation
- Interests
- Values
- Mentors
- External influences

This concept is intentionally postponed.

---

# Future Concepts

The following concepts may be introduced in future versions if they strengthen the information architecture:

- Evolution
- Regulatory Networks
- Signalling Pathways
- Cell Differentiation
- Epigenetics

These are intentionally out of scope for the MVP.

Future concepts should only be introduced if they strengthen the information architecture rather than completing the biological metaphor.

## Version

Current Version: 0.1

Status:
Conceptual design.

The model is expected to evolve throughout the project as the information architecture matures.