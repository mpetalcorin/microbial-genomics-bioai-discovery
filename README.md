# Microbial Genomics BioAI Discovery

**Genome-resolved metagenomics, functional annotation, pangenomics, machine learning, and discovery prioritization**

A reproducible bioinformatics and BioAI workflow for exploring large-scale microbial genomic datasets, evaluating metagenome-assembled genomes (MAGs), characterizing microbial community structure, analyzing pangenomes, applying machine learning, and prioritizing novel microbial genomes for downstream functional and experimental investigation.

> **Important:** The datasets used in the current repository are **synthetic**. Published peer-reviewed studies indexed in PubMed are used to constrain simulation parameters and benchmarking assumptions. The generated values are not experimental measurements.

---

## Overview

Modern metagenomic sequencing is revealing an enormous fraction of microbial sequence space that is absent from conventional reference databases. Many recovered genomes represent previously uncharacterized species, gene families, metabolic pathways, biosynthetic systems, and ecological functions.

This project demonstrates an end-to-end computational framework that moves from genome-resolved metagenomic data to interpretable biological hypotheses:

```text
Environmental samples
        ‚Üì
Sequencing and metagenomic assembly
        ‚Üì
Metagenome-assembled genomes (MAGs)
        ‚Üì
MAG quality control
        ‚Üì
Gene prediction and functional annotation
        ‚Üì
Community diversity analysis
        ‚Üì
Pangenome analysis
        ‚Üì
Machine learning and BioAI
        ‚Üì
Novelty and anomaly detection
        ‚Üì
Discovery prioritization
        ‚Üì
Experimental candidates
```

The workflow is designed as a portfolio-quality example of how reusable bioinformatics methods can be built around complex, heterogeneous, and poorly characterized biological data.

---

## Scientific Objectives

The project addresses the following questions:

1. Can a realistic multi-environment MAG catalog be simulated using published large-scale microbial genome statistics?
2. Which MAGs satisfy medium- and high-quality genome reconstruction criteria?
3. How do genome size, GC content, novelty, read recruitment, and biosynthetic potential vary among environments?
4. Can microbial community diversity distinguish ecological habitats?
5. How do functional profiles differ among synthetic microbial environments?
6. Does a representative synthetic bacterial species exhibit an open pangenome?
7. Can machine-learning models predict habitat from genome-level features?
8. Which novel, high-quality MAGs should be prioritized for downstream biological characterization?

---

## Key Analyses

### 1. MAG Quality Control

MAG quality is assessed using:

- genome completeness;
- contamination;
- genome size;
- GC content;
- predicted gene number;
- marker completeness;
- quality classification.

A quality score is calculated as:

```text
Quality score = completeness ‚àí 5 √ó contamination
```

High-quality genomes are evaluated using MIMAG-inspired criteria.

---

### 2. Genome Architecture

Genome size and GC content are compared across:

- host-associated microbiomes;
- soil;
- marine environments;
- freshwater;
- bioreactors.

Published environmental genome-size and GC-content benchmarks are used where available.

---

### 3. Reference Recruitment and Novelty

The workflow models:

- read recruitment to reconstructed genomes;
- reference-database representation;
- taxonomic novelty;
- novel species-level MAG frequency.

Low recruitment can represent biologically interesting sequence space that remains absent from current reference catalogs.

---

### 4. Community Ecology

Synthetic metagenomic count matrices are used to calculate:

- observed MAG richness;
- Shannon diversity;
- Simpson diversity;
- Bray-Curtis dissimilarity;
- principal coordinates analysis (PCoA);
- permutation-based multivariate testing.

These analyses demonstrate how genome-resolved metagenomics connects individual genomes with ecosystem-level community structure.

---

### 5. Functional Annotation

Synthetic functional profiles represent major microbial processes, including:

- carbohydrate metabolism;
- amino-acid metabolism;
- energy metabolism;
- transport;
- stress response;
- DNA repair;
- secondary metabolism;
- unknown or uncharacterized functions.

In a real-data implementation, this stage could use tools such as:

- Prodigal;
- eggNOG-mapper;
- KEGG-based annotation;
- Pfam;
- InterPro;
- biosynthetic gene-cluster prediction.

---

### 6. Pangenome Analysis

A synthetic bacterial pangenome is divided into:

- **core genes**;
- **shell genes**;
- **cloud/accessory genes**.

Pangenome accumulation curves are generated to determine whether gene-family diversity continues to expand as additional genomes are sampled.

