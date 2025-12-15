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

* The NCBI homepage (https://www.ncbi.nlm.nih.gov) was accessed, and the Nucleotide and Protein databases were selected depending on whether DNA or amino acid sequences were required.

* Queries were performed using the gene name hemoglobin in combination with the species name (e.g., Homo sapiens, Mus musculus, Bos taurus).

* From the search results, relevant sequence records were identified, and accession numbers were noted.

* Each sequence record was opened, and the sequence data were exported in FASTA format using the “Send to → File” option, ensuring compatibility with downstream multiple sequence alignment (MSA) tools.

* Sequences from multiple mammalian species were collected in this manner to generate a comparative dataset.

* All downloaded FASTA files were consolidated into a single dataset, which was subsequently used as input for MSA programs (e.g., Clustal Omega, MUSCLE, MAFFT) to investigate evolutionary relationships among hemoglobin genes.




