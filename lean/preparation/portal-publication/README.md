# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős and Hajnal’s finite-to-countable edge-coloring conjecture (Erdős Problem 596)

## Original statement

    Is it true that there is no ordered pair of finite graphs $(G_1,G_2)$ satisfying both of the following conditions?
    
    1. For every integer $n\geq 1$, there exists a graph $H$ with no copy of $G_1$ such that every $n$-coloring of its edges contains a monochromatic copy of $G_2$.
    2. Every graph $H$ with no copy of $G_1$ admits an edge coloring with $\aleph_0$ available colors that has no monochromatic copy of $G_2$.

## Source or original work

    Paul Erdős, Some problems on finite and infinite graphs, 1987, Problem 5, pages 224–225. This is the countable-color formulation recorded in Erdős Problems 596.

## Definitions and assumptions

    All graphs are simple and undirected. A copy is a subgraph isomorphic to the specified graph. Extra edges among its vertices are allowed. A coloring assigns one color to each edge, with colors drawn from $\{1,\ldots,n\}$ or $\mathbb{N}$ as appropriate. Unused colors are allowed. The host graph $H$ may be infinite.
