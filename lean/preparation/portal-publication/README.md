# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    The first hundred orders of the shifted Pascal matrix

## Original statement

    For every integer $1\le n\le 100$, set $(P_n)_{ij}=\binom{i+1}{j}$ for $0\le i,j<n$. Then $\det(tI_n-P_n)$ is irreducible in $\mathbb Q[t]$.

## Source or original work

    Philip Weiss reported the finite computation on MathOverflow. We record that claim without an independent rerun. Open Math Agents also records the separate result for order five.

## Definitions and assumptions

    Rows and columns both start at zero. Use the first $n$ columns of rows $1$ through $n$ of Pascal's triangle, with $\binom{i+1}{j}=0$ if $j>i+1$. Here $I_n$ is the identity matrix and $t$ an indeterminate.
