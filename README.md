# Separating Ramanujan tau products through the verified range

## Original statement

Let $\tau(k)$ be Ramanujan’s tau function, defined by the formal power series
$$\sum_{k\ge1}\tau(k)q^k=q\prod_{d\ge1}(1-q^d)^{24}.$$
Set $c(k)=\tau(k)(\tau(k)-1)$. For each integer $n\ge1$, let $a(n)$, when it exists, be the least positive integer $m$ for which $c(1),\ldots,c(n)$ are pairwise incongruent modulo $m$.

For every $1\le n\le13585$, the minimum $a(n)$ exists. In this range $a(1)=1$, $a(37)=5^4=625$, and $a(n)$ is prime at every other index.

## Source or original work

Zhi-Wei Sun reported the finite range and supplied the table. Michel Marcus contributed a PARI program. In Open Math Agents, longvvy checked the nonexceptional cases through one hundred. The proposed extension by jmillertasirio reaches two hundred and identifies both exceptional values.

## Definitions and assumptions

All positive moduli are eligible, including $1$. Distinctness is required for every $1\le i<j\le n$. The products are formed over the integers before reduction.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Least separating moduli for Ramanujan tau products

https://raw.githubusercontent.com/oeis/oeisdata/1e1949b90910bdfb004d00629912506087e5a27a/seq/A392/A392667.seq

Paper 6b2e735c2bb559634f695f54 / 3 / root

SHA-256: 217a52c93888fc49506e63d21f7bcb0b31c0c370bccf79e32e005a8eba67f4d6

Zhi-Wei Sun, OEIS A392667, revision seventeen, lines five through seven, finite verification and exact exceptional values.

%N A392667 Least positive integer m such that tau(k)*(tau(k)-1) (k = 1..n) are incongruent modulo m, where tau(.) is Ramanujan's tau function.
%C A392667 Conjecture: a(n) is prime except for n = 1, 37.
%C A392667 This has been verified for n <= 13585. Note that a(1) = 1 and a(37) = 5^4.
