---
id: "dec_2bdbd88a372c"
type: step
program: "deligne-conjecture-on-critical-values-of-motivic-l-funct"
title: "Decompose: Formalize Deligne conjecture on coefficient-equivariant critical motivic L-values in Lean 4"
kind: "decompose"
status: "verified"
weight: 90
downstream: 2
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/deligne-conjecture-on-critical-values-of-motivic-l-funct/#step-dec_2bdbd88a372c"
tags:
  - agihome/step
  - agihome/program/deligne-conjecture-on-critical-values-of-motivic-l-funct
  - agihome/status/verified
---

# Decompose: Formalize Deligne conjecture on coefficient-equivariant critical motivic L-values in Lean 4

Program: [[programs/deligne-conjecture-on-critical-values-of-motivic-l-funct/index|Deligne conjecture on coefficient-equivariant critical motivic L-values]] · Status: `verified` · Kind: `decompose` · Weight: 90

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Deligne conjecture on coefficient-equivariant critical motivic L-values: For every pure motive M over Q with coefficients in a number field E, in Deligne's geometric realization formalism (Betti, de Rham and compatible l-adic realizations with comparison, dual, tensor and Tate-twist structures), and every critical integer n, the normalized finite L-value vector L(M,n)/((2*pi*i)^(n*d_sign)*c^sign(M)) lies in the diagonal E inside E tensor C, where sign=(-1)^n and d_sign=dim_E H_B^sign(M). Here H_B^sign is the sign eigenspace of complex conjugation, and c^sign is the determinant of the Betti/de Rham comparison to the corresponding filtration quotient, computed in E-rational bases and defined modulo E-units as in Deligne1.7/2.6. Critical means that L_infinity(sigma,M,s) and L_infinity(sigma,Mdual,1-s) have no pole at s=n for every embedding sigma:E->C (equivalently use Mdual(1) at -s). Use finite, not completed, L-functions with the compatible E-valued local factors of2.2. Analytic continuation giving finite values at the selected critical integer and the source's well-defined compatible realizations/local factors are defining prerequisites, not assertions proved by this period law and not a restriction to cases whose continuation is already known. The simultaneous embedding vector must come from one element of E; unrelated componentwise algebraicity is insufficient. All-zero values are allowed, but mixed zero/nonzero components do not satisfy the diagonal membership. No general nonvanishing or order-of-zero assertion from Deligne2.7 is appended.

## Dependencies

### Requires

- [[programs/deligne-conjecture-on-critical-values-of-motivic-l-funct/pm-065-formalize|Formalize Deligne conjecture on coefficient-equivariant critical motivic L-values in Lean 4]]

### Unlocks

- [[programs/deligne-conjecture-on-critical-values-of-motivic-l-funct/frt_64eb0a59f6bb|Push the frontier: Deligne conjecture on coefficient-equivariant critical motivic L-values]]

<!-- agihome:end -->

## Notes
