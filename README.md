# Colorectal cancer spatial transcriptomics Xenium

## Epithelial compartment clustering and cell-state annotation

**Author:** Dr. Parul Kulshreshtha, PMP

[**View the complete interactive R notebook — code, outputs and figures**](https://parulkuls26.github.io/Colorectal-Cancer-Spatial-Transcriptomics-Xenium-Epithelial/)

## About this project

This project represents an **independent computational re-analysis and epithelial cell-state annotation of publicly available Xenium spatial transcriptomics data from primary colorectal cancer**.

The dataset was originally generated and published by Oliveira et al. (2025) in *Nature Genetics* and is publicly available through the Gene Expression Omnibus (GEO), accession GSE280314.

The computational workflow, iterative clustering, marker dictionary construction, contamination assessment, cell-state annotations, visualizations and scientific interpretations presented in this repository constitute an independent analysis, separate from the original dataset publication.

Rather than transferring the original investigators' cell-type labels, this analysis independently clusters and annotates the epithelial compartment using differential gene expression, literature-derived marker dictionaries and systematic assessment of potential cellular contamination.

The epithelial cell-state annotation framework was informed by the 14 malignant cell states described by Ogden et al. (2025) in *Cell Genomics*.

## Research objectives

- Characterize transcriptional heterogeneity within the epithelial compartment of primary colorectal cancer.
- Evaluate the suitability of published cell-state marker signatures for targeted spatial transcriptomics.
- Resolve epithelial cell states using unsupervised clustering and iterative subclustering.
- Assess potential stromal and myeloid contamination through lineage-specific marker expression.
- Investigate regenerative and inflammatory regenerative epithelial transcriptional states.
- Identify limitations imposed by the targeted Xenium gene panel.
- Transparently report ambiguous, contamination-flagged and unresolved cellular populations.

## Dataset

**Data source:** [GSE280314 — NCBI Gene Expression Omnibus](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE280314)

| Dataset characteristic | Value |
|---|---:|
| Disease | Colorectal cancer |
| Technology | 10x Genomics Xenium |
| Primary CRC tissue samples | 3 |
| Sample identifiers | P1CRC, P2CRC, P5CRC |
| Targeted gene panel | 422 genes |
| Epithelial compartment analysed | 456,276 cells |
| Initial epithelial clusters | 12 |
| Published candidate cell states evaluated | 14 |
| Additional rounds of residual population subclustering | 3 |

## Computational workflow

1. **Epithelial compartment selection:** Subsetting epithelial populations from the previously integrated colorectal cancer Xenium dataset.

2. **Unsupervised clustering:** Graph-based clustering of the epithelial compartment at a resolution of 0.6.

3. **Marker dictionary construction:** Construction of epithelial cell-state-specific marker dictionaries using published differential gene expression signatures.

4. **Gene-panel assessment:** Restriction of reference marker dictionaries to genes measurable on the 422-gene Xenium panel.

5. **Differential gene expression analysis:** Identification of cluster-specific markers using the Wilcoxon rank-sum test implemented in Seurat.

6. **Contamination assessment:** Evaluation of stromal and myeloid marker expression within candidate epithelial clusters.

7. **Iterative subclustering:** Re-clustering of heterogeneous residual populations to refine epithelial cell-state assignments.

8. **Cell-state annotation:** Integration of marker dictionary scores, differentially expressed genes and contamination assessments.

9. **Individual-cell signature scoring:** Assessment of epithelial transcriptional signatures that may not resolve into distinct clusters.

10. **Final annotation and visualization:** Assignment of epithelial cell-state labels while retaining explicit categories for unresolved and contamination-flagged populations.

## Methodological insights

### 1. Selection of an appropriate reference marker dictionary

An important methodological decision was the selection of reference signatures appropriate for distinguishing transcriptionally related epithelial states.

Two supplementary datasets from Ogden et al. (2025) were evaluated:

| Reference source | Purpose |
|---|---|
| Supplementary Table S1 (mmc2.xlsx) | Differential gene expression between malignant epithelial cell states |
| Supplementary Table S3 (mmc4.xlsx) | Gene signatures developed for bulk tumour deconvolution |

The bulk tumour deconvolution signatures contained substantial overlap between candidate epithelial states. Several genes, including CEACAM5, S100P, TFF1, REG4, IFI27 and PIGR, appeared among the prominent markers of multiple states.

Consequently, malignant-cell-specific differential expression signatures from Supplementary Table S1 were selected as the primary reference for marker dictionary construction.

This decision aligned the reference signatures with the biological question being investigated: discrimination between epithelial transcriptional states within an already subsetted epithelial compartment.

### 2. Gene-panel-aware cell-state annotation

Published marker dictionaries were restricted to genes present on the 422-gene Xenium panel.

This assessment identified important limitations in the ability to distinguish certain epithelial states.

For example, none of the six defining TA1 and TA2 markers displayed in Figure 1F of Ogden et al. (2025) were present on the Xenium panel.

| Cell state | Published representative markers | Present on Xenium panel |
|---|---|---:|
| TA1 | CDC20, POLD2, HMGA1 | 0/3 |
| TA2 | CCNB1, CCNB2, PLK1 | 0/3 |

The corresponding epithelial clusters expressed shared proliferation-associated genes, including MKI67, TK1, RRM2, TYMS and UBE2C.

Rather than assigning unsupported TA1 and TA2 identities, these populations were reported jointly as TA/proliferating.

### 3. Iterative refinement of heterogeneous populations

Three additional rounds of subclustering were performed on progressively smaller residual populations.

| Subclustering round | Cells evaluated |
|---|---:|
| Round 1 | 42,809 |
| Round 2 | 31,744 |
| Round 3 | 9,887 |

Each round incorporated three complementary sources of evidence:

- Literature-derived cell-state marker scores.
- Cluster-specific differential gene expression.
- Stromal and myeloid contamination scores.

This approach enabled refinement of heterogeneous populations while avoiding unsupported assignment of specific epithelial identities.

### 4. Assessment of potential cellular contamination

Dedicated marker dictionaries were used to assess potential contamination from non-epithelial lineages.

Representative markers included:

| Lineage | Representative markers |
|---|---|
| Stromal/fibroblast | PDGFRA, ACTA2, MMP2, TAGLN |
| Myeloid | CD14, C1QA, ITGAX |

Candidate HLA-high epithelial populations repeatedly exhibited substantial non-epithelial contamination signatures during iterative clustering.

These observations prevented the confident assignment of a distinct HLA-high epithelial state and highlighted the importance of assessing lineage contamination before assigning transcriptional identities.

Contamination-flagged epithelial populations were explicitly retained as such in the final annotation.

## Results

### 1. Unsupervised clustering of the epithelial compartment

![Epithelial compartment clustering](01_epithelial_clustering_umap.png)

**Figure 1.** UMAP visualization of the epithelial compartment comprising 456,276 cells, showing 12 initial clusters at a clustering resolution of 0.6.

Initial clusters were subsequently assessed using literature-derived marker dictionaries, differential gene expression and lineage-specific contamination markers.

### 2. Final epithelial cell-state annotation

![Final epithelial cell-state annotation](02_final_epithelial_annotation_umap.png)

**Figure 2.** Final epithelial cell-state annotation following iterative subclustering, marker-expression assessment and refinement of heterogeneous cellular populations.

The final annotation includes confidently assigned epithelial states, moderate-confidence assignments, contamination-flagged populations and unresolved cellular populations.

| Cell-state annotation | Number of cells | Annotation confidence |
|---|---:|---|
| TA/proliferating | 125,267 | High |
| Stem | 72,604 | High |
| Goblet | 63,658 | High, includes flagged cells |
| REC | 57,099 | High |
| iREC | 38,824 | High |
| Intermediate | 29,533 | High |
| Colonocyte | 25,827 | High, includes flagged cells |
| Epithelial, unresolved subtype | 10,377 | Low |
| Stem NOTUM | 8,423 | Moderate, contamination-flagged |
| Unresolved | 8,196 | Not assigned |
| Mixed/low-quality | 6,776 | Excluded |
| Myeloid contamination | 5,814 | Excluded |
| Enteroendocrine | 3,878 | High |
| **Total** | **456,276** | |

The reported confidence categories represent qualitative assessments of marker-based evidence rather than statistically calibrated probabilities.

Goblet cell assignments include 5,172 contamination-flagged cells, while colonocyte assignments include 4,533 contamination-flagged cells.

### 3. Regenerative and inflammatory regenerative epithelial states

![REC and iREC signature scores](03_REC_iREC_score.png)

**Figure 3.** Comparison of individual-cell REC and iREC transcriptional signature scores.

Regenerative epithelial cell (REC) and inflammatory regenerative epithelial cell (iREC) signatures were evaluated using literature-informed marker sets.

Representative genes investigated included:

| Transcriptional state | Representative markers |
|---|---|
| REC | REG1A, OLFM4, DMBT1, LAMC2 |
| iREC | IFI6, IFITM1, IFITM2, CXCL3 |

Individual-cell signature scoring was used alongside cluster-level differential gene expression to investigate the distinction between regenerative and inflammatory regenerative transcriptional programmes.

These scores provide supporting transcriptional evidence and should not be interpreted as independently validated cell-state classifiers.

## Assessment of rare and unresolved epithelial states

### Tuft-like cells

Tuft-associated transcriptional signatures were investigated through individual-cell marker scoring.

A small population of cells exhibited Tuft-associated expression patterns but did not resolve into a distinct unsupervised cluster.

These findings illustrate the limitations of cluster-based annotation for detecting rare cellular populations. The assignments remain putative.

### Hypoxia and unfolded protein response

Hypoxia and unfolded protein response (UPR) signatures were evaluated using both representative published markers and the complete differential gene expression lists from Ogden et al. (2025).

| Cell state | Genes overlapping the Xenium panel from complete DEG lists |
|---|---:|
| Hypoxia | 12 |
| UPR | 3 |

However, the available expression patterns did not provide sufficient evidence to confidently establish these as distinct epithelial states.

Their inability to be resolved should not be interpreted as evidence of their biological absence.

## Key findings

- Published marker dictionaries must be selected according to the biological comparison for which they were originally developed.
- Targeted spatial transcriptomics panels can impose substantial constraints on transcriptional cell-state resolution.
- Iterative compartment-specific clustering can refine heterogeneous populations.
- Marker dictionary scores should be evaluated alongside cluster-specific differential gene expression.
- Non-epithelial contamination can confound transcriptional cell-state assignments.
- Rare cellular populations may require individual-cell assessment rather than exclusively cluster-based annotation.
- Ambiguous or unsupported cellular identities should be explicitly reported rather than forcibly annotated.

## Interpretation and limitations

- The 422-gene targeted Xenium panel limits the resolution of transcriptionally similar epithelial cell states.
- TA1 and TA2 could not be confidently distinguished and were reported jointly.
- Hypoxia, UPR and HLA-high epithelial states could not be independently resolved with sufficient confidence.
- Stem NOTUM assignments remained moderate-confidence and contamination-flagged.
- Marker-based epithelial cell-state annotations do not independently establish cellular malignancy.
- Computationally assigned cell-state identities have not been independently validated through experimental or orthogonal genomic methods.
- The analysis comprises three primary colorectal cancer tissue samples; individual cells should not be treated as independent patient-level biological replicates.

## Computational tools and methodologies

- R and R Markdown
- Seurat
- ggplot2
- dplyr
- Xenium spatial transcriptomics
- Graph-based unsupervised machine learning
- Iterative subclustering
- UMAP dimensionality reduction
- Differential gene expression analysis
- Wilcoxon rank-sum test
- Literature-derived marker dictionaries
- Gene-panel-aware annotation
- Individual-cell transcriptional signature scoring
- Cellular contamination assessment

## Related project

This analysis complements the independent myeloid compartment annotation performed on the same colorectal cancer Xenium dataset.

[**Colorectal cancer spatial transcriptomics Xenium — Myeloid compartment clustering and cell-type annotation**](https://github.com/parulkuls26/Colorectal-Cancer-Spatial-Transcriptomics-Xenium)

Together, these analyses provide a foundation for investigating epithelial–myeloid heterogeneity and spatial tumour–immune organization.

## Complete computational analysis

The complete R notebook contains the computational code, intermediate results, exploratory analyses, marker dictionaries, scientific reasoning and visualizations.

[**Open the complete interactive epithelial annotation R notebook**](https://parulkuls26.github.io/Colorectal-Cancer-Spatial-Transcriptomics-Xenium-Epithelial/)

The notebook preserves the original exploratory computational workflow. Local file paths and previously generated Seurat objects may require modification to reproduce the analysis in a different computational environment.

## References

### Original dataset and source publication

1. Oliveira, M. F. de, Romero, J. P., Chung, M., et al. (2025). **High-definition spatial transcriptomic profiling of immune cell populations in colorectal cancer.** *Nature Genetics*, 57, 1512–1523.  
   https://doi.org/10.1038/s41588-025-02193-3

   Original source of the publicly available spatial transcriptomics dataset independently re-analysed in this repository.

   Xenium dataset: [GSE280314](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE280314)

### Epithelial cell-state annotation framework

2. Ogden, S., Metic, N., Leylek, O., et al. (2025). **Phenotypic heterogeneity and plasticity in colorectal cancer metastasis.** *Cell Genomics*, 5, 100881.  
   https://doi.org/10.1016/j.xgen.2025.100881

   Principal reference for the epithelial cell-state annotation framework, including the 14 malignant cell states, state-specific marker dictionaries, Supplementary Tables S1 and S3, and Figure 1F.

### Computational tools and documentation

3. Satija Lab. **Analysis of Image-based Spatial Data in Seurat.**  
   https://satijalab.org/seurat/articles/spatial_vignette_2

4. Satija Lab. **Seurat: FindAllMarkers — Gene expression markers for all identity classes.**  
   https://satijalab.org/seurat/reference/findallmarkers

5. Satija Lab. **Seurat: FindClusters — Cluster cells.**  
   https://satijalab.org/seurat/reference/findclusters

6. Satija Lab. **Seurat: AddModuleScore — Calculate module scores for feature expression programmes.**  
   https://satijalab.org/seurat/reference/addmodulescore

7. 10x Genomics. **Xenium In Situ — Spatial Gene Expression Technology.**  
   https://www.10xgenomics.com/platforms/xenium
