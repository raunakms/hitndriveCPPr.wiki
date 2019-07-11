# buildGraph

Executes `./buildGraph` C++ command. This command is required only for first installation use. However, if the interaction network is different in subsequenct analysis, this function should be used again with the correct interaction network.

```sh
buildGraph(dir.wrk, batch.name, network.name, file.network)
```

#### Input Parameters:
- `dir.wrk` : Path of the working directory which is `../hitndrive/`
- `batch.name` : name of the project directory
- `network.name` : name of the interaction network which will be tagged in the output file name. For example: *STRING10*, *HPRD*, *REACTOME*, *KEGG*, etc
- `file.network` : path of the interaction network graph file. 

#### Output:
- Output files will be generated within `../hitndrive/graph/` directory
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

The first and second columns contains the names of the interacting gene pairs. The third column contains the weight of the edge connecting the gene pairs scaled between [0,1].

<br/><br/>

# getHTMatrixInversionR

Executes `./getHTMatrixInversion` C++ command to create Hitting Time matrix form the user defined interaction network. This command is required only for first installation use. However, if the interaction network is different in subsequenct analysis, this function should be used again with the correct interaction network. Note: this function should be used after running `buildGraph` function. t `getHTMatrixInversionR` uses the output of `buildGraph` function as one if its required input.

```sh
getHTMatrixInversionR(dir.wrk, batch.name, network.name)
```

#### Input Parameters:
- `dir.wrk` : Path of the working directory which is `../hitndrive/`
- `batch.name` : name of the project directory
- `network.name` : name of the interaction network which will be tagged in the output file name. For example: *STRING10*, *HPRD*, *REACTOME*, *KEGG*, etc

#### Output:
- Output files will be generated within `../hitndrive/graph/` directory
- `<network.name>.ht` : file containing hitting time matrix values

<br/><br/>