This reflects the biological reality that microbial adaptation frequently depends on accessory genes encoding niche-specific functions, transport systems, defense mechanisms, metabolic pathways, virulence factors, antimicrobial resistance, and secondary metabolism.

---

### 7. Machine Learning

Two habitat-prediction approaches are compared:

- multinomial logistic regression;
- random forest.

Features include:

- completeness;
- contamination;
- genome size;
- GC content;
- predicted gene number;
- read recruitment;
- novelty score;
- biosynthetic gene-cluster count.

Evaluation includes:

- stratified five-fold cross-validation;
- balanced accuracy;
- classification report;
- normalized confusion matrix;
- permutation feature importance.

The workflow intentionally compares a nonlinear model against an interpretable baseline rather than assuming that greater model complexity necessarily produces better scientific inference.

---

### 8. Novel Genome Prioritization

A transparent discovery score integrates:

- high completeness;
- low contamination;
- taxonomic novelty;
- biosynthetic potential;
- weak representation in reference databases.

An Isolation Forest model provides an additional unsupervised anomaly score.

The resulting candidate ranking is intended to identify genomes worth investigating using:

- protein-family clustering;
- structural prediction;
- genomic-neighborhood analysis;
- biosynthetic gene-cluster analysis;
- CRISPR and defense-system discovery;
- enzyme active-site prediction;
- phylogenetic analysis;
- transcriptomic or proteomic validation;
- experimental characterization.

---

## Graphical Workflow

![Microbial Genomics BioAI Discovery Workflow](microbial_genomics_bioai_discovery_workflow.png)

**Figure. Integrated Microbial Genomics and BioAI Workflow for Genome-Resolved Metagenomics and Novel Microbial Discovery.** Environmental samples are processed through sequencing, MAG reconstruction, quality control, functional annotation, microbial community analysis, pangenomics, machine learning, and novelty-based prioritization to identify candidate microorganisms and gene systems for downstream biological characterization.

---

## Repository Structure

```text
microbial-genomics-bioai-discovery/
‚îÇ
‚îú‚îÄ‚îÄ microbial_genomics_bioinformatics_portfolio.ipynb
‚îú‚îÄ‚îÄ microbial_genomics_bioinformatics_portfolio_executed.ipynb
‚îú‚îÄ‚îÄ microbial_genomics_bioai_discovery_workflow.png
‚îú‚îÄ‚îÄ README.md
‚îÇ
‚îú‚îÄ‚îÄ outputs/
‚îÇ   ‚îú‚îÄ‚îÄ synthetic_mag_catalog.csv
‚îÇ   ‚îú‚îÄ‚îÄ synthetic_metagenome_counts.csv
‚îÇ   ‚îú‚îÄ‚îÄ sample_metadata.csv
‚îÇ   ‚îú‚îÄ‚îÄ alpha_diversity.csv
‚îÇ   ‚îú‚îÄ‚îÄ synthetic_functional_profiles.csv
‚îÇ   ‚îú‚îÄ‚îÄ synthetic_pangenome_presence_absence.csv
‚îÇ   ‚îî‚îÄ‚îÄ top_discovery_candidates.csv
‚îÇ
‚îî‚îÄ‚îÄ manuscript/
    ‚îî‚îÄ‚îÄ Petalcorin_Microbial_Genomics_BioAI_Discovery_Manuscript.docx
```

The `outputs/` directory is created automatically when the notebook is executed.

---

## Notebook Files

### Clean notebook

```text
microbial_genomics_bioinformatics_portfolio.ipynb
```

Use this version to reproduce the complete workflow from the beginning.

### Executed notebook

```text
microbial_genomics_bioinformatics_portfolio_executed.ipynb
```

This version contains generated results and embedded figures for immediate inspection.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/mpetalcorin/microbial-genomics-bioai-discovery.git
cd microbial-genomics-bioai-discovery
```

Create a Python environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
.venv\Scripts\activate
```

Install core dependencies:

```bash
pip install numpy pandas scipy matplotlib scikit-learn jupyter nbformat nbclient
```

Launch Jupyter:

```bash
jupyter notebook
```

Then open:

```text
microbial_genomics_bioinformatics_portfolio.ipynb
```

---

## Core Python Dependencies

The notebook uses:

```text
numpy
pandas
scipy
matplotlib
scikit-learn
jupyter
nbformat
nbclient
```

The workflow is intentionally implemented largely with standard scientific Python libraries to maximize transparency and portability.

---

## Reproducibility

