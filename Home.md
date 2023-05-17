
![GenePathLogo](https://user-images.githubusercontent.com/45495742/168670846-dc26092f-2ac0-468c-b195-fca73398d0d0.jpg)

### # **## **GenePathRx****

A gene-gene interaction model-based drug sensitivity prediction algorithm using public database information and patient/cell line multi-omics data for predictions. GenePathRx was validated using the GDSC2 cancer cell line dataset as well as breast cancer patient-derived organoid data and has been demonstrated to provide high accuracy predictions.

Due to its simple and explicit model, GenePathRx is readily applicable to any data (e.g. cell lines, PDO, PDX) and can provide reliable predictions of drug sensitivity for targeted- and chemotherapy drugs alike. Moreover, GenePathRx can be further utilized to understand the working mechanism of drugs through pathway analysis and has the potential to be used as a computational tool for biomarker discovery.

**## **Running:****
python3 genepathrx.py drug_file vulnerability_file

****Output files:****
TVIS_results_drugx.txt - _Description of gene-gene interactions of drug x target genes with every other genes in the gene interaction graph_
FINAL_results_drugx.txt - _TVIR scores and overall DTCS score of drug x_
DTCR_results_drugx.txt - _Overall DTCR score and DTCS scores of background calculations_

**Needed files:**
NCBI_gene_symbols.txt - _List of genes in the gene interaction network_
parsed_DGIDB.txt - _Drug-target interactions of DGIdb (v4.0)_
gene_interaction_network.pickle - _Gene-gene interaction network from KEGG pathway database_

## **Contact:**
Szabolcs Tarapcsak, PhD
_szabolcs.tarapcsak@genetics.utah.edu_
_Eccles Institute of Human Genetics_
_University of Utah, Salt Lake City, UT_
