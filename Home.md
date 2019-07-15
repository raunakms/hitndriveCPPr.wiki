This wiki provides details of R functions in hitndriverCPPr as well as input data preparation guide for HIT'nDRIVE.

This repository contains R-wrapper functions to execute **HIT'nDRIVE** (<https://github.com/sfu-compbio/hitndrive>) tool. These R functions are specifically designed to work with the *Slurm version 19.05* linux cluster architecture.

If you are working on a different cluster architecture, please change the batch script for cluster job submission ([see here](https://github.com/raunakms/hitndriveCPPr/wiki/Function-Descriptions)) and also refer to <https://github.com/sfu-compbio/hitndrive>.

## Setup
#### System Requirements
- make (version 3.81 or higher)
- g++ (GCC version 4.1.2 or higher)
- IBM ILOG CPLEX Optimization Studio
- R (version 3.5.0 or higher)
- Slurm (version 19.05 or higher) cluster
