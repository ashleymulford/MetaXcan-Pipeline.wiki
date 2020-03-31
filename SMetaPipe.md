# SMetaXcan

## Usage
This script is not intended to be called directly by the end-user. It is intended to be called by the main class if the input is detected to be a GWAS summary statistic.

To call this directly from the command line:

    bash SMetaPipe.sh <args>

where <args> is replaced by the flags detailed below.

### Example call:

    bash SMetaPipe.sh -s /home/programs/MetaXcan/software -m data/models/gtex_v8/eqtl_dbs /
        --gwas data/GWAS/ASagrei_toepad_lamella.assoc.txt.gz

## Flags
Below is a list of flags, their usage, and their default values. The default values are based on the [GWAS Catalogue's standard format](https://www.ebi.ac.uk/gwas/docs/methods/summary-statistics). All other flags will be passed as given to every loop of `SPrediXcan.py`. Required flags are in bold.

| Flag | Description | Default |
| ---- | ----------- | ------- |
| **`-m`<br>`--model`** | **Directory containing the prediction model (`*.db` and `*.txt.gz` files)** | **None** |
| **`--gwas`** | **`.assoc.txt.gz` file to be predicted upon** | **None** |
| `-s`<br>`--software` | Directory containing the [MetaXcan software](https://github.com/hakyimlab/MetaXcan) | ~/MetaXcan/software |
| `-o`<br>`--output` | Directory for output data | ~ |
| `--snp` | Heading for the SNP column in the GWAS summary statistics | variant_id |
| `--effect` | Heading for the effect allele column in the GWAS summary statistics | effect_allele |
| `--noneffect` | Heading for the non-effect allele column in the GWAS summary statistics | other_allele |
| `--phenotype` | Heading for the phenotype column in the GWAS summary statistics | beta |
| `--p_val` | Heading for the p-value column in the GWAS summary statistics | p_value |

## Output
