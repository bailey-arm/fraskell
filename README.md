# fraskell

A Haskell library and collection of tools for generating, visualising, and studying fractals.

## Overview

`fraskell` explores the geometry of self-similar structures through the lens of functional programming. Haskell's laziness and strong type system make it a natural fit for the recursive, infinite nature of fractals — iterated function systems, escape-time algorithms, and L-systems all map cleanly onto purely functional abstractions.

## Features

- **Escape-time fractals** — Mandelbrot set, Julia sets, Burning Ship, and generalisations to higher-degree polynomials and transcendental maps
- **Iterated Function Systems (IFS)** — Barnsley fern, Sierpiński triangle, and arbitrary affine IFS with the chaos game
- **L-systems** — String rewriting with turtle-graphics rendering
- **Newton fractals** — Basin-of-attraction colouring for complex polynomial root-finding
- **Rendering pipeline** — Output to PNG/SVG; configurable resolution, colour maps, and supersampling
- **Analysis tools** — Hausdorff dimension estimation, parameter-space exploration, bifurcation diagrams

## Getting Started

### Prerequisites

- GHC ≥ 9.2
- [Cabal](https://www.haskell.org/cabal/) ≥ 3.6 or [Stack](https://docs.haskellstack.org/)

### Build

```bash
# Cabal
cabal build

# Stack
stack build
