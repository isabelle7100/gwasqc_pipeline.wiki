Steps 01-03 can use a wrapper script, rather than running each step individually like 00 (which I didn't make with argparser). In this example, step 03 is ryan's original code from the last time he ran this script, so far i'm not doing that step yet until i see how output from 01 and 02 go

--bfile flag: in step 01, files 05filtered_HWE.bed/bim/fam are output. in step 02, those are input, and 05filtered_HWE.hwe is output

--output flag: directory where you'd like to send all your QC folders - will be folder hierarchy

```{r}
/home/isabelle/gwasqc_pipeline/shellscripts/01MissingnessFiltering \
        -b /home/isabelle/METS/bedfiles/2023-07-26_platesA1A2B1B2 \
        -o /home/isabelle/METS/qc_steps/
/home/isabelle/gwasqc_pipeline/shellscripts/02RelatednessFiltering \
        -b /home/isabelle/METS/qc_steps/missingness_hwe_steps/05filtered_HWE \
        -o /home/isabelle/METS/qc_steps/ \
        --rel 0.1
/home/ryan/gwasqc_pipeline/shellscripts/03MergeHapMap \
        -b /home/ryan/topmed/gwas_qc/${pop}/WG/relatedness_steps/04LD_pruned \
        -h /home/ryan/HAPMAP3_hg19/hg38/topmedid_format \
        -o /home/ryan/topmed/gwas_qc/${pop}/WG/hg18
```

