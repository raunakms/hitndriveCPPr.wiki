**Disclaimer**
>Below are recommended suggestions to be considered while preparing input data for HIT'nDRIVE. The suggestions may or may not be applicable depending on the biological or computational question the user is trying to address or the nature of omic-data available. It is up to the user's discretion to follow, partially follow, not follow, or modify this guide. It is up to the user, how the input data is prepared. As long as the basic data structure (or format) is strictly followed, HIT'nDRIVE should run smoothly.

# How to prepare the Alteration data

Alteration data is one of the input essential to run HIT'nDRIVE algorithm. The file contains the name of genes that are identified to have evidence of sequence level or structural alterations such as mutations, copy-number aberrations, in-dels, structural variations, gene-fusions, etc per sample (or patient) analyzed. The following guide is intended for mutation and copy number aberration data preparations.

<br/><br/>

## Mutation data (for protein coding mutation changes)

- First, get the final confident list of mutation calls.
- Annotate the mutations using mutation annotation software such as Annovar.
- Convert the file to the Mutation Annotation Format (MAF) file.
- Select only **non-silent mutations** i.e. select those mutations that effects the protein.
- Remove those genes that encodes proteins of more than 1500 amino acids in length (i.e. filter out longer genes) but rescue (i.e. retain) any genes thar are present in the Cancer Genes Census (CGC) database.
- Then prepare the tab separated file with the sample in the first column and the mutated gene in the second column.

```sh
SampleID    GeneName
PATIENT_01  GENE_A
PATIENT_01  GENE_B
PATIENT_01  GENE_C
PAITENT_01  GENE_D
PATIENT_02  GENE_A
PATIENT_02  GENE_B
PATIENT_03  GENE_C
PATIENT_04  GENE_D
...
```

- The first column must have a header name as `SampleID`. This column contains id of the sample or patient analyzed. Please avoid any symbol such as `-` that resembles mathematical operative symbol. If present the CPLEX may treat these entities as mathematical operations symbols.
- The second column must have a header name as `GeneName`. These genes are those that have any evidence of sequence level or structural alterations such as mutations, copy-number aberrations, in-dels, structural variations, gene-fusions, etc. Note: Gene names containing `-` symbols will be automatically converted to that with non-mathematical symbol that are permitted by CPLEX.
- Note: All `GeneName` present in this file MUST be a subset of genes present in the interaction network. Please remove any genes that are not represented in the interaction network.
- Note: All unique `SampleID` present in this file MUST have one-to-one relation in the expression outlier data file. Please remove any samples that does not have matching expression outlier data.