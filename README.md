# Awesome Browser Bioinformatics [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of free tools for protein structures, docking and sequences that run in a web browser or as a web service, with nothing to install.

Most bioinformatics lists mix desktop programs, libraries and papers. This one keeps only tools you can open in a browser and use at no cost, so a student, a teacher or a lab without a cluster can start right away.

A tool is listed when it runs in a browser or as a web service, can be used for free, and worked when it was last checked. Marks after a name show what to expect:

- 🔓 Source code is published under an open license.
- 👤 A free account or registration is needed.
- 🎓 Free use is limited to academic or non-commercial users.
- 💳 The free tier has usage limits, and paid plans exist.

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

- [3Dmol.js](https://3dmol.csb.pitt.edu) 🔓 - JavaScript library and URL-driven viewer that renders molecules with WebGL.
- [iCn3D](https://www.ncbi.nlm.nih.gov/Structure/icn3d) 🔓 - NCBI web viewer that shows structures alongside sequence and annotation tracks.
- [JSmol](https://jmol.sourceforge.net/demo) 🔓 - JavaScript version of Jmol that displays and scripts molecular structures in a web page without plugins.
- [Mol* Viewer](https://molstar.org/viewer) 🔓 - Viewer used by RCSB PDB and PDBe for large structures, density maps and trajectories.
- [MolView](https://molview.org) 💳 - Web app that loads compounds from PubChem and proteins from RCSB PDB into an interactive 3D view.
- [NGL Viewer](https://nglviewer.org/ngl) 🔓 - WebGL viewer for proteins, nucleic acids and trajectories that also works as an embeddable library.
- [Proteopedia](https://proteopedia.org) - Collaborative wiki about proteins and other biomolecules with interactive 3D scenes on each page.

## Structure Prediction

- [AlphaFold Server](https://alphafoldserver.com) 👤 🎓 - AlphaFold 3 predictions of proteins with DNA, RNA, ligands and ions, with a daily job limit.
- [ColabFold](https://github.com/sokrypton/ColabFold) 🔓 - Google Colab notebooks that run AlphaFold2 with MMseqs2 alignments on a free cloud GPU.
- [HHpred](https://toolkit.tuebingen.mpg.de/tools/hhpred) 🔓 - Finds remote homologs and templates by comparing profile hidden Markov models against structure and domain databases.
- [I-TASSER](https://zhanggroup.org/I-TASSER) 👤 🎓 - Predicts structure and function from sequence by threading templates and iterative fragment assembly.
- [Phyre2.2](https://www.sbg.bio.ic.ac.uk/phyre2) - Template-based structure prediction server, free including commercial use.
- [Robetta](https://robetta.bakerlab.org) 👤 🎓 - Structure prediction with RoseTTAFold and comparative modelling, with optional custom templates and constraints.
- [SWISS-MODEL](https://swissmodel.expasy.org) - Homology modelling server with automated template search and model quality estimates.
- [trRosetta](https://yanglab.qd.sdu.edu.cn/trRosetta) - Predicts structure from a sequence or alignment with network-predicted distances and orientations, including a single-sequence mode.

## Structure Search and Comparison

- [DALI](http://ekhidna2.biocenter.helsinki.fi/dali) - Compares a structure against the PDB and other collections by distance-matrix alignment.
- [FATCAT 2.0](https://fatcat.godziklab.org) 🔓 - Flexible structure alignment that allows hinge twists, for pairwise comparison and database searches.
- [Foldseek Search](https://search.foldseek.com) 🔓 - Fast structure search against the PDB, AlphaFold DB and other collections, with multimer and interface modes.
- [PDBeFold](https://www.ebi.ac.uk/msd-srv/ssm) - Finds structural neighbours in the PDB by secondary-structure matching and 3D alignment.
- [RCSB Pairwise Structure Alignment](https://www.rcsb.org/alignment) - Superposes two or more structures with several alignment algorithms and shows the result in Mol*.
- [US-align](https://zhanggroup.org/US-align) 🔓 - TM-score based alignment of protein, RNA and DNA monomers, oligomers and complexes.

## Structure Analysis and Validation

- [CASTpFold](https://cfold.bme.uic.edu/castpfold) - Detects and measures pockets and cavities on PDB entries, AlphaFold models and uploaded structures.
- [ConSurf](https://consurf.tau.ac.il) 🎓 - Maps evolutionary conservation from a multiple sequence alignment onto a structure.
- [DynaMut2](https://biosig.lab.uq.edu.au/dynamut2) - Predicts how single and multiple point mutations change protein stability and flexibility.
- [MolProbity](http://molprobity.biochem.duke.edu) - All-atom contact and geometry validation of macromolecular models.
- [PDBePISA](https://www.ebi.ac.uk/pdbe/pisa) - Analyses interfaces in crystal structures and predicts likely biological assemblies.
- [PLIP](https://plip-tool.biotec.tu-dresden.de/plip-web/plip/index) 🔓 - Profiles non-covalent protein-ligand, protein-protein and nucleic acid-ligand interactions, free including commercial use.
- [PRODIGY](https://wenmr.science.uu.nl/prodigy) 🔓 👤 - Predicts binding affinity and dissociation constant of protein-protein complexes from interface contacts.
- [QMEAN](https://swissmodel.expasy.org/qmean) - Estimates global and per-residue quality of protein models with statistical potentials and homology-derived restraints.
- [SAVES v6.1](https://saves.mbi.ucla.edu) - Runs PROCHECK, ERRAT, VERIFY 3D, PROVE and WHATCHECK on an uploaded model.

## Docking and Ligands

- [ADMETlab 3.0](https://admetlab3.scbdd.com) - Predicts ADMET, physicochemical and medicinal chemistry properties for single molecules or batches.
- [ClusPro](https://cluspro.bu.edu) 🎓 - Rigid-body protein-protein docking that clusters low-energy poses into ranked models.
- [HADDOCK 2.4](https://wenmr.science.uu.nl/haddock2.4) 👤 🎓 - Data-driven docking of proteins, peptides and nucleic acids.
- [HDOCK](http://hdock.phys.hust.edu.cn) - Protein-protein and protein-nucleic acid docking that combines template search with free docking.
- [HPEPDOCK](http://huanglab.phys.hust.edu.cn/hpepdock) - Blind protein-peptide docking that samples peptide conformations and binding sites.
- [Ketcher](https://lifescience.opensource.epam.com/KetcherDemoSA/index.html) 🔓 - Chemical structure editor that draws molecules and exports SMILES, MOL and other formats.
- [MolModa](https://durrantlab.pitt.edu/molmoda) 🔓 - Browser-based drug discovery suite that prepares molecules and runs AutoDock Vina on your own computer, without login.
- [pkCSM](https://biosig.lab.uq.edu.au/pkcsm) 🎓 - Predicts pharmacokinetic and toxicity properties of small molecules from graph-based signatures.
- [ProteinsPlus](https://proteins.plus) - Portal for structure-based modelling tools such as DoGSiteScorer pocket detection and PoseView interaction diagrams.
- [SwissADME](http://www.swissadme.ch) - Computes physicochemical properties, pharmacokinetics and drug-likeness of small molecules.
- [SwissDock](https://www.swissdock.ch) - Docks small molecules into a protein with Attracting Cavities or AutoDock Vina.
- [SwissTargetPrediction](http://www.swisstargetprediction.ch) - Predicts likely protein targets of a small molecule by similarity to known active compounds.

## Sequence Analysis

- [Clustal Omega](https://www.ebi.ac.uk/jdispatcher/msa/clustalo) 🔓 - Multiple sequence alignment on the EMBL-EBI Job Dispatcher.
- [DeepTMHMM](https://services.healthtech.dtu.dk/services/DeepTMHMM-1.0) - Predicts the transmembrane topology of alpha-helical and beta-barrel membrane proteins.
- [EMBOSS Needle](https://www.ebi.ac.uk/jdispatcher/psa/emboss_needle) 🔓 - Optimal global pairwise alignment of two protein or nucleotide sequences.
- [Expasy ProtParam](https://web.expasy.org/protparam) - Computes molecular weight, pI, extinction coefficient, instability index and GRAVY from a sequence.
- [Expasy Translate](https://web.expasy.org/translate) - Translates DNA or RNA into protein in all six reading frames.
- [IGV-Web](https://igv.org/app) 🔓 - Genome browser for alignments, variants and annotation tracks from local or remote files.
- [InterPro](https://www.ebi.ac.uk/interpro) 🔓 - Classifies proteins into families, including Pfam, and predicts domains and sites, with sequence search by InterProScan.
- [IUPred3](https://iupred3.elte.hu) - Predicts intrinsically disordered regions and disordered binding regions from an amino acid sequence.
- [MUSCLE](https://www.ebi.ac.uk/jdispatcher/msa/muscle) - Multiple sequence alignment by progressive alignment and iterative refinement on the EMBL-EBI Job Dispatcher.
- [NCBI BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi) 🔓 - Finds similar nucleotide and protein sequences in NCBI databases.
- [NetSurfP-3.0](https://services.healthtech.dtu.dk/services/NetSurfP-3.0) - Predicts secondary structure, solvent accessibility, disorder and backbone angles for each residue.
- [ScanProsite](https://prosite.expasy.org/scanprosite) - Scans sequences for PROSITE motifs and domain profiles, or searches databases for a pattern.
- [Sequence Manipulation Suite](https://www.bioinformatics.org/sms2) - Collection of JavaScript programs for common sequence tasks that run entirely in the browser.
- [SignalP 6.0](https://services.healthtech.dtu.dk/services/SignalP-6.0) - Predicts signal peptides, their type and cleavage sites in archaeal, bacterial and eukaryotic proteins.

## Format Conversion and Preparation

- [CHARMM-GUI](https://www.charmm-gui.org) 👤 🎓 - Builds solvated and membrane systems and writes input files for CHARMM, GROMACS, AMBER, NAMD and OpenMM.
- [EMBOSS Seqret](https://www.ebi.ac.uk/jdispatcher/sfc/emboss_seqret) 🔓 - Converts sequences between formats such as FASTA, GenBank, EMBL and Clustal.
- [FastaToPDB](https://fastatopdb.com) - Returns a 3D structure for a FASTA sequence and offers converters and analysis tools such as contact maps and docking preparation, without an account.
- [pdb-tools](https://wenmr.science.uu.nl/pdbtools) 🔓 - Web interface for chaining small scripts that edit, clean and convert PDB files.
- [PDB2PQR](https://server.poissonboltzmann.org/pdb2pqr) 🔓 - Adds hydrogens, assigns protonation states and charges, and prepares input for APBS electrostatics.

## Databases

- [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk) - More than 200 million predicted structures with per-residue confidence, viewable in the browser.
- [BioLiP2](https://zhanggroup.org/BioLiP) - Weekly updated collection of biologically relevant ligand-protein interactions from the PDB, with binding sites and affinities.
- [CATH](https://www.cathdb.info) - Classifies protein domains into class, architecture, topology and homologous superfamily.
- [ChEMBL](https://www.ebi.ac.uk/chembl) - Curated bioactive drug-like molecules with measured activities against their targets.
- [ModelArchive](https://www.modelarchive.org) - Repository of deposited computational models with stable accession codes.
- [PDB-REDO](https://pdb-redo.eu) - Re-refined and rebuilt versions of PDB crystal structures with validation reports.
- [PDBe](https://www.ebi.ac.uk/pdbe) - European archive of experimental structures with entry pages, validation reports and Mol* views.
- [PDBe-KB](https://www.ebi.ac.uk/pdbe/pdbe-kb) - Structural, functional and ligand annotations gathered per UniProt protein across all its PDB entries.
- [PubChem](https://pubchem.ncbi.nlm.nih.gov) - NIH collection of chemical compounds and bioassay results with structures, properties and identifiers.
- [RCSB PDB](https://www.rcsb.org) - US archive of experimental structures with search, Mol* viewing and alignment tools.
- [SAbDab](https://sabdab.opig.stats.ox.ac.uk) - Annotated antibody and nanobody structures from the PDB, with chain pairing, CDRs and antigens.
- [UniProt](https://www.uniprot.org) - Protein sequence and function knowledgebase with links to experimental and predicted structures.

## Multi-Tool Platforms

- [biowasm](https://biowasm.com) 🔓 - WebAssembly builds of samtools, fastp, seqtk, minimap2 and over 100 other genomics tools that run on your own computer, each with a runnable example.
- [FastaToPDB](https://fastatopdb.com/tools) - Free set of structure prediction, docking preparation, format conversion and structure analysis tools that runs without an account or credits.
- [Galaxy](https://usegalaxy.org) 🔓 👤 - Public web platform for building and running analysis workflows from thousands of tools.
- [MPI Bioinformatics Toolkit](https://toolkit.tuebingen.mpg.de) 🔓 - Sequence search, alignment, structure prediction and classification services, including HHblits, HMMER and CLANS.
- [ProteinIQ](https://proteiniq.io) 👤 💳 - Hundreds of folding, docking and design tools with monthly free credits.
- [sandbox.bio](https://sandbox.bio) 🔓 - Interactive tutorials with a command-line terminal that runs samtools, bedtools and other tools inside the browser.
- [Tamarind Bio](https://app.tamarind.bio) 👤 💳 - No-code platform for protein folding, design, docking and molecular dynamics models, with a monthly free job quota.

## Contributing

Contributions are welcome. Suggest a tool with the issue form, or read the [contribution guidelines](contributing.md) and open a pull request.

## Footnotes

Entries were last checked in December 2026. The maintainer of this list also runs FastaToPDB. Its entries are held to the same rules as every other entry.
