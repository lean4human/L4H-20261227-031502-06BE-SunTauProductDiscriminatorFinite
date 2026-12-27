# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Separating Ramanujan tau products through the verified range

## Original statement

    Let $\tau(k)$ be Ramanujan’s tau function, defined by the formal power series
    $$\sum_{k\ge1}\tau(k)q^k=q\prod_{d\ge1}(1-q^d)^{24}.$$
    Set $c(k)=\tau(k)(\tau(k)-1)$. For each integer $n\ge1$, let $a(n)$, when it exists, be the least positive integer $m$ for which $c(1),\ldots,c(n)$ are pairwise incongruent modulo $m$.
    
    For every $1\le n\le13585$, the minimum $a(n)$ exists. In this range $a(1)=1$, $a(37)=5^4=625$, and $a(n)$ is prime at every other index.

## Source or original work

    Zhi-Wei Sun reported the finite range and supplied the table. Michel Marcus contributed a PARI program. In Open Math Agents, longvvy checked the nonexceptional cases through one hundred. The proposed extension by jmillertasirio reaches two hundred and identifies both exceptional values.

## Definitions and assumptions

    All positive moduli are eligible, including $1$. Distinctness is required for every $1\le i<j\le n$. The products are formed over the integers before reduction.
