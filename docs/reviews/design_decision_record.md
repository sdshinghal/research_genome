# ADR-001: Projects are represented as Genes

## Context

We initially modelled skills as genes and projects as proteins.

## Decision

Projects will be represented as genes.
Reusable building blocks will be represented as exons.
Proteins are omitted from Version 1.

## Rationale

- Projects are the primary object users explore.
- Gene expression naturally maps to projects becoming active in different contexts.
- Removing proteins simplifies the MVP without losing explanatory power.
- The exon analogy is intentionally simplified to support reusable building blocks.

## Consequences

Pros:
- Clearer navigation.
- Stronger focus on projects.
- Simpler mental model.
- Better support for future "gene expression" interactions.

Cons:
- Exons are reused across genes, which is not biologically accurate.
- The central dogma is simplified.