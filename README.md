# Winkler's bound is attained for two to twenty-three piles of two cards except six, and for twenty-five and twenty-seven

## Original statement

For every $n$ with $2\le n\le23$ and $n\ne6$, and for $n=25$ and $n=27$, $a(n)=\lceil n(2n-1)/3\rceil$.

## Source or original work

Martin Strehler, arXiv 2612.11309 version 1, Section 1, list of results, item 3; solutions for nine piles on in Section 5; values for at most eight piles from OEIS A013927, as Section 5 states.

## Definitions and assumptions

Cards are named by their starting pile, so pile $i$ starts as $\{i,i\}$ and must end as $\{n+1-i,n+1-i\}$. A move exchanges a card $x$ of pile $i$ with a card $y\ne x$ of pile $i+1$, and $a(n)$ is the least number of moves that reverse the order of the $n$ piles.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Section 1, Introduction

https://arxiv.org/pdf/2612.11309v1

Paper 6b2a01fcc055d8e48efa95e3 / 9 / s1

SHA-256: 14a0a0020f6a06114448902fc4dbec09adad6d8dd83f56253509fbefbd46edc4

Page 1, Section 1, list of results, item 3

3. explicit optimal solutions for 9 ≤ n ≤ 23 and n = 25, 27 (Section 5), giving a(n) = ⌈n(2n − 1)/3⌉ (2 ≤ n ≤ 23, n ≠ 6; n = 25, 27).
