---
schema_version: "1.0.0"
id: "mpkb:document:doc-009"
type: reference
title: "Molecular Programming Software Tools"
description: "Catalogs molecular modeling, simulation, design, visualization, and synthetic-biology software tools."
topics: ["software-tools"]
keywords: []
status: published
relationships: []
sources:
  - id: "source:software-oxdna"
    url: "https://github.com/lorenzo-rovigatti/oxDNA"
    title: "oxDNA simulation and analysis framework"
    accessed: 2026-12-02
  - id: "source:software-pyfurnace"
    url: "https://github.com/Biophysical-Engineering-Group/pyFuRNAce"
    title: "pyFuRNAce RNA nanostructure design package"
    accessed: 2026-12-02
  - id: "source:software-scadnano"
    url: "https://github.com/UC-Davis-molecular-computing/scadnano"
    title: "scadnano DNA nanostructure design application"
    accessed: 2026-12-02
  - id: "source:software-cadnano"
    url: "https://cadnano.org/"
    title: "cadnano DNA origami design software"
    accessed: 2026-12-02
  - id: "source:software-multistrand"
    url: "https://github.com/DNA-and-Natural-Algorithms-Group/multistrand"
    title: "Multistrand nucleic acid kinetic simulator"
    accessed: 2026-12-02
  - id: "source:software-dna-natural-algorithms-group"
    url: "https://github.com/DNA-and-Natural-Algorithms-Group"
    title: "DNA and Natural Algorithms Group software repositories"
    accessed: 2026-12-02
  - id: "source:software-nupack-github"
    url: "https://github.com/rwollman/NUPACK"
    title: "NUPACK source repository"
    accessed: 2026-12-02
---

# Molecular Programming Software Tools {#mpkb:section:sec-0031}

