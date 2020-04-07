# pred_pipeline

## Usage
This script is not intended to be called directly by the end-user. It is intended to be called by the main class if the input is detected to be dosage format.

To call this directly from the command line:

    python3 pred_pipeline.py <args>

where `<args>` is replaced by the flags detailed below.

### Example call:

    python3 pred_pipeline.py --db_dir /data/amulford/gtex_v8_mashr/eqtl_dbs/ --mashr
        --scripts_dir /data/amulford/MetaXcan/software/
        --geno_path /data/amulford/genotypes/YRI_pred_dosages.txt.gz --dosage_genotyped
        --sample_path /data/amulford/genotypes/samples.txt
        --out_prefix YRI
        --pheno_path /data/amulford/phenotypes/YRI_cape_bestpheno_noids.txt
        --pheno_col pheno --pheno_prefix cape

## Input
- Model containing `*.db` and `*.txt.gz` files upon which the predictions will be made
- Genotype file in dosage format
- Samples file
- Phenotype file

## Flags
Below is a list of flags, their usage, and their default values.

| Flag | Description | Default |
| ---- | ----------- | ------- |
| `--scripts_dir` | Directory containing the [MetaXcan software](https://github.com/hakyimlab/MetaXcan) |  |
| `--db_dir` | Directory containing the prediction model (`*.db` and `*.txt.gz` files) |  |
| `--mashr` | Used to specify that a mashr model is being used |  |
| `--geno_path` | Path to the genotype file in dosage format `*.txt.gz` |  |
| `--dosage_genotyped` | Used to specify if the dosages are genotypes rather than imputed |  |
| `--sample_path` | Path to the samples file `*.txt` |  |
| `--pheno_path` | Path to the phenotype file |  |
| `--pheno_col` | Name of the column containing phenotype data in the phenotype file |  |
| `--pheno_prefix` | Name of the phenotype to be added to the association output file names |  |
| `--out_prefix` | Prefix to add to the output files |  |

## Output
