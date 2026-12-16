This folder contains three codes which we used to do scRNA-seq data analysis, computing numerical wave speed, and plotting positive invariant
region of a dynamical system under consideration.

Below is the description of what scRNA-seq data analysis code - which is an automated pipeline - does:

It takes the following data files as input:

- A gene-by-cell UMI count matrix of A549 (lung cancer), DU145 (prostate cancer), OVCA420 (ovarian cancer)
- A cell metadata file containing experimental information, including sampling time and batch.

It then performs the following steps for data analysis:

A. Preprocessing of the single-cell data

- Cell and gene quality control: It calculates total UMI counts, number of detected genes, mitochondrial RNA fraction
  and ribosomal RNA fraction.
  
- Filtering: Cells exceeding the specified total-count and mitochondrial/ribosomal thresholds are removed.
  Mitochondrial and ribosomal genes were also excluded.
  
- Normalisation: UMI counts are normalised to a total of 10^4 counts per cell, followed by log transformation.
  
- Cell-cycle scoring: Calculates S-phase and G2/M-phase scores using the supplied cell-cycle marker gene lists.
  
- Batch correction: Applies ComBat using the batch information in the metadata.
  
- Highly variable gene selection: Retains genes with high variability across cells.
  
- Regression and scaling: Regresses out total counts, mitochondrial fraction and cell-cycle scores,
  followed by scaling of gene expression.

B. Dimensionality reduction and clustering
- Performs principal component analysis (PCA) on the processed gene-expression matrix.

- Using the PCA representation, constructs a nearest-neighbour graph and applied the Leiden community
  detection algorithm to identify three clusters of transcriptionally similar cells.

- The clustering parameters are selected separately for the datasets through the run-settings file,
  including the number of principal components, Leiden resolution and cluster ordering.

C. Mapping the clusters to phenotypic states
- After identifying three clusters, assign them to the three model phenotypes: P, I, and M

D. Constructing the time-course trajectories
- Once each cell had been assigned to a phenotype, experimental sampling-time metadata is used to calculate
  the number of cells belonging to each state at each time point.
