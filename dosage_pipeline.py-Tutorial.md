## Usage
This is intended to be called by the main wrapper if the input format is raw genotypes and phenotypes. If desired, it may be used separately; to do so follow the instructions below.

To call this directly from the command line:

    python3 dosage_pipeline.py <args>

where `<args>` is replaced by the flags detailed below.

## Flags
Below is a list of flags, their usage, and their default values.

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


## Input Formats:
- PredictDB Model Folder: must contain `*.db` and `*.txt.gz` (covariance) files, prediction are made based on the data in these files.
- Genotype files in dosage format. Must be text not vcf. These are separated by chromosome, i.e. the directory should contain 22 files. Each file must be gzipped. For more information please see:
      https://github.com/hakyimlab/MetaXcan/wiki/Individual-level-PrediXcan:-introduction,-tutorials-and-manual
- Important Note about mashr models: mashr models are defined on hg38, for pipeline to work with mashr models, genotype build must also be hg38. Test data is not in hg38 and will not work with mashr models 
- Important Note about MESA models: only Predict.py and PrediXcanAssociation.py work with MESA models. MulTiXcan cannot be performed with MESA models and this script will not attempt to do so.
- Samples file: a text (not gzipped), tab-delimited file with IDs, cannot have column names.
- Phenotype file: a text, tab-delimited file, must have at least two columns with column names, one of which is the phenotype. Phenotype column cannot have any blanks, must have NA if no pheno for a certain individual


## Example call:

    python3 dosage_pipeline.py \
        --db_dir /data/amulford/gtex_v8_elastic_net/eqtl_dbs/ \
        --scripts_dir /data/amulford/MetaXcan/software/ \
        --geno_dir /data/amulford/doasges/ \
        --geno_file_pattern chr*.txt.gz \
        --sample_path /data/amulford/genotypes/samples.txt \
        --out_prefix YRI \
        --pheno_path /data/amulford/phenotypes/YRI_cape_bestpheno_noids.txt \
        --pheno_col pheno \
        --pheno_prefix cape \
        --pred_out_dir /home/amulford/metaxcan_pipeline/predict_ouput/ \
        --assoc_out_dir /home/amulford/metaxcan_pipeline/assoc_ouput/ \
        --multi_out_dir /home/amulford/metaxcan_pipeline/multi_ouput/

## Output
Outputs a series of data frames into specified directories. Predict.py output is used to generate PrediXcanAssociation.py and MulTiXcan.py association outputs. These association outputs will contain the following information/column names:

###Predict.py output:
- columns with information from samples file (FID/IID); individuals are rows
- one column per gene with the predicted expression level for each individual

### PrediXcanAssociation.py output:
 - gene: ENSG gene id
 - effect: the association effect size for the gene
 - se: standard error calculation 
 - z-score: association result for the gene
 - pvalue: p-value of the aforementioned statistic
 - n_samples: the number of samples/individuals analyzed
 - status: reports if an error occurred, will be NA if no error

### MulTiXcan.py output:
- gene: ENSG gene id
- pvalue: overall p-value for the gene
- n_models: number of models the gene is in
- n_samples: number of samples/individuals analyzed
- p_i_best: lowest p-value for the gene, in a specific tissue
- m_i_best: tissue model with the lowest p-value for the gene
- p_i_worst: highest p-value for the gene, in a specific tissue 
- m_i_worst: tissue model with the highest p-value for the gene 
- status: reports if an error occurred, will be NA if no error