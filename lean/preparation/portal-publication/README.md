# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Winkler's bound is attained for two to twenty-three piles of two cards except six, and for twenty-five and twenty-seven

## Original statement

    For every $n$ with $2\le n\le23$ and $n\ne6$, and for $n=25$ and $n=27$, $a(n)=\lceil n(2n-1)/3\rceil$.

## Source or original work

    Martin Strehler, arXiv 2612.11309 version 1, Section 1, list of results, item 3; solutions for nine piles on in Section 5; values for at most eight piles from OEIS A013927, as Section 5 states.

## Definitions and assumptions

    Cards are named by their starting pile, so pile $i$ starts as $\{i,i\}$ and must end as $\{n+1-i,n+1-i\}$. A move exchanges a card $x$ of pile $i$ with a card $y\ne x$ of pile $i+1$, and $a(n)$ is the least number of moves that reverse the order of the $n$ piles.
