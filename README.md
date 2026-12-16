# Uncapacitated Facility Location with Bounded Subdeterminants

Taegyun Hwang  
Seoul National University  
December 16, 2026 (revised manuscript)

[Read the current manuscript (PDF)](ufl-bounded-subdeterminants.pdf).

## Overview

This manuscript presents a candidate strongly polynomial-time algorithm for weighted uncapacitated facility location on incomplete bipartite graphs with bounded subdeterminants.

The problem was identified as an open question by Fiorini et al. in [Combinatorial Optimization with Bounded Subdeterminants](https://arxiv.org/abs/2611.13065) (2026).

The proposed approach establishes a structural theorem for mixed-theta transversals in bipartite graphs and reduces the resulting optimization problems to weighted matching and integer programming with at most two nonzero entries per row.

## Status

Preliminary manuscript, not peer reviewed; independent verification is welcome. The revised paper describes the scope of a Lean 4 formalization, including the mixed-theta transversal theorem and a reduction that takes two external optimization algorithms as explicit parameters with correctness and resource guarantees. This is not an unconditional end-to-end machine-level verification of the algorithm. See the manuscript for the precise scope and limitations.

Comments, corrections, and counterexamples are welcome.

## AI Disclosure

GPT-6.3 Astra was used to discover the main structural theorem and contributed substantially to the algorithmic reductions, proofs, Lean formalization, and manuscript preparation.

## Version History

- December 16, 2026: Revised manuscript (v0.2), including the scope of the Lean 4 formalization.
- December 15, 2026: [Initial public release (v0.1)](https://github.com/htg1616/ufl-bounded-subdeterminants/releases/tag/v0.1).
