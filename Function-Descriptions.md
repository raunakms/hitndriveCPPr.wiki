# buildGraph

Executes `./buildGraph` C++ command. This command is required only for first installation use. However, if the interaction network is different in subsequenct analysis, this function should be used again with the correct interaction network.

```sh
buildGraph(dir.wrk, batch.name, network.name, file.network)
```

#### Input Parameters:
- `dir.wrk` : path of the working directory which is `../hitndrive/`
- `batch.name` : name of the project directory
- `network.name` : name of the interaction network which will be tagged in the prefix of the output file name. For example: *STRING10*, *HPRD*, *REACTOME*, *KEGG*, etc
- `file.network` : path of the interaction network graph file. 

#### Output:
Output files are generated in `../hitndrive/graph/` directory
- `<network.name>.nodes` : file containing the list of unique nodes of graph
- `<network.name>.graph` : containes graph data structure of the interaction network

#### Data Format:
The interaction network file (`file.network`) must follow the following data structure in tab seperated columns format.

```sh
GENE_A    GENE_B  WEIGHT_A_B
GENE_A    GENE_C  WEIGHT_A_C
GENE_C    GENE_D  WEIGHT_C_D
GENE_A    GENE_D  WEIGHT_A_D
...
```

Each row represents an interacting gene-pair information. The first and second columns contains the names of the interacting gene pairs. The third column contains the weight of the edge connecting the gene pairs scaled between [0,1].

<br/><br/>

# getHTMatrixInversionR

Executes `./getHTMatrixInversion` C++ command to create Hitting Time matrix form the user defined interaction network. This command is required only for first installation use. However, if the interaction network is different in subsequenct analysis, this function should be used again with the correct interaction network. Note: this function should be used after running `buildGraph` function. `getHTMatrixInversionR` uses the output of `buildGraph` function as one if its required input.

```sh
getHTMatrixInversionR(dir.wrk, batch.name, network.name)
```

#### Input Parameters:
- `dir.wrk` : path of the working directory which is `../hitndrive/`
- `batch.name` : name of the project directory
- `network.name` : name of the interaction network which will be tagged in the prefix of the output file name. For example: *STRING10*, *HPRD*, *REACTOME*, *KEGG*, etc

#### Output:
Output file is generated in `../hitndrive/graph/` directory
- `<network.name>.ht` : file containing hitting time matrix values

<br/><br/>

# runHITnDRIVE

Executes `./hitndrive` C++ command to generate CPLEX ILP (.lp) files. This command also help parse the output solution file from CPLEX to fetch the final set of driver genes. However, this command does not run CPLEX. To run CPLEX a standard cluster job submission protocol should be followed.

```sh
runHITnDRIVE(dir.wrk, batch.name, output.name, network.name, 
            filename.alteration, filename.outlier, 
            alpha, beta, gamma, 
            file.seed.genes, generateILP)
```

#### Input Parameters:
- `dir.wrk` : path of the working directory which is `../hitndrive/`
- `batch.name` : name of the project directory
- `output.name` : name of the analysis which will be tagged in the prefix of the output file names
- `network.name` : name of the interaction network which will be tagged in the prefix of the output file name. For example: *STRING10*, *HPRD*, *REACTOME*, *KEGG*, etc
- `file.alteration` : path of the input alteration file
- `file.outlier` : path of the input expression outlier file
- `alpha` : HIT'nDRIVE parameter; a vector containing the fraction of total expression outlier genes in all patients to be covered; expessed in value between [0,1]. Note: alpha >= beta 
- `beta` : HIT'nDRIVE parameter; a vector containing the fraction of expression outlier genes per patient to be covered; expessed in value between [0,1]: Note: alpha >= beta 
- `gamma` :  HIT'nDRIVE parameter; a vector containing the fraction of total influence exerted by the driver gene to the expression outlier genes it covers; expessed in value between [0,1] 
- `file.seed.genes` : path of file containing the list of seed genes which forces ILP to select the seed gene as a driver gene. Note: this is not a part of original HIT'nDRIVE formulation. But used as an internal control for experimental purpose only. Defaults to `"NULL"`. This parameter should be left to `"NULL"` to get the HIT'nDRIVE driver genes.
- `generateILP`: logical. If `TRUE`, generates ILP (.lp) files which are input to CPLEX. If `FALSE`, parses the output solution files generated from CPLEX to fetch final sets of driver genes.

#### Output:
Output files are generated in `../hitndrive/analysis/<batch.name>/` directory
- `hitndrive_params.tsv` : file containing HIT'nDRIVE input parameters combination. Each combination of HIT'nDRIVE parameters - `alpha`, `beta`, and `gamma` corresponds to the number represetnted as `_xx` in the output filenames described below.
- `<output.name>_xx.bip` :  file containing bipartite graph of altered genes and expression outlier genes
- `<output.name>_xx.drivers` : file containing the solution driver genes for the particular parameter combination
- `<output.name>_xx.log` : log file
- `<output.name>_xx.lp` : CPLEX input file
- `<output.name>_xx.sol` : CPLEX output solution file
- `<output.name>_xx.stat.alterations` : file containing alteration gene statistics
- `<output.name>_xx.stat.outliers` : file containing expression outlier gene statistics
- `<output.name>_solution_driver_genes.tsv` : file containing driver genes per HIT'nDRIVE parameter combination
- `<output.name>_patient_specific_driver_genes.tsv` : file containing driver genes per patient sample per HIT'nDRIVE parameter combination

The following scripts are generated in `../hitndrive/analysis/<batch.name>/scripts/` directory
- `<output.name>_xx.sh` : batch script for job submission in slurm cluster. You many also change the values of different arguments in the batch script as required or change the argument values in `get.slurm` function in the `hitndriveCPP_main.R` script. If you are working on a different cluster architecture, please change the batch script and also refer to <https://github.com/sfu-compbio/hitndrive>.
- `main.sh` : bash script for batch job submission in slurm cluster. Usefull if you have multiple combinations of HIT'nDRIVE parameters - `alpha`, `beta`, and `gamma`


#### Example:
```sh
# GENERATE ILP FILES ---
runHITnDRIVE(dir.wrk, batch.name, output.name, network.name, 
            filename.alteration, filename.outlier, 
            alpha, beta, gamma, 
            file.seed.genes, generateILP=TRUE)

# THEN SUBMIT YOUR JOB(s) IN SLURM CLUSTER MACHINE TO RUN CPLEX ILP SOLVER ---
$ sbatch [../analysis/<batch.name>/scripts/main.sh]

# AFTER YOU HAVE OBTAINED SOLUTION FILES FROM CPLEX, RUN THIS TO GET FINAL DRIVER GENES ---
runHITnDRIVE(dir.wrk, batch.name, output.name, network.name, 
            filename.alteration, filename.outlier, 
            alpha, beta, gamma, 
            file.seed.genes, generateILP=FALSE)
```
