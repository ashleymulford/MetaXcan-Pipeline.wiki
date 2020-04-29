## Usage
This script is not intended to be called directly by the end-user. It is intended to be called by the main class if the input is detected to be a GWAS summary statistic.

To call this directly from the command line:

    python3 GWAS_pipeline.py <args>

where `<args>` is replaced by the flags detailed below.

## Flags
Below is a list of flags, their usage, and their default values. The default values are based on the [GWAS Catalogue's standard format](https://www.ebi.ac.uk/gwas/docs/methods/summary-statistics). Required flags are in bold.

| Flag and Equivalencies | Description | Default |
| ---- | ----------- | ------- |
| **`-d`, `--db_dir`** | **Directory containing the prediction model (`*.db` and `*.txt.gz` files)** | **None** |
| `--mesa` | Flag for if mesa models are being used. SMulTiXcan.py will not be run. | False |
| **`-s`, `--software`** | **Directory containing the [MetaXcan software](https://github.com/hakyimlab/MetaXcan)** | **None** |
| **`-g`, `--gwas_path`** | **`.assoc.txt.gz` file to be predicted upon** | **None** |
| **`--snp_cov`** | **`*_covariance.txt` file which comes with the prediction model** | **None** |
| **`--out_prefix`** | **Text to be added to the beginning of every output file.** | **None** |
| `--assoc_out_dir` | Directory for SPrediXcan.py output | Working directory |
| `--multi_out_dir` | Directory for SMulTiXcan.py output | Working directory |
| `--snp_col` | Heading for the SNP column in the GWAS summary statistics | variant_id |
| `--effect`, `--effect_col` | Heading for the effect allele column in the GWAS summary statistics | effect_allele |
| `--noneffect`, `--noneffect_col` | Heading for the non-effect allele column in the GWAS summary statistics | other_allele |
| `--phenotype`, `--beta` | Heading for the phenotype column in the GWAS summary statistics | beta |
| `-p`, `--p_val` | Heading for the p-value column in the GWAS summary statistics | p_value |
| `--cutoff_eigen_ratio` | Ratio of eigenvalues to the max eigenvalue, as a threshold to use when truncating SVD components. | 0.4 |
| `--cutoff_condition_number` | Condition number of eigenvalues to use when truncating SVD components. | None |
| `--cutoff_threshold` | Threshold of variance eigenvalues when truncating SVD. | None |
| `--cutoff_trace_ratio` | Ratio of eigenvalues to trace, to use when truncating SVD. | None |

## Input
- Model containing `*.db`, `*.txt.gz`, and `*_covariance.txt` files upon which the predictions will be made
- GWAS summary statistics to use in the predictions
- Column names for the SNPs, p-value, effect allele, non-effect allele, and phenotype data in the GWAS summary statistics if different from those listed in the [GWAS catalog's format](https://www.ebi.ac.uk/gwas/docs/summary-statistics-format).

## Example call

    python3 /home/programs/MetaXcan-Pipeline/GWAS_pipeline.py -s /home/programs/MetaXcan/software
        -d data/models/gtex_v8_elastic_net/eqtl_dbs
        --snp_cov data/models/gtex_v8/gtex_v8_expression_elastic_net_snp_covariance.txt
        -g data/GWAS/ASagrei_toepad_lamella.assoc.txt.gz
        --out_prefix TLamella
        --assoc_out_dir data/GWAS/assoc_out
        --multi_out_dir data/GWAS/multi_out  

## Output

Outputs a series of data frames contain gene associations into specified directories. SPrediXcan.py outputs a comma-delimited file while SMulTiXcan.py outputs a tab-delimited file. These association outputs will contain the following information/column names:

#### SPrediXcan.py output:
- gene: ENSG gene id
- gene_name: name of gene
- zscore: association result for the gene
- effect_size: the association effect size for the gene
- pvalue: p-value of the aforementioned statistic
- var_g: variance of the gene expression
- pred_perf_r2: R2 of tissue model's correlation to gene's measured transcriptome
- pred_perf_pval: pval of tissue model's correlation to gene's measured transcriptome
- pred_perf_qval: qval of tissue model's correlation to gene's measured transcriptome
- n_snps_used: number of snps from GWAS that were used
- n_snps_in_cov: number of snps in covariance matrix
- n_snps_in_model: number of snps in model

#### SMulTiXcan.py output:
- gene: ENSG gene id
- gene_name: name of gene
- pvalue: overall p-value for the gene
- n: number of models the gene is in
- n_indep: number of independent components of variation
- p_i_best: lowest p-value for the gene, in a specific tissue
- t_i_best: tissue model with the lowest p-value for the gene
- p_i_worst: highest p-value for the gene, in a specific tissue
- t_i_worst: tissue model with the highest p-value for the gene
- eigen_max: eigenvalue of the top independent component
- eigen_min: eigenvalue of the last independent component
- eigen_min_kept: eigenvalue of the smallest independent component that was kept
- z_min: minimum z-score of single model associations
- z_max: maximum z-score of single model associations
- z_mean: mean of z-scores
- z_sd: standard deviation of z-scores
- tmi: estimate for number of independent components
- status: reports if an error occurred, will be NA if no error