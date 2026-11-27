---
title: What is Nanoworks?
date: 2026-11-27 16:50:00 +0300
author: Sefer Bora Lisesivdin
description: "An introduction to Nanoworks: what it does, how it fits into materials simulation workflows, and why I chose a command-line approach."
excerpt: "An introduction to Nanoworks: what it does, how it fits into materials simulation workflows, and why I chose a command-line approach."
tags: [nanoworks, dft, md, ml, python]
---

A materials calculation rarely ends with a single run. Starting from a crystal structure, we may need to relax the geometry, examine the electronic states, and prepare figures for interpretation. Each step depends on choices and files carried over from the previous one.

Much of the work between these stages is routine: preparing inputs, passing results to the next calculation, extracting numerical data, and plotting it. Those tasks still need to be handled carefully, even when the scientific question changes only slightly.

**Nanoworks reduces the input preparation, workflow scripting, and post-processing needed to carry out supported materials calculations.** A structure file and a compact parameter file describe the requested work. Nanoworks translates those settings into the selected engine’s inputs, coordinates the calculation stages, and prepares numerical results and figures.

That is the practical reason I develop it: to spend less effort rebuilding the machinery around a calculation and more time examining the material.

## Where Nanoworks fits

Nanoworks is an open-source command-line toolkit for density functional theory (DFT), molecular dynamics, and calculations using machine-learning interatomic potentials.

For electronic-structure calculations, Nanoworks uses GPAW, with Quantum ESPRESSO support available in the latest development version. **Quantum ESPRESSO support is not yet included in the stable release.** These programs perform the underlying calculations. Nanoworks manages supported workflows around them, including preparing inputs and connecting calculation stages.

Its value becomes clearer when considering a sequence of related calculations. A researcher studying several atomic configurations can reuse the workflow and adjust the structure and relevant parameters. The routine handling of inputs and outputs follows the same pattern, making the calculations easier to organise and compare.

The project grew out of **gpaw-tools**, which began with ASE and GPAW. Its scope gradually expanded to include other engines and methods. The Nanoworks name accompanies that broader scope, while the central motivation remains practical: make a calculation easier to set up, follow, and revisit.

## A calculation in practice

The basic interaction starts with two files: a structure and a set of calculation parameters.

For example, the following short `input.py` requests several calculations together using the Quantum ESPRESSO support in the latest development version:

```python
Engine = 'QE'
XC_calc = 'PBE'

Geo_optim = True
Ground_calc = True
DOS_calc = True
Band_calc = True
Density_calc = True
```

These lines request geometry optimisation, an electronic ground-state calculation, the density of states, the band structure, and electron-density output. The requests share one parameter file; Nanoworks prepares the engine inputs needed for the individual stages.

With the required software and pseudopotentials installed, the workflow can be started with:

```python
dftsolve -i input.py -g silicon.cif
```

Here, `silicon.cif` describes the atomic structure and simulation cell. The calculation engine, functional, and requested tasks are specified in `input.py`.

This is the convenience I want the example to convey: a researcher can describe a sequence of calculations in a few lines and run it with one command. The routine connections between stages are handled by Nanoworks.

Numerical settings omitted from this short example use Nanoworks defaults. For quantitative work, the plane-wave cutoff, k-point sampling, and convergence tolerances still need to be checked for the chosen system. A compact input makes the workflow easier to express; the physical model and numerical accuracy remain scientific decisions.

## Why a command-line tool?

I have deliberately kept the command line at the centre of Nanoworks.

In research, a calculation often needs to be repeated with a small change: a denser k-point mesh, a different atomic configuration, or another value of strain. Text-based inputs make these changes visible. They can be compared, kept under version control, and included with the files accompanying a publication.

A command-line interface also fits naturally into shell scripts and computing-cluster workflows. The same basic way of requesting a calculation remains useful as the work grows from one structure to a series of related systems.

I value being able to open a parameter file and see what was requested. A figure is much more useful when I can trace it back to the structure, settings, and calculation that produced it.

## More than electronic structure

DFT is an important part of Nanoworks, but its scope also includes molecular dynamics through `mdsolve` and calculations with machine-learning potentials through `mlsolve`.

These methods address different questions and have different assumptions. A molecular-dynamics trajectory, a DFT band structure, and a relaxation using a machine-learning potential each require their own checks. Bringing them into the same toolkit provides a familiar way to organise the work while retaining those distinctions.

For me, this is the useful direction for Nanoworks: reusable calculation workflows, explicit inputs, and results that can be examined and revisited as the scientific questions develop.

If you would like to try it, the [documentation](https://nanoworks.readthedocs.io/) contains installation instructions and worked examples. When following an example, check whether you are reading the stable documentation or the latest development documentation. The [source repository](https://github.com/sblisesivdin/nanoworks) provides the code and a place to discuss problems or suggest improvements.