A fixed random seed is used throughout:

```python
SEED = 20260813
```

This ensures that synthetic datasets, model evaluation, candidate rankings, and visualizations can be reproduced.

The notebook also contains executable validation checks for:

- unique MAG identifiers;
- valid completeness values;
- valid contamination values;
- valid GC content;
- positive genome sizes;
- valid read recruitment;
- consistency of high-quality MAG classification;
- valid metagenomic counts;
- binary pangenome presence/absence encoding.

---

## Representative Results

The executed simulation generated:

- **600 synthetic MAGs**;
- mean completeness of approximately **81.9%**;
- mean contamination of approximately **1.23%**;
- approximately **69.2% simulated novel species-level MAGs**;
- significant habitat separation in Bray-Curtis space;
- permutation pseudo-F of approximately **13.59**;
- permutation **p = 0.0033**;
- approximately **88.9% accessory gene content** in the synthetic pangenome;
- cross-validated habitat prediction with balanced accuracy of approximately **0.602**.

These values arise from the synthetic dataset and should not be interpreted as experimentally measured biological estimates.

---

## Biological Interpretation

At the **molecular level**, the framework examines how genome composition, gene-family content, GC architecture, protein-coding capacity, biosynthetic systems, and accessory genes may encode microbial adaptation and functional novelty.

At the **systems level**, it connects individual genomes to microbial communities, environmental structure, ecological diversity, habitat-associated functional programs, and biodiversity-scale discovery.

The workflow therefore bridges:

```text
DNA sequence
      ‚Üì
Genes and proteins
      ‚Üì
Pathways
      ‚Üì
Genome architecture
      ‚Üì
Microbial populations
      ‚Üì
Communities
      ‚Üì
Ecosystem-associated function
      ‚Üì
BioAI prediction
      ‚Üì
Experimental discovery
```

---

## Toward a Production Bioinformatics Tool

The current notebook can be refactored into a reusable Python package:

```text
src/
‚îî‚îÄ‚îÄ microbial_discovery/
    ‚îú‚îÄ‚îÄ qc.py
    ‚îú‚îÄ‚îÄ diversity.py
    ‚îú‚îÄ‚îÄ pangenome.py
    ‚îú‚îÄ‚îÄ functional.py
    ‚îú‚îÄ‚îÄ ml.py
    ‚îî‚îÄ‚îÄ prioritization.py
```

Potential command-line usage:

```bash
microbial-discovery qc \
    --bins bins/ \
    --out qc.tsv
```

```bash
microbial-discovery annotate \
    --genomes high_quality/ \
    --out annotations/
```

```bash
microbial-discovery pangenome \
    --annotations annotations/ \
    --out pangenome/
```

```bash
microbial-discovery prioritize \
    --catalog catalog.tsv \
    --out candidates.tsv
```

---

## Real-Data Extension

A production workflow could integrate:

```text
FASTQ
  ‚Üì
FastQC / fastp
  ‚Üì
MEGAHIT / metaSPAdes
  ‚Üì
Bowtie2 / minimap2
  ‚Üì
MetaBAT2 / CONCOCT / MaxBin2
  ‚Üì
CheckM / CheckM2
  ‚Üì
GTDB-Tk
  ‚Üì
Prodigal
  ‚Üì
eggNOG-mapper / KEGG / Pfam
  ‚Üì
antiSMASH
  ‚Üì
pangenome clustering
  ‚Üì
community profiling
  ‚Üì
machine learning
  ‚Üì
novelty detection
  ‚Üì
candidate prioritization
```

Workflow management could be implemented using:

- **Snakemake**;
- **Nextflow**;
- containerized execution using Docker or Apptainer;
- HPC or cloud deployment.

---

## Scientific Use Cases

The framework can be extended to:

- environmental microbiome discovery;
- soil microbial genomics;
- marine microbial genomics;
- human microbiome analysis;
- extremophile discovery;
- antimicrobial discovery;
- biosynthetic gene-cluster mining;
- enzyme discovery;
- microbial natural-product discovery;
- CRISPR and anti-CRISPR discovery;
- antimicrobial-resistance surveillance;
- functional annotation of unknown proteins;
- biological foundation-model benchmarking.

---

## Limitations

This repository is a methodological demonstration rather than a biological cohort study.

Major limitations include:

