# MetaXcan-Pipeline

This project was compiled by Ashley Mulford and Sam Jaros as a part of Dr. Heather Wheeler's COMP 383 Computational Biology class.

All are part of the Bioinformatics Program at Loyola University Chicago.

## Overview
Genome-Wide Association Studies (GWAS) have become an incredible tool for finding [SNPs](http://wikipedia.org/wiki/Single-nucleotide_polymorphism) associated with a given [phenotype](wikipedia.org/wiki/Phenotype). Transcriptome-Wide Association Studies (TWAS) perform a similar function while only examining the [transcriptome](https://en.wikipedia.org/wiki/Transcriptome). A normal TWAS would require phenotypic observation followed by [RNA sequencing](wikipedia.org/wiki/RNA-Seq) of tissues from across the organism. Though this is possible for small model organisms like [Anoles](anolisevodevo.space), it would be highly difficult to do for Humans.

To remedy this gap, [MetaXcan](https://github.com/hakyimlab/MetaXcan) from the Hakyim Lab at the University of Chicago uses readily available DNA sequencing to predict transcriptome data. MetaXcan estimates the transcriptome using models developed using DNA- and RNA-seq on donors. The most popular dataset is [GTEx](www.gtexportal.org/home) ([download](www.gtexportal.org/home/datasets)) where version 8 contains 54 non-diseased tissue types from nearly 1,000 donors.

MetaXcan is broken down into two steps: prediction and assembly. First, PrediXcan uses genotype data to predict transcript levels in each tissue type. It also runs an association between the measured phenotype and the predicted transcription levels. Then, MultiXcan aggregates predicted expression levels across models to find overall, rather than model-specific, associations between transcript level and phenotype.

MetaXcan can use either [dosage format](zzz.bwh.harvard.edu/plink/dosage.shtml) or [GWAS summary statistics](www.ebi.ac.uk/gwas/docs/methods/summary-statistics). For dosage format, PrediXcan and MultiXcan are used. For GWAS summary statistics, SPrediXcan and SMultiXcan are used.

## Purpose


## System Requirements


## Quick Start