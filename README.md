# Uncapacitated Facility Location with Bounded Subdeterminants

Taegyun Hwang  
Seoul National University  
Updated December 30, 2026

[Read the current manuscript (PDF)](ufl-bounded-subdeterminants.pdf).

## Overview

This manuscript proposes a deterministic strongly polynomial-time algorithm for weighted uncapacitated facility location (UFL) on arbitrary bipartite service graphs with bounded subdeterminants. It suffices to bound the maximum number of vertex-disjoint cycles of length 2 modulo 4.

The problem was identified as an open question by Fiorini et al. in [Combinatorial Optimization with Bounded Subdeterminants](https://arxiv.org/abs/2611.13065) (2026).

The main structural result gives a polynomial-time algorithm that finds $q$ vertex-disjoint mixed thetas and a set of $O(q \log(q+1))$ vertices meeting every mixed theta in a two-colored graph. This bound is asymptotically tight. In the UFL algorithm, fixing the decisions at these vertices leaves subproblems solvable by weighted matching and weighted stable set.

The manuscript also proves W[1]-hardness for the cycle-packing parameter and relates UFL parameterized by the subdeterminant bound to weighted stable set parameterized by odd cycle packing via deterministic fixed-parameter Turing reductions in both directions.

## Status

This is a preliminary manuscript and has not been peer reviewed. The new proofs in this revision have not been formally verified.

Comments, corrections, and counterexamples are welcome.

## AI Disclosure

GPT-6.3 Astra was used to discover the mixed-theta transversal theorem. AI assistance also contributed to the reductions, proofs, formalization, and preparation of the manuscript. The acknowledgments describe OpenAI Codex's contributions to this revision.

## Version History

- December 30, 2026: Revised manuscript with tight mixed-theta packing and covering bounds, an updated UFL algorithm, and parameterized complexity results.
- December 16, 2026: Revised manuscript (v0.2), including the scope of the Lean 4 formalization.
- December 15, 2026: [Initial public release (v0.1)](https://github.com/htg1616/ufl-bounded-subdeterminants/releases/tag/v0.1).
