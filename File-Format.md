# Interaction Network

Used as an input to `buildGraph` function. Contains the interaction network graph information. 

```sh
GENE_A  GENE_B  WEIGHT_A_B
GENE_A  GENE_C  WEIGHT_A_C
GENE_C  GENE_D  WEIGHT_C_D
GENE_A  GENE_D  WEIGHT_A_D
GENE_E  GENE_W  WEIGHT_E_W
GENE_E  GENE_X  WEIGHT_E_X
GENE_F  GENE_W  WEIGHT_F_W
GENE_G  GENE_Y  WEIGHT_G_Y
GENE_G  GENE_Z  WEIGHT_G_Z
GENE_H  GENE_E  WEIGHT_H_E
...
```

- Each row represents an interacting gene-pair information. 
- The first and second columns contains the names of the interacting gene pairs. 
- The third column contains the weight of the edge connecting the gene pairs scaled between [0,1].

<br/><br/>

# Alteration data

Used as in input to `runHITnDRIVE` function. Contains the infomation on genes altered per sample analyzed. The columns in the file must be tab separated.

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

- The first column must have a header name as `SampleID`. This column contains id of the sample or patient analyzed. Please avoid any symbol such as `-` that resembles mathematical operative symbol. If present the CPLEX may treat these entities as mathematical operations sybmols.
- The second column must have a header name as `GeneName`. These genes are those that have any evidence of sequence level or structural alterations such as mutations, copy-number aberrations, in-dels, structural variations, gene-fusions, etc. Note: Gene names containing `-` symbols will be automatically converted to that with non-mathematical symbol that are permitted by CPLEX.
- Note: All `GeneName` present in this file MUST be a subset of genes present in the interaction network. Please remove any genes that are not represented in the interaction network.
- Note: All unique `SampleID` present in this file MUST have one-to-one relation in the expression outlier data file. Please remove any samples that does not have matching expression outlier data.
- More details on how to prepare alterations data from be found under the [Data Preparation Guide](https://github.com/raunakms/hitndriveCPPr/wiki/Data-preparation-guide).
  
<br/><br/>

# Expression Outlier data

Used as in input to `runHITnDRIVE` function. Contains the infomation on expression outlier genes altered per sample analyzed. The columns in the file must be tab separated.

```sh
SampleID    GeneName    Weight
PATIENT_01  GENE_A      0.40
PATIENT_01  GENE_B      0.05
PATIENT_01  GENE_C      0.35
PAITENT_01  GENE_D      0.20
PATIENT_02  GENE_A      0.25
PATIENT_02  GENE_B      0.10
PATIENT_02  GENE_E      0.05      
PATIENT_02  GENE_W      0.30
PATIENT_02  GENE_X      0.30
PATIENT_03  GENE_A      0.06
PATIENT_03  GENE_D      0.17
PATIENT_03  GENE_W      0.46
PATIENT_03  GENE_X      0.24
PATIENT_03  GENE_Y      0.01
PATIENT_03  GENE_Z      0.02
PATIENT_04  GENE_A      0.03      
PATIENT_04  GENE_B      0.05
PATIENT_04  GENE_C      0.20      
PATIENT_04  GENE_F      0.15      
PATIENT_04  GENE_G      0.34      
PATIENT_04  GENE_H      0.03      
PATIENT_04  GENE_X      0.10
PATIENT_04  GENE_Y      0.10
...
```


- The first column must have a header name as `SampleID`. This column contains id of the sample or patient analyzed. Please avoid any symbol such as `-` that resembles mathematical operative symbol. If present the CPLEX may treat these entities as mathematical operations sybmols.
- The second column must have a header name as `GeneName`. These genes are those that are identified as expression outlier genes. Note: Gene names containing `-` symbols will be automatically converted to that with non-mathematical symbol that are permitted by CPLEX.
- The third column must have a header name as `Weight`. This is a numerical weight scaled between [0,1] given to each expression outlier gene. Note: the sum of all expression outlier gene weights for each sample must be equal to 1.
- Note: The expression outlier can be calcluated using either gene microarray, RNA-seq, or Protein expression quantified from Mass spectrometry.
- Note: All `GeneName` present in this file MUST be a subset of genes present in the interaction network. Please remove any genes that are not represented in the interaction network.
- Note: All unique `SampleID` present in this file MUST have one-to-one relation in the expression outlier data file. Please remove any samples that does not have matching alteration data.
- More details on how to prepare expression data from be found under the [Data Preparation Guide](https://github.com/raunakms/hitndriveCPPr/wiki/Data-preparation-guide).
  