**Multiple Sequence Alignment (MSA)**
Multiple Sequence Alignment (MSA) is a computational method used to align three or more biological sequences (DNA, RNA, or proteins) to identify regions of similarity that may indicate functional, structural, or evolutionary relationships.

Purpose: Detect conserved motifs, infer phylogenetic relationships, and predict protein structure/function.

Input: Typically FASTA-formatted sequences.

Output: Aligned sequences with gaps introduced to maximize similarity across all sequences.

Applications:

* Identifying conserved domains in proteins

* Studying evolutionary divergence

* Supporting GWAS and SNP interpretation

* Building phylogenetic trees

# **How MSA Works**
Pairwise Alignment: Each sequence is compared to others to calculate similarity scores.

Guide Tree Construction: A phylogenetic-like tree is built to determine alignment order.

Progressive Alignment: Sequences are aligned step by step following the guide tree.

Refinement: Iterative adjustments improve alignment quality.

# In this MSA project, we analyzed the hemoglobin gene to study its evolutionary patterns across mammals.

# Hemoglobin Gene in Mammals
Structure and Function
* Hemoglobin composition: Mammalian hemoglobin is a tetramer made of two α‑globin and two β‑globin subunits
* Gene clusters: These subunits are encoded by separate gene clusters:
1. α‑globin cluster (on chromosome 16 in humans).
2. β‑globin cluster (on chromosome 11 in humans).
Role: Hemoglobin binds oxygen in the lungs and releases it in tissues, fueling metabolism.

****Evolutionary Adaptation:
1. Embryonic vs. adult hemoglobin:
* Embryos and fetuses rely on hemoglobin with higher oxygen affinity, ensuring efficient oxygen transfer from maternal blood.
* Adults express hemoglobin optimized for oxygen delivery to tissues.

2. Gene duplication events: Multiple globin genes arose through duplication and divergence, forming families that are expressed at different developmental stages. 
3. Regulation: Evolutionarily conserved mechanisms control the switching of globin gene expression (embryonic → fetal → adult)

### Retrieval of Hemoglobin Gene Sequences from NCBI:

Hemoglobin gene sequences from representative mammalian species were retrieved from the National Center for Biotechnology Information (NCBI) database. The following procedure was employed:

* Database Access The UniProt homepage was accessed, and the UniProtKB database was selected for curated protein sequence information.

* Search Strategy The search term “hemoglobin subunit beta [species name]” was entered into the UniProt search bar. For each mammalian species of interest, the query was refined by specifying the organism name (e.g., Homo sapiens, Mus musculus, Bos taurus).

* Record Selection From the search results, the reviewed (Swiss‑Prot) entries corresponding to the hemoglobin β‑subunit were identified. Each entry was verified to ensure it represented the correct β‑globin protein sequence.

* Sequence Download For each selected entry, the protein sequence was exported in FASTA format using the “Download” option available on the UniProt record page.

* Dataset Compilation This process was repeated across 24 mammalian species to obtain a total of 24 β‑subunit sequences. All FASTA files were consolidated into a single dataset for downstream analysis.

* Preparation for MSA The compiled FASTA dataset was subsequently used as input for multiple sequence alignment (MSA) programs (MUSCLE, MAFFT, or Clustal Omega) to investigate evolutionary relationships among the hemoglobin β‑subunit sequences.



<img width="1355" height="453" alt="ALIGNMENT " src="https://github.com/user-attachments/assets/5e825028-2eec-4fb1-bd7d-f376f2b09a38" />

# The above alignment was performed in MEGA software using the MUSCLE algorithm.

Overview of MEGA Software
* Full name: Molecular Evolutionary Genetics Analysis (MEGA).

* Purpose: Provides tools for analyzing DNA and protein sequences, inferring phylogenetic trees, and testing evolutionary hypotheses.

* Platforms: Available for Windows, macOS, and Linux, with both graphical user interface (GUI) and command‑line versions.

* Versions: The latest release is MEGA11, which builds on earlier versions with improved speed, accuracy, and visualization capabilities

MEGA Phylogeny Reconstruction Settings Explained
🔹 Analysis
Statistical Method → Maximum Likelihood This is a robust method that estimates the tree most likely to produce your observed alignment, given a specific evolutionary model. It’s ideal for protein datasets like yours.

🔹 Phylogeny Test
Adaptive Bootstrap (fast) This tests the reliability of tree branches using resampling. Adaptive bootstrap is faster than traditional bootstrapping and adjusts the number of replicates based on convergence.

Threshold → 5.00 This sets the minimum bootstrap support required for a clade to be considered reliable. A threshold of 5 is low; typically, values ≥70 are considered strong support.

