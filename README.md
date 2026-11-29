# From Catalan Paths to Generalized Lattice-Path Enumeration

**Author:** Yifan Li  
**Affiliation:** University of Pennsylvania (Fall 2026)  
**Status:** Research manuscript (2026; not peer-reviewed)

**[Read the full manuscript (PDF)](./From_Catalan_Paths_to_Generalized_Lattice_Path_Enumeration%20%2812%29.pdf)**

## Overview

This manuscript studies the enumeration of lattice paths subject to ordering constraints, starting from the classical Catalan numbers. It was motivated by Problem A3 of the 2024 William Lowell Putnam Mathematical Competition and the connection between lattice paths and standard Young tableaux.

The paper develops two directions of generalization: increasing the dimension of the lattice and changing the endpoint of the path. It then combines these ideas in several three-dimensional normalized-ordering problems.

## Main topics

### 1. Classical Catalan paths

We begin with paths from \((0,0)\) to \((n,n)\) that remain on or below the diagonal. The familiar count is

$$
C_n=\frac{1}{n+1}\binom{2n}{n}.
$$

The manuscript reviews the reflection principle and the first-return recurrence with generating functions.

### 2. Higher-dimensional paths and Young tableaux

For paths from \((0,\ldots,0)\) to \((n,\ldots,n)\) satisfying \(x_1\geq\cdots\geq x_d\), the path–tableau correspondence and the hook-length formula give

$$
A_d(n)=(dn)!\frac{\prod_{j=0}^{d-1}j!}{\prod_{j=0}^{d-1}(n+j)!}.
$$

This recovers the Catalan numbers when \(d=2\) and the rectangular tableau count related to Putnam A3 when \(d=3\). The paper also discusses arbitrary endpoints under the standard ordering constraint.

### 3. Two-dimensional paths with arbitrary endpoints

For paths from \((0,0)\) to \((m,n)\) that remain below the line \(y=(n/m)x\), the coprime case has the classical count

$$
A(m,n)=\frac{1}{m+n}\binom{m+n}{m}
\qquad\text{if }\gcd(m,n)=1.
$$

For general \(m,n\), the manuscript presents a derivation using cyclic shifts, double counting, primitive path decompositions, and generating functions. These results are related to classical rational lattice-path enumeration.

### 4. Normalized ordering in three dimensions

The manuscript further considers constraints of the form

$$
\frac{x_1}{n_1}\geq\frac{x_2}{n_2}\geq\cdots\geq\frac{x_d}{n_d}.
$$

It investigates reversal symmetry and derives explicit formulas for selected three-dimensional families, including \(A(m,2,n)\) and \(A(2,m,n)\), using combinatorial counting, inclusion–exclusion, and determinants. General normalized-ordering problems in higher dimensions remain open directions for investigation.

## Methods

- Lattice-path bijections and the reflection principle
- Standard Young tableaux and the hook-length formula
- Cyclic shifts, double counting, and primitive decompositions
- Generating functions, inclusion–exclusion, and determinant formulas

## Manuscript and references

The [PDF](./From_Catalan_Paths_to_Generalized_Lattice_Path_Enumeration%20%2812%29.pdf) contains the complete statements, proofs, figures, references, and acknowledgments. Some results discussed are classical; the manuscript distinguishes these from its extensions and special-case calculations.