1. all current genomic and metagenomic observations are simulated;
2. environmental distributions are simplified;
3. functional annotations are probabilistically generated rather than sequence-derived;
4. phylogenetic dependence is not explicitly modeled;
5. machine-learning accuracy partly reflects the simulation design;
6. no wet-laboratory validation is included;
7. candidate rankings should be viewed as demonstrations of a prioritization framework.

Real biological application requires independent sequencing data, validated bioinformatics tools, appropriate experimental design, external validation, and laboratory confirmation.

---

## References

The simulation framework and methodological choices are informed by peer-reviewed literature indexed in PubMed.

1. Nayfach S, et al. A genomic catalog of Earth's microbiomes. *Nature Biotechnology*. 2021;39:499-509.  
   DOI: https://doi.org/10.1038/s41587-020-0718-6

2. Bowers RM, et al. Minimum information about a single amplified genome and a metagenome-assembled genome of bacteria and archaea. *Nature Biotechnology*. 2017;35:725-731.  
   DOI: https://doi.org/10.1038/nbt.3893

3. Parks DH, et al. Recovery of nearly 8,000 metagenome-assembled genomes substantially expands the tree of life. *Nature Microbiology*. 2017;2:1533-1542.  
   DOI: https://doi.org/10.1038/s41564-017-0012-7

4. Pasolli E, et al. Extensive unexplored human microbiome diversity revealed by over 150,000 genomes from metagenomes spanning age, geography, and lifestyle. *Cell*. 2019;176:649-662.e20.  
   DOI: https://doi.org/10.1016/j.cell.2019.01.001

5. Almeida A, et al. A unified catalog of 204,938 reference genomes from the human gut microbiome. *Nature Biotechnology*. 2021;39:105-114.  
   DOI: https://doi.org/10.1038/s41587-020-0603-3

6. Quince C, Walker AW, Simpson JT, Loman NJ, Segata N. Shotgun metagenomics, from sampling to analysis. *Nature Biotechnology*. 2017;35:833-844.  
   DOI: https://doi.org/10.1038/nbt.3935

7. Kang DD, et al. MetaBAT 2: an adaptive binning algorithm for robust and efficient genome reconstruction from metagenome assemblies. *PeerJ*. 2019;7:e7359.  
   DOI: https://doi.org/10.7717/peerj.7359

8. Hyatt D, et al. Prodigal: prokaryotic gene recognition and translation initiation site identification. *BMC Bioinformatics*. 2010;11:119.  
   DOI: https://doi.org/10.1186/1471-2105-11-119

9. Cantalapiedra CP, et al. eggNOG-mapper v2: Functional Annotation, Orthology Assignments, and Domain Prediction at the Metagenomic Scale. *Molecular Biology and Evolution*. 2021;38:5825-5829.  
   DOI: https://doi.org/10.1093/molbev/msab293

10. Lukjancenko O, Wassenaar TM, Ussery DW. Comparison of 61 sequenced *Escherichia coli* genomes. *Microbial Ecology*. 2010;60:708-720.  
    DOI: https://doi.org/10.1007/s00248-010-9717-3

11. Costa SS, et al. First Steps in the Analysis of Prokaryotic Pan-Genomes. *Bioinformatics and Biology Insights*. 2020;14:1177932220938064.  
    DOI: https://doi.org/10.1177/1177932220938064

---

## Manuscript

A journal-style manuscript describing the scientific framework, simulation design, analyses, results, interpretation, and limitations accompanies this project:

```text
Petalcorin_Microbial_Genomics_BioAI_Discovery_Manuscript.docx
```

---

## Citation

If you use or adapt this repository, please cite the repository and the associated manuscript when available.

Suggested repository citation:

```text
Petalcorin, M. I. R. Microbial Genomics BioAI Discovery:
Genome-Resolved Metagenomics, Pangenomics, Machine Learning,
and Novel Microbial Genome Prioritization. GitHub repository.
https://github.com/mpetalcorin/microbial-genomics-bioai-discovery
```

---

## Author

**Mark Ihrwell R. Petalcorin, PhD**

Molecular Biology | Biochemistry | Bioinformatics | Machine Learning | Artificial Intelligence

GitHub: https://github.com/mpetalcorin

---

## License

No license has been assigned by default.

Before reuse or redistribution, add an appropriate open-source license such as MIT, BSD-3-Clause, Apache-2.0, or another license suitable for the intended use.

---

## Disclaimer

This repository is intended for research, education, methodological development, and scientific portfolio demonstration. Synthetic outputs are not clinical, diagnostic, environmental-monitoring, or regulatory evidence and should not be used as substitutes for experimentally validated biological data.

