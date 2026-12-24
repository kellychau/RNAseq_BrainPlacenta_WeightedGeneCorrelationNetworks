## Associated Publication

### *Sex and tissue resolved co‑expression networks reveal a female placental–brain axis protective against prenatal PCB exposure* — Chau et al., published in Genome Biology (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19011412.svg)](https://doi.org/10.5281/zenodo.19011412)

---

## License and Data Availability
This code is released under the MIT License. See the LICENSE file for details. All associated RNAseq data have been deposited in GEO accession GSE315769. 

## Project Description
This repository contains computational workflows and analysis scripts for investigating transcriptomic responses to prenatal exposure to a human-relevant polychlorinated biphenyl (PCB) mixture in embryonic brain and placenta.

Using systems biology and network-based approaches, this project characterizes gene co-expression patterns, investigates sex- and tissue-specific differences in the embryonic brain and placenta, identifies PCB exposure-associated molecular signatures and dose-dependent transcriptional responses, identifies key hub genes, and examines the potential modulatory effects of maternal folic acid supplementation.

---

## Purpose of the Code
This repository contains scripts and workflows for:

- **Gene Co-expression Network Construction:** Applying weighted gene co-expression network analysis (WGCNA) to identify modules of co-expressed genes.

- **Hub Gene Identification:** Identifying highly connected hub genes and module eigengenes associated with PCB exposure and folic acid supplementation.

- **Sex- and Tissue-Specific Network Comparisons:** Comparing gene co-expression networks between male and female offspring and across embryonic brain and placenta to characterize sex- and tissue-specific network architecture.

- **Dose-Response Analysis:** Characterizing PCB dose-dependent transcriptional changes and their associations with gene co-expression modules.

- **Folic Acid Supplementation Analysis:** Investigating the potential protective or modulatory effects of maternal folic acid supplementation on PCB-associated transcriptional responses.

- **Pathway and Functional Enrichment:** Identifying biological pathways and functional processes represented by exposure-associated gene modules.

## Figures

<p><b>Figure 1. Study design and computational analysis methods</b></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/kellychau/RNAseqWeightedGeneCorrelationNetworksPCBBrainPlacenta/main/figures/Fig1_StudyDesign.jpeg"
       alt="Figure 1"
       width="600"
       style="height: auto; object-fit: contain;">
</p>

<table>
  <tr>
    <td align="center">
      <b>Figure 2. Sex consensus network across brain and placenta.</b>
    </td>
    <td align="center">
      <b>Figure 3. KEGG pathway enrichment of sex consensus networks.</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/kellychau/RNAseqWeightedGeneCorrelationNetworksPCBBrainPlacenta/main/figures/Fig2_SexConsensusNetworkAcrossBrainandPlacenta.jpeg" width="100%">
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/kellychau/RNAseqWeightedGeneCorrelationNetworksPCBBrainPlacenta/main/figures/Fig3_SexConsensus_KEGGTerms.jpeg" width="100%">
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center">
      <b>Figure 4. Tissue consensus network across male and female groups.</b>
    </td>
    <td align="center">
      <b>Figure 5. KEGG pathway enrichment of tissue consensus networks.</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/kellychau/RNAseqWeightedGeneCorrelationNetworksPCBBrainPlacenta/main/figures/Fig4_TissueConsensusNetworkAcrossMaleandFemale.jpeg"
           width="100%" alt="Figure 4">
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/kellychau/RNAseqWeightedGeneCorrelationNetworksPCBBrainPlacenta/main/figures/Fig5_TissueConsensus_KEGGTerms.jpeg"
           width="100%" alt="Figure 5">
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center">
      <b>Figure 6. Folate study: sex consensus networks across tissues.</b>
    </td>
    <td align="center">
      <b>Figure 7. Folate study: tissue consensus networks across sex.</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/kellychau/RNAseqWeightedGeneCorrelationNetworksPCBBrainPlacenta/main/figures/Fig6_FolateStudy_SexConsensusNetworksAcrossTissues.jpeg"
           width="100%" alt="Figure 6">
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/kellychau/RNAseqWeightedGeneCorrelationNetworksPCBBrainPlacenta/main/figures/Fig7_FolateStudy_TissueConsensusNetworksAcrossSex.jpeg"
           width="100%" alt="Figure 7">
    </td>
  </tr>
</table>

<p><b>Figure 8. Folate study: KEGG pathway enrichment of sex and tissue consensus networks.</b></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/kellychau/RNAseqWeightedGeneCorrelationNetworksPCBBrainPlacenta/main/figures/Fig8_FolateStudy_Sex%26Tissue_KEGGTerms.jpeg"
       alt="Figure 8"
       width="600"
       style="height: auto;">
</p>

<p><b>Figure 9. XIST dose-dependent expression and module correlations.</b></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/kellychau/RNAseqWeightedGeneCorrelationNetworksPCBBrainPlacenta/main/figures/Fig9_XIST_DoseDependentExpressionandModuleCorrelations.jpeg"
       alt="Figure 9"
       width="600"
       style="height: auto;">
</p>


