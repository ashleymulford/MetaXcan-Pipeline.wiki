# MetaXcan_Pipeline
## Overview
A wrapper script for the MetaXcan scripts developed by the Im Lab at University of Chicago.
detailed summary

### Requirement:
For the script to successfully process the outputs from MetaXcan, outputs must be in separate directories and must be the only files in their corresponding directory. To accomplish this, we recommend making the following directories prior to running:

- pred_output (for Predict.py output)
- assoc_output (for PrediXcanAssociation.py output)
- multi_output (for MulTiXcan.py output)
- sassoc_output (for SPrediXcan.py output)
- smulti_output (for SMulTiXcan.py output)

#### To make a new directory use mkdir:
#### For example:
      mkdir pred_output



### Inputs:

### Outputs:

### Flags:


## How to run with test data:

### Test Data:

### Example call with genotype and phenotype input:
    python3 MetaXcan_Pipeline.py \
    --software /data/amulford/MetaXcan/software/ \ 
    --db_dir /data/amulford/gtex_v8_elastic_net/eqtl_dbs/ \ 
    --chrom_anno_path chrom_anno_gtexv8.txt \
    --geno_dir /home/amulford/MetaXcan-Pipeline/ \
    --geno_file_pattern YRI_chr22.txt.gz \
    --sample_path YRI_samples.txt \
    --pheno_path YRI_cape_pheno.txt \
    --pheno_col PHENO_CAPE \
    --pval .0001 \
    --pheno_prefix cape \
    --out_prefix YRI \
    --predi_out_dir pred_out/ \
    --assoc_out_dir assoc_out/ \
    --multi_out_dir multi_out/ 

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