## Molecular Modeling and Simulation {#mpkb:section:sec-0032}
- **[GROMACS](http://www.gromacs.org)** - Molecular dynamics package primarily designed for simulations of proteins, lipids, and nucleic acids.
- **[NAMD](https://www.ks.uiuc.edu/Research/namd/)** - High-performance molecular dynamics program designed for large biomolecular systems.
- **[LAMMPS](https://lammps.sandia.gov)** - Molecular dynamics software for simulating atoms or molecules, with a focus on materials science.
- **[AMBER](https://ambermd.org)** - Software package for molecular dynamics of biomolecules, commonly used for proteins and nucleic acids.
- **[CHARMM](https://www.charmm.org)** - Chemistry at HARvard Macromolecular Mechanics for molecular dynamics simulations.
- **[oxDNA](https://github.com/lorenzo-rovigatti/oxDNA)** - Extensible coarse-grained simulation and analysis framework for DNA, RNA, and hybrid DNA/RNA systems, with Python bindings and analysis tools.

## Quantum Chemistry and Electronic Structure {#mpkb:section:sec-0033}
- **[Gaussian](https://gaussian.com)** - Software for computational chemistry and quantum mechanical calculations.
- **[ORCA](https://orcaforum.kofo.mpg.de)** - Electronic structure package with a focus on ab initio quantum chemistry calculations.
- **[Q-Chem](https://www.q-chem.com)** - Comprehensive quantum chemistry package for electronic structure calculations.
- **[GAMESS](https://www.msg.chem.iastate.edu/gamess/)** - General Atomic and Molecular Electronic Structure System for ab initio quantum chemistry.

## DNA and RNA Nanotechnology {#mpkb:section:sec-0034}
- **[NUPACK](https://github.com/rwollman/NUPACK)** - Software suite for analyzing and designing nucleic acid structures, devices, and systems; the [NUPACK web app](https://www.nupack.org) is also available.
- **[PyFuRNAce](https://github.com/Biophysical-Engineering-Group/pyFuRNAce)** - Python package with a graphical interface and scripting API for motif-based RNA nanostructure and RNA origami design.
- **[scadnano](https://github.com/UC-Davis-molecular-computing/scadnano)** - Browser-based, scriptable tool for designing synthetic DNA structures, including DNA origami.
- **[cadnano](https://cadnano.org/)** - Visual 2D/3D design software for three-dimensional DNA origami nanostructures.
- **[ViennaRNA](https://www.tbi.univie.ac.at/RNA/)** - RNA secondary structure prediction and comparison tools based on dynamic programming.
- **[Mfold](http://unafold.rna.albany.edu)** - Software for RNA and DNA secondary structure prediction.
- **[Unafold](http://unafold.rna.albany.edu/)** - Software for nucleic acid folding, hybridization prediction, and melting temperature calculations.
- **[Nanobase](https://nanobase.org)** - Public repository for sharing and reusing computational and experimental DNA/RNA and protein nanostructure designs.

## DNA Strand Displacement {#mpkb:section:sec-0035}
- **[Dsd](https://www.stanford.edu/group/biomolecular_eng/cgi-bin/dsd/)** - DNA strand displacement modeling and analysis tool for designing and analyzing DNA strand displacement reactions.
- **[Visual DSD](https://www.microsoft.com/en-us/research/project/visual-dsd/)** - Microsoft’s visual design tool for DNA strand displacement systems, supporting the design and simulation of DNA-based computational circuits.
- **[Peppercorn](https://bioinformatics.unl.edu/peppercorn/)** - Tool for analyzing DNA strand displacement reactions through thermodynamic analysis and reaction pathways.
- **[Multistrand](https://github.com/DNA-and-Natural-Algorithms-Group/multistrand)** - Simulator for the kinetics of multiple interacting nucleic-acid strands, with a Python API.

For additional tools related to DNA computing and molecular programming, see the [DNA and Natural
Algorithms Group repositories](https://github.com/DNA-and-Natural-Algorithms-Group).

## Molecular Design and Synthetic Biology {#mpkb:section:sec-0036}
- **[Cello](https://nib.si.edu/cello/)** - Genetic circuit design tool that converts high-level logic to DNA sequences.
- **[GENE Designer](https://www.genedesigner.org)** - Tool for designing synthetic DNA sequences with complex regulatory structures.
- **[Benchling](https://www.benchling.com)** - Cloud-based platform for DNA sequence analysis, CRISPR design, and other molecular biology applications.

## Protein Design {#mpkb:section:sec-0037}
- **[Rosetta](https://www.rosettacommons.org)** - Suite for protein structure prediction, design, and protein-ligand docking.
- **[FoldX](https://foldxsuite.crg.eu)** - Tool for protein design and stability analysis, assessing the impact of mutations on protein structure.
- **[Phenix](https://phenix-online.org)** - Comprehensive software suite for macromolecular structure determination through X-ray crystallography and cryo-EM.

## Visualization {#mpkb:section:sec-0038}
- **[PyMOL](https://pymol.org)** - Molecular visualization system used for 3D rendering of small molecules and biological macromolecules.
- **[Chimera](https://www.cgl.ucsf.edu/chimera/)** - Visualization and analysis software for interactive molecular modeling.
- **[VMD (Visual Molecular Dynamics)](https://www.ks.uiuc.edu/Research/vmd/)** - Tool for displaying and analyzing molecular dynamics simulations and molecular structures.

## DNA/Protein Structure Analysis {#mpkb:section:sec-0039}
- **[BLAST](https://blast.ncbi.nlm.nih.gov)** - Basic Local Alignment Search Tool for comparing biological sequences.
- **[Clustal Omega](https://www.ebi.ac.uk/Tools/msa/clustalo/)** - Tool for multiple sequence alignment of DNA, RNA, or protein sequences.
- **[HMMER](https://hmmer.org)** - Software for searching sequence databases with protein or nucleotide sequence profiles.

## Synthetic Biology and Metabolic Pathway Engineering {#mpkb:section:sec-0040}
- **[COBRA Toolbox](https://opencobra.github.io/cobratoolbox/)** - MATLAB-based toolbox for constraint-based analysis of genome-scale models in systems biology.
- **[SynBioCAD](https://www.synbiocad.org)** - Computer-aided design tool for synthetic biology workflows, including metabolic pathway design.
- **[OptFlux](http://www.optflux.org)** - Software for metabolic engineering simulation and optimization based on stoichiometric models.
