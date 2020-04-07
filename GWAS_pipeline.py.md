# GWAS_pipeline

## Usage
This script is not intended to be called directly by the end-user. It is intended to be called by the main class if the input is detected to be a GWAS summary statistic.

To call this directly from the command line:

    python3 GWAS_pipeline.py <args>

where `<args>` is replaced by the flags detailed below.

### Example call:

    python3 GWAS_pipeline.py -s /home/programs/MetaXcan/software
        -d data/models/gtex_v8_elastic_net/eqtl_dbs
        --snp_cov data/models/gtex_v8/gtex_v8_expression_elastic_net_snp_covariance.txt
        -g data/GWAS/ASagrei_toepad_lamella.assoc.txt.gz  

## Input
- Model containing `*.db`, `*.txt.gz`, and `*_covariance.txt` files upon which the predictions will be made
- GWAS summary statistics to use in the predictions
- Column names for the SNPs, p-value, effect allele, non-effect allele, and phenotype data

## Flags
Below is a list of flags, their usage, and their default values. The default values are based on the [GWAS Catalogue's standard format](https://www.ebi.ac.uk/gwas/docs/methods/summary-statistics). All other flags will be passed as given to every loop of `SPrediXcan.py`. Required flags are in bold.

| Flag and Equivalencies | Description | Default |
| ---- | ----------- | ------- |
| **`-d`<br>`--db_dir`** | **Directory containing the prediction model (`*.db` and `*.txt.gz` files)** | **None** |
| **`--snp_cov`** | **`*_covariance.txt` file which comes with the prediction model** | **None** |
| **`-g`<br>`--gwas_path`** | **`.assoc.txt.gz` file to be predicted upon** | **None** |
| `-s`<br>`--scripts_dir` | Directory containing the [MetaXcan software](https://github.com/hakyimlab/MetaXcan) | /MetaXcan/software |
| `-o`<br>`--output` | Directory for output data | Working directory |
| `--snp_col` | Heading for the SNP column in the GWAS summary statistics | variant_id |
| `--effect`<br>`--effect_col` | Heading for the effect allele column in the GWAS summary statistics | effect_allele |
| `--noneffect`<br>`--noneffect_col` | Heading for the non-effect allele column in the GWAS summary statistics | other_allele |
| `--phenotype`<br>`--beta` | Heading for the phenotype column in the GWAS summary statistics | beta |
| `-p`<br>`--p_val` | Heading for the p-value column in the GWAS summary statistics | p_value |
| `--cutoff_threshold` | Threshold of variance eigenvalues when truncating SVD | 0.4 |

## Output
