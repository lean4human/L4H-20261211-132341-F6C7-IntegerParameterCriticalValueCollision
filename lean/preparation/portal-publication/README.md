# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Fan–Kobayashi–Molnar question on critical-value collisions at integer parameters

## Original statement

    For real numbers $\kappa>1$, $x>1$, and $a\ge 1$, define
    
    $$
    F^{[\kappa]}(x,a)=\frac{1}{\kappa\log x}\log\!\left(
    \frac{(x^{a+1}-1)^\kappa-(x^a-1)^\kappa}
         {(x^{a+1}-x)^\kappa-(x^a-x)^\kappa}
    \right).
    $$
    
    For a prime $p$, define its set of critical values by
    
    $$
    E_p^{[\kappa]}=\{F^{[\kappa]}(p,j): j\in\mathbb{Z}_{>0}\}.
    $$
    
    Given any two distinct primes $p$ and $q$, does there exist an integer $\kappa>1$ for which the following holds?
    
    $$
    E_p^{[\kappa]}\cap E_q^{[\kappa]}\ne\varnothing.
    \tag{73}
    $$
    
    Equivalently, can one choose an integer $\kappa>1$ and positive integers $i$ and $j$ for which the following equality holds?
    
    $$
    F^{[\kappa]}(p,i)=F^{[\kappa]}(q,j).
    $$

## Source or original work

    Steve Fan, Mits Kobayashi and Grant Molnar, A family of analogues to the Robin criterion, first arXiv version, third of November twenty twenty-five. Section Eight, page forty-one, the third question immediately following Equation Seventy-Three.

## Definitions and assumptions

    The primes $p$ and $q$ are distinct natural numbers. The witness $\kappa$ is an integer greater than $1$ and is viewed as a real number when it is used in $F^{[\kappa]}$. The indices $i$ and $j$ are positive integers.