🔹 Substitution Model
Substitutions Type → Amino acid Indicates that your input data are protein sequences.

Model/Method → WAG model The Whelan and Goldman (WAG) model is a well‑established empirical model for protein evolution. It often performs better than older models like JTT, especially for diverse datasets.

🔹 Rates and Patterns
Rates among Sites → Uniform Rates Assumes all amino acid positions evolve at the same rate. This is a simplification — in reality, some sites evolve faster than others. For better accuracy, consider switching to Gamma distribution or Gamma + Invariant sites (G+I).

🔹 Data Subset to Use
Gaps/Missing Data → Use all sites Includes all alignment columns, even those with gaps. This is acceptable if your alignment is clean, but if gaps are frequent or poorly aligned, consider using Complete deletion or Pairwise deletion.

🔹 Tree Inference Options
ML Heuristic Method → Nearest‑Neighbor‑Interchange (NNI) A fast local optimization method. It’s suitable for small to medium datasets but may miss better trees compared to Subtree Pruning and Regrafting (SPR).

Initial Tree for ML → Make initial tree automatically (Default - NJ/MP) MEGA will generate a starting tree using Neighbor‑Joining or Maximum Parsimony. This is standard and reliable.

Branch Swap Filter → None No restrictions on tree topology changes during optimization. This allows full exploration of possible trees.
<img width="531" height="677" alt="ALIGNMENT" src="https://github.com/user-attachments/assets/fc954747-3aea-4ca5-b893-3a7bca718287" />

![alt](url)

<img width="588" height="571" alt="PHYLOGENETIC TREE" src="https://github.com/user-attachments/assets/e4d680d7-1b6a-4727-ac24-e229ee7fed53" />
1. Bootstrap Support Values
Numbers like 68–76, 85–91, 92–96, etc. are bootstrap percentages.

Bootstrapping is a statistical resampling method used to test the reliability of each branch (clade) in the tree.

Interpretation of bootstrap ranges:

>90% → Very strong support (clade is highly reliable).

70–89% → Moderate to strong support (clade is likely correct).

50–69% → Weak support (clade may be unstable).

<50% → Poor support (branch is not statistically reliable).

So, for example:

Homo sapiens (68–76) → The human branch has moderate support.

Pan paniscus (85–91) → Bonobo branch is strongly supported.

Macaca fascicularis (92–96) → Crab‑eating macaque branch is very strongly supported.

Camelus dromedarius (98–100) → Dromedary camel branch is almost perfectly supported.

2. Branch Lengths and Scale Bar
The value 0.050 at the bottom is the scale bar for branch lengths.

Branch length represents the number of substitutions per site (genetic distance).

A branch length of 0.05 means 5 substitutions per 100 amino acids on average.

Longer branches = more evolutionary divergence. Shorter branches = closer similarity.

3. Species Relationships
Primates (Homo sapiens, Pan paniscus, Gorilla gorilla, Macaca species) cluster together with moderate to strong bootstrap support, reflecting their close evolutionary relationship.

Ungulates (Bos taurus, Ovis aries, Sus scrofa, Camelus dromedarius, Lama guanicoe) form another cluster, with high bootstrap values (92–100), showing strong confidence in their grouping.

Carnivores (Panthera pardus orientalis) and other mammals like Ailuropoda melanoleuca (giant panda) branch separately, consistent with their distinct evolutionary lineages.

Xenarthrans (Dasypus novemcinctus, Bradypus tridactylus) and Afrotherians (Procavia capensis, Echinops telfairi) show longer branches, indicating greater divergence from primates and ungulates.

🔹 Summary of Interpretation
Bootstrap values confirm which clades are statistically reliable. Most mammalian groups show strong support (>85%), meaning the tree topology is trustworthy.

Branch lengths (scale bar 0.050) indicate evolutionary distances. Closely related species (e.g., humans and bonobos) have short branches, while distant species (e.g., armadillo vs. primates) have longer branches.

The tree reflects expected mammalian evolutionary relationships: primates cluster together, ungulates cluster together, and more divergent lineages (sloths, armadillos, hedgehogs) branch further away.

Phylogenetic analysis of 24 mammalian hemoglobin β‑subunit sequences revealed well‑supported clades, with bootstrap values ranging from 68–100. Primates formed a distinct cluster with moderate to strong support (68–96), ungulates showed very strong support (92–100), and divergent lineages such as xenarthrans and afrotherians exhibited longer branch lengths, consistent with greater evolutionary distance. The scale bar (0.050) indicates approximately five amino acid substitutions per 100 residues, reflecting the molecular divergence among species.
