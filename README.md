# Awesome Browser Bioinformatics [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of free tools for protein structures, docking and sequences that run in a web browser or as a web service, with nothing to install.

Every entry can be used for free from a browser. Where a tool needs an account or limits free use, the description says so.

## Contents

- [Structure Viewers](#structure-viewers)
- [Structure Prediction](#structure-prediction)
- [Structure Search and Comparison](#structure-search-and-comparison)
- [Structure Analysis and Validation](#structure-analysis-and-validation)
- [Docking and Ligands](#docking-and-ligands)
- [Sequence Analysis](#sequence-analysis)
- [Format Conversion and Preparation](#format-conversion-and-preparation)
- [Databases](#databases)
- [Multi-Tool Platforms](#multi-tool-platforms)

## Structure Viewers

- [3Dmol.js](https://3dmol.csb.pitt.edu) - JavaScript library and URL-driven viewer that renders molecules with WebGL.
- [iCn3D](https://www.ncbi.nlm.nih.gov/Structure/icn3d) - NCBI web viewer that shows structures alongside sequence and annotation tracks.
- [Mol* Viewer](https://molstar.org/viewer) - Viewer used by RCSB PDB and PDBe for large structures, density maps and trajectories.
- [MolView](https://molview.org) - Web app that loads compounds from PubChem and proteins from RCSB PDB into an interactive 3D view, with some features in a paid tier.
- [NGL Viewer](https://nglviewer.org/ngl) - WebGL viewer for proteins, nucleic acids and trajectories that also works as an embeddable library.

## Structure Prediction

- [AlphaFold Server](https://alphafoldserver.com) - AlphaFold 3 predictions of proteins with DNA, RNA, ligands and ions, free for non-commercial use with a Google account and a daily job limit.
- [ColabFold](https://github.com/sokrypton/ColabFold) - Google Colab notebooks that run AlphaFold2 with MMseqs2 alignments on a free cloud GPU.
- [Phyre2.2](https://www.sbg.bio.ic.ac.uk/phyre2) - Template-based structure prediction server, free including commercial use.
- [SWISS-MODEL](https://swissmodel.expasy.org) - Homology modelling server with automated template search and model quality estimates.

## Structure Search and Comparison

- [DALI](http://ekhidna2.biocenter.helsinki.fi/dali) - Compares a structure against the PDB and other collections by distance-matrix alignment.
- [Foldseek Search](https://search.foldseek.com) - Fast structure search against the PDB, AlphaFold DB and other collections, with multimer and interface modes.
- [RCSB Pairwise Structure Alignment](https://www.rcsb.org/alignment) - Superposes two or more structures with several alignment algorithms and shows the result in Mol*.
- [US-align](https://zhanggroup.org/US-align) - TM-score based alignment of protein, RNA and DNA monomers, oligomers and complexes.

## Structure Analysis and Validation

- [ConSurf](https://consurf.tau.ac.il) - Maps evolutionary conservation from a multiple sequence alignment onto a structure.
- [MolProbity](http://molprobity.biochem.duke.edu) - All-atom contact and geometry validation of macromolecular models.
- [PDBePISA](https://www.ebi.ac.uk/pdbe/pisa) - Analyses interfaces in crystal structures and predicts likely biological assemblies.
- [PLIP](https://plip-tool.biotec.tu-dresden.de/plip-web/plip/index) - Profiles non-covalent protein-ligand, protein-protein and nucleic acid-ligand interactions, free including commercial use.

## Docking and Ligands

- [HADDOCK 2.4](https://wenmr.science.uu.nl/haddock2.4) - Data-driven docking of proteins, peptides and nucleic acids, free for non-profit users after registration.
- [HDOCK](http://hdock.phys.hust.edu.cn) - Protein-protein and protein-nucleic acid docking that combines template search with free docking.
- [Ketcher](https://lifescience.opensource.epam.com/KetcherDemoSA/index.html) - Open-source chemical structure editor that draws molecules and exports SMILES, MOL and other formats.
- [MolModa](https://durrantlab.pitt.edu/molmoda) - Browser-based drug discovery suite that prepares molecules and runs AutoDock Vina on your own computer, without login.
- [ProteinsPlus](https://proteins.plus) - Portal for structure-based modelling tools such as DoGSiteScorer pocket detection and PoseView interaction diagrams.
- [SwissADME](http://www.swissadme.ch) - Computes physicochemical properties, pharmacokinetics and drug-likeness of small molecules.
- [SwissDock](https://www.swissdock.ch) - Docks small molecules into a protein with Attracting Cavities or AutoDock Vina.

## Sequence Analysis

- [Clustal Omega](https://www.ebi.ac.uk/jdispatcher/msa/clustalo) - Multiple sequence alignment on the EMBL-EBI Job Dispatcher.
- [Expasy ProtParam](https://web.expasy.org/protparam) - Computes molecular weight, pI, extinction coefficient, instability index and GRAVY from a sequence.
- [Expasy Translate](https://web.expasy.org/translate) - Translates DNA or RNA into protein in all six reading frames.
- [InterPro](https://www.ebi.ac.uk/interpro) - Classifies proteins into families and predicts domains and sites, with sequence search by InterProScan.
- [NCBI BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi) - Finds similar nucleotide and protein sequences in NCBI databases.
- [Sequence Manipulation Suite](https://www.bioinformatics.org/sms2) - Collection of JavaScript programs for common sequence tasks that run entirely in the browser.

## Format Conversion and Preparation

- [FastaToPDB](https://fastatopdb.com) - Returns a 3D structure for a FASTA sequence and offers converters and analysis tools such as contact maps and docking preparation, without an account.
- [pdb-tools](https://wenmr.science.uu.nl/pdbtools) - Web interface for chaining small scripts that edit, clean and convert PDB files.
- [PDB2PQR](https://server.poissonboltzmann.org/pdb2pqr) - Adds hydrogens, assigns protonation states and charges, and prepares input for APBS electrostatics.

## Databases

- [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk) - More than 200 million predicted structures with per-residue confidence, viewable in the browser.
- [ModelArchive](https://www.modelarchive.org) - Repository of deposited computational models with stable accession codes.
- [PDBe](https://www.ebi.ac.uk/pdbe) - European archive of experimental structures with entry pages, validation reports and Mol* views.
- [RCSB PDB](https://www.rcsb.org) - US archive of experimental structures with search, Mol* viewing and alignment tools.
- [UniProt](https://www.uniprot.org) - Protein sequence and function knowledgebase with links to experimental and predicted structures.

## Multi-Tool Platforms

- [FastaToPDB](https://fastatopdb.com/tools) - Free set of structure prediction, docking preparation, format conversion and structure analysis tools that runs without an account or credits.
- [Galaxy](https://usegalaxy.org) - Public web platform for building and running analysis workflows from thousands of tools, with most features behind a free account.
- [ProteinIQ](https://proteiniq.io) - Freemium platform with hundreds of folding, docking and design tools that requires an account and gives monthly free credits.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first.

## Footnotes

The maintainer of this list also runs FastaToPDB. Its entries are held to the same rules as every other entry.
