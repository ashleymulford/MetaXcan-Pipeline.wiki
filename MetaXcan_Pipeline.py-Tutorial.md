# MetaXcan_Pipeline
## Overview
A wrapper script for the MetaXcan scripts developed by the Im Lab at University of Chicago.
detailed summary

### Requirement:
For the script to successfully process the outputs from MetaXcan, outputs must be in separate directories and must be the only files in their corresponding directory. To accomplish this, we recommend making the following directories within your working directory prior to running:

- pred_output (for Predict.py output)
- assoc_output (for PrediXcanAssociation.py output)
- multi_output (for MulTiXcan.py output)
- sassoc_output (for SPrediXcan.py output)
- smulti_output (for SMulTiXcan.py output)

#### To make a new directory use mkdir:
#### For example:
      mkdir pred_output
This will create an empty directory for the corresponding output files to go into once MetaXcan_Pipeline.py is run. Please specify the directories created beforehand using the corresponding flags listed below. If separate directories are not specified for each output type, the pipeline will produce all outputs from MetaXcan, but subsetting for significance and plotting will not be possible. 

### Inputs:
#### Required:
Always required:
- MetaXcan scripts
- Prediction models and covariances
- input data
- output directory

If using genotype and phenotype data please provide the following:
- genotype data in dosage format
- samples files containing FID and IID for all individuals
- phenotype data (must contain at least two columns with pheno column specified)
- directories for each output type

If using GWAS summary statistics please provide the following:
- 
- 


#### Optional:
- p-value threshold for subsetting significance
- not plotting



### Outputs:
If genotype and phenotype data were used as the input:
- Predict.py output: Predicted expression levels for every individual and gene in a prediction model; one generated per model
- PrediXcanAssociation.py output: Associations between phenotype and genes in a prediction model; one generated per model
- MulTiXcan.py output: Overall (rather than model-specific) associations between phenotype and genes; single output file
- Superset of genes from PrediXcanAssociation.py output
- Subset of significant genes from PrediXcanAssociation.py output (across all prediction models)
- Subset of significant genes from MulTiXcan.py output
- QQ plot of PrediXcanAssociation.py output for the prediction model with the most significant gene hit
- QQ plot of MulTiXcan.py output
- Manhattan plot of PrediXcanAssociation.py output for the prediction model with the most significant gene hit
- Manhattan plot of MulTiXcan.py output
- Predicted Expression plot for the most significant gene from PrediXcanAssociation.py output
- Predicted Expression plot for the most significant gene from MulTiXcan.py output

If GWAS summary statistics were used as the input:
- SPrediXcan.py output: Associations between phenotype and genes in a prediction model; one generated per model
- SMulTiXcan.py output: Overall (rather than model-specific) associations between phenotype and genes; single output file
- Superset of genes from SPrediXcan.py output
- Subset of significant genes from SPrediXcan.py output (across all prediction models)
- Subset of significant genes from SMulTiXcan.py output
- QQ plot of SPrediXcan.py output for the prediction model with the most significant gene hit
- QQ plot of SMulTiXcan.py output
- Manhattan plot of SPrediXcan.py output for the prediction model with the most significant gene hit
- Manhattan plot of SMulTiXcan.py output

For more information on MetaXcan output formats, please refer to https://github.com/hakyimlab/MetaXcan/wiki


### Flags:

| Flag | Description |
| ------------- | -------------- |
| `--scripts_dir` | Required. Directory containing the [MetaXcan software](https://github.com/hakyimlab/MetaXcan) |
| `--db_dir` | Required. Directory containing the prediction models (`*.db` and `*.txt.gz` files) |
| `--mashr` | Optional. Used to specify that mashr models are being used. Do not use for elastic net models. |
| `--mesa` | Optional. Used to specify that a mesa models are being used. |
| `--geno_dir` | Required. Directory containing dosage format genotype files |
| `--geno_file_pattern` | Required. Pattern for how genotype files are named `*.txt.gz` (separated by chromosome, should have consistent naming format) |
| `--sample_path` | Required. Path to the samples file `*.txt` |
| `--pheno_path` | Required. Path to the phenotype file |
| `--pheno_col` | Required. Name of the column containing phenotype data in the phenotype file |
| `--pheno_prefix` | Required. Name of the phenotype to be added to the association output file names |
| `--out_prefix` | Required. Prefix to add to the output files |
| `--pred_out_dir` | Required. Directory the prediction output will go into |
| `--assoc_out_dir` | Required. Directory the PrediXcan association output will go into |
| `--multi_out_dir` | Required. Directory the MulTiXcan association output will go into |







## How to run with test data:

### Example call with genotype and phenotype input:
    python3 /home/user/MetaXan-Pipeline/MetaXcan_Pipeline.py \
    --software /home/user/MetaXcan/software/ \ 
    --db_dir /home/user/gtex_v8_elastic_net/eqtl_dbs/ \ 
    --chrom_anno_path /home/user/MetaXan-Pipeline/chrom_anno_gtexv8.txt \
    --geno_dir /home/user/MetaXcan-Pipeline/ \
    --geno_file_pattern YRI_chr22.txt.gz \
    --sample_path /home/user/MetaXan-Pipeline/YRI_samples.txt \
    --pheno_path /home/user/MetaXan-Pipeline/YRI_cape_pheno.txt \
    --pheno_col PHENO_CAPE \
    --pheno_prefix cape \
    --out_prefix YRI \
    --predi_out_dir /home/user/pred_out/ \
    --assoc_out_dir /home/user/assoc_out/ \
    --multi_out_dir /home/user/multi_out/ 

### Example call with GWAS summary statistics input:



## Breakdown of Scripts:
### dosage_pipeline.py
brief summary
For more information about this script, please see dosage_pipeline.py Tutorial

### GWAS_pipeline.py
brief summary
For more information about this script, please see GWAS_pipeline.py Tutorial

### prep_outputs.py
brief summary
For more information about this script, please see prep_outputs.py Tutorial

### get_pred_plot_inputs.py
detailed summary

### qqman_plots.R
detailed summary

### get_qqman_inputs.py
detailed summary

### pred_express_plots.R
detailed summary


