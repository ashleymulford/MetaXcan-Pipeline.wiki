## Usage
A wrapper script for the MetaXcan scripts developed by the Im Lab at University of Chicago

### Requirement Prior to Running:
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
- MetaXcan scripts
- prediction models and covariances
- input data
- output directory

If using genotype and phenotype data please provide the following:
- genotype data in dosage format
- samples files containing FID and IID for all individuals
- phenotype data (must contain at least two columns with pheno column specified)
- directories for each output type

If using GWAS summary statistics please provide the following:
- GWAS summary statistics
- SNP covariance file
- if your summary statistics do not use the [GWAS catalog's](https://www.ebi.ac.uk/gwas/docs/summary-statistics-format) headings:
  - name of the SNP column
  - name of the effect allele column
  - name of the non-effect allele column
  - name of the phenotype column
  - name of the p-value column
- directories for each output type

#### Optional:
- p-value threshold for subsetting significance
- not plotting
- cutoff

#### Note about mashr models:
If mashr models are used, the genotype data or gwas summary statistics provided must be in genome build 38. The mashr models are not compatible with any other genome builds and liftover must be performed prior to running this pipeline. The test data provided is in genome build 37. 

#### Note about chromosome/position annotation file provided:
This file was created based on the comprehensive gene annotation GTF file found at https://www.gencodegenes.org/human/. This file contains many genes, but some genes contained in MetaXcan output may not be found within this file. As a result, Manhattan plots only contain genes found within both this annotation file and the MetaXcan output. If the user has a different annotation file they would like to use they may specify that rather than using the provided file.

### Outputs:
#### If genotype and phenotype data were used as the input:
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

#### If GWAS summary statistics were used as the input:
- SPrediXcan.py output: Associations between phenotype and genes in a prediction model; one generated per model
- SMulTiXcan.py output: Overall (rather than model-specific) associations between phenotype and genes; single output file
- Superset of genes from SPrediXcan.py output
- Subset of significant genes from SPrediXcan.py output (across all prediction models)
- Subset of significant genes from SMulTiXcan.py output
- QQ plot of SPrediXcan.py output for the prediction model with the most significant gene hit
- QQ plot of SMulTiXcan.py output
- Manhattan plot of SPrediXcan.py output for the prediction model with the most significant gene hit
- Manhattan plot of SMulTiXcan.py output

#### For more information on MetaXcan output formats, please refer to https://github.com/hakyimlab/MetaXcan/wiki


## Flags
### General flags
**The flags bolded below are required to run either pipeline**
| Flag | Description |
| ---- | ----------- |
| **`-s`, `--software`** | **Directory containing the [MetaXcan software](https://github.com/hakyimlab/MetaXcan).** |
| **`-d`, `--db_dir`** | **Directory containing the prediction models (`*.db` and `*.txt.gz` files).** |
| **`--out_prefix`** | **Prefix to add to the output files.** |
| `--mashr` | Optional. Used to specify that GTEx mashr models are being used. |
| `--mesa` | Optional. Used to specify that MESA models are being used. |
| **`--assoc_out_dir`** | **Directory the PrediXcanAssociation.py/SPrediXcan.py output will go into.** |
| `--multi_out_dir` | Required unless `--mesa` flag is used. Directory the MulTiXcan.py/SMulTiXcan.py association output will go into.|
| `--pval` | Default is 0.05. P-value threshold for significance when subsetting MetaXcan outputs. |
| `--no_plot` | Optional. If specified, no plots will be made. |
| `--chrom_anno_path` | Default is chrom_anno_gtexv8.txt. Path to annotation file containing chromosome and position information for each gene. The correct path must be specified for QQ and Manhattan plots to be made. |
### Dosage Flags
**All of the flags below are required to run the dosage pipeline**
| Flag | Description |
| ---- | ----------- |
|`--geno_dir`| Directory containing genotype files in dosage format. |
| `--geno_file_pattern` | Pattern for how genotype files are named `*.txt.gz` (separated by chromosome, should have consistent naming format). |
| `--sample_path` | Path to the samples file `*.txt`. |
| `--pheno_path` | Path to the phenotype file. |
| `--pheno_col` | Name of the column containing phenotype data in the phenotype file. |
| `--pheno_prefix` | Name of the phenotype to be added to the association output file names. |
| `--pred_out_dir` | Directory the Predict.py output will go into. |
### GWAS Flags
**The flags bolded below are required to run the dosage pipeline**
| Flag | Description |
| ---- | ----------- |
| **`--gwas`** | **Runs SPrediXcan and SMulTiXcan using summary statistics.** |
| **`--gwas_file`** | **File containing the GWAS summary statistics.** |
| **`--snp_cov`** | **File containing the SNP covariance.** |
| `--cutoff_condition_number` | Condition number of eigenvalues to use when truncating SVD components. |
| `--cutoff_eigen_ratio` | Ratio of eigenvalues to the max eigenvalue, as a threshold to use when truncating SVD components. |
| `--cutoff_threshold` | Threshold of variance eigenvalues when truncating SVD. |
| `--cutoff_trace_ratio` | Ratio of eigenvalues to trace, to use when truncating SVD. |
| `--snp_col` | Default is "variant_id". Name of the column containing the SNP IDs. |
| `--effect_col` | Default is "effect_allele". Name of the column containing the effect allele. |
| `--noneffect_col` | Default is "noneffect_alle". Name of the column containing the noneffect allele. |
| `--phenotype_col`,`--beta_col` | Default is "beta". Name of the column containing the phenotype data. |
| `-p`,`--p_val_col` | Default is "p_value". Name of the column containing the p-value. |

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
    python3 /home/user/MetaXan-Pipeline/MetaXcan_Pipeline.py \
    --software /home/user/MetaXcan/software/ \ 
    --db_dir /home/user/gtex_v8_elastic_net/eqtl_dbs/ \ 
    --chrom_anno_path /home/user/MetaXan-Pipeline/chrom_anno_gtexv8.txt \
    --gwas \
    --gwas_file /home/user/MetaXcan-Pipeline/YRI_GWAS_chr22_cape.assoc.txt.gz \
    --snp_cov /home/user/gtex_v8_elastic_net/gtex_v8_expression_elastic_net_snp_smultixcan_covariance.txt \
    --snp_col rs \
    --effect_col allele1 \
    --noneffect_col allele2 \
    --p_val_col p_wald \
    --out_prefix YRI \
    --assoc_out_dir /home/user/sassoc_out/ \
    --multi_out_dir /home/user/smulti_out/ \

## Breakdown of Scripts:
### dosage_pipeline.py
For genotype/phenotype data. Runs Predict.py, PrediXcanAssociation.py, and MulTiXcan.py and outputs corresponding data frames for each script. Loops through prediction models provided. 
For more information about this script, please see the dosage_pipeline.py Tutorial

### GWAS_pipeline.py
For GWAS summary statistics. Run SPrediXcan.py and SMulTiXcan.py and outputs corresponding data frames for each script. Loops through prediction models provided. 
For more information about this script, please see the GWAS_pipeline.py Tutorial

### prep_outputs.py
Processes MetaXcan outputs from either pipeline listed above. Supersets PrediXcanAssociation.py/SPrediXcan.py outputs (one file for all output). Subsets PrediXcanAssociation.py/SPrediXcan.py and MulTiXcan.py/SMulTiXcan.py outputs by p-value threshold (uses either default (p=0.05) or specified value).
For more information about this script, please see the prep_outputs.py Tutorial

### get_qqman_inputs.py
Small python script only for use within the pipeline. Run for all MetaXcan output types. Takes flag inputs from the user and generates a file with a list of inputs to be used in qqman_plots.R.

### qqman_plots.R
Generates QQ and Manhattan plots from all MetaXcan output types. For PrediXcanAssociation.py/SPrediXcan.py output, QQ and Manhattan plots will be made for the prediction model association output with the most significant gene, based on the lowest p-value. For MulTiXcan.py/SMulTiXcan.py output, QQ and Manhattan plots will be made for the entire output data.

### get_pred_plot_inputs.py
Small python script only for use within the pipeline. Only run if phenotype data was provided and Predict.py was run. Takes flag inputs from the user and generates a file with a list of inputs to be used in pred_express_plots.R.

### pred_express_plots.R
Generates predicted expression plots, which plot predicted expression levels against phenotype data for every individual. These plots can only be made if phenotype data was provided and Predict.py was run. Two plots will made by this script: one for the most significant gene hit from PrediXcanAssociation.py and one for the most significant gene hit from MulTiXcan.py. Plots will contain points (one for every individual), density measurements for the distribution of individuals, and a line of best fit as calculated by linear regression. 

