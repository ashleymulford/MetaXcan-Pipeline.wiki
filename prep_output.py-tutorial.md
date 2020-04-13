## Usage
This is intended to be called by the main wrapper for analysis after MetaXcan scripts are run. If desired, it may be used separately; to do so follow the instructions below.

To call this directly from the command line:

    python3 prep_output.py <args>

where `<args>` is replaced by the flags detailed below.

## Flags
Below is a list of flags, their usage, and their default values.

| Flag | Description |
| ------------- | -------------- |
| `--assoc_out_dir` | Required. Directory the PrediXcan association output will go into |
| `--multi_out_dir` | Required. Directory the MulTiXcan association output will go into |
| `--out_prefix` | Required. Prefix to add to the output files |
| `--pheno_prefix` | Required if dosage_pipeline was used. Name of the phenotype to be added to the output file names |
| `--pval` | Optional with default value 0.001. Used to specify pval threshold for choosing significant/subset of genes |
| `--gwas` | Optional. Used to specify that gwas_pipeline was used. |


## Input Requirement:
- Important note about output directories: All (S)PrediXcan outputs must be in one directory together. The MulTiXcan output must be in a directory by itself. Please specify these two separate directories with the corresponding flags listed above.

## Example call:

    python3 prep_output.py \
        --assoc_out_dir /home/amulford/metaxcan_pipeline/assoc_ouput/ \
        --multi_out_dir /home/amulford/metaxcan_pipeline/multi_ouput/ \
        --out_prefix YRI \
        --pheno_prefix cape 

## Output
This script outputs two data frames of significant genes. For inputs from dosage_pipeline.py, files will be named:
- out_prefix_pheno_prefix_assoc_sig.txt
- out_prefix_pheno_prefix_multi_sig.txt

For inputs from gwas_pipeline.py, files will be named:
- out_prefix_pheno_prefix_sassoc_sig.txt
- out_prefix_pheno_prefix_smulti_sig.txt

Files are tab-delimited, column names are the same as the pipeline outputs, and rows are sorted in descending order based on p-value