--------------------------------
| PHASE 1 -- Environment Setup |
--------------------------------

SelecT has no required positional arguments, as all arguments are identified by flags. Some arguments may not be required but can be used for behavior customization.

The following describes EnviSetuo usage. Arguments which may be omitted are identified by placing the name of the flag in square brackets [], while argument values are signified with ALL_CAPS. The ancestral data location (-adl) is required to be the target, cross, or outgroup population (shown in braces).

Usage: EnviSetup [-h] -tpf TARGET_POP_FILE -xpf CROSS_POP_FILE [-opf OUT_POP_FILE] -mf MAP_FILE [-sc START_CHR] -ec END_CHR -tpn TARGET_POP_NAME -xpn CROSS_POP_NAME -adl {target,cross,out} [-opn OUT_POP_NAME] [-wd WORKING_DIR] [-ws WIN_SIZE]

Additional argument details:
```
  -h,                      --help: show help message and exit.

  -tpf TARGET_POP_FILE,    --target_pop_file TARGET_POP_FILE. Target population input file (.vcf).

  -xpf CROSS_POP_FILE,     --cross_pop_file CROSS_POP_FILE (.vcf). Cross population input file.

  -opf OUT_POP_FILE,       --out_pop_file OUT_POP_FILE (.vcf). Outgroup population input file. If not provided defaults to cross population.

  -mf MAP_FILE,            --map_file MAP_FILE (.vcf). Genetic map input file.

  -sc START_CHR,           --start_chr START_CHR. Starting chromosome number. Must be equal to or greater than 1.

  -ec END_CHR,             --end_chr END_CHR. Ending chromosome number. Must be equal to or greater than starting chromosome number.

  -tpn TARGET_POP_NAME:    --target_pop_name TARGET_POP_NAME. Target population name.

  -xpn CROSS_POP_NAME:     --cross_pop_name CROSS_POP_NAME. Cross population name.

  -adl {target,cross,out}: --anc_data_loc {target,cross,out}. Ancestral data location.

  -opn OUT_POP_NAME:       --out_pop_name OUT_POP_NAME. Outgroup population name. If not included, defaults to cross population.

  -wd WORKING_DIR:         --working_dir WORKING_DIR. Defines the directory where  SelecT will create a new working  directory. If not set, defaults to the current working directory (default: /panfs/pan.fsl.byu.edu/scr/usr/68/jbelyeu/selecT/retestSelecT/chr2_test). 

  -ws WIN_SIZE,            --win_size WIN_SIZE. Window size in megabases. If not included, defaults to 0.5 megabases (default: 0.5)
```

Examples (-Xmx argument to JRE increases Java memory allocation):

java -Xmx[MB]m -jar EnviSetup.jar -tpf TARGET_POP_FILE -xpf CROSS_POP_FILE -mf MAP_FILE -ec END_CHR -tpn TARGET_POP_NAME -xpn CROSS_POP_NAME -adl {target,cross,out}  [-wd WORKING_DIR] [-ws WIN_SIZE]

java -Xmx3000m -jar EnviSetup.jar example/haplegend_data example/map 21 21 CEU YRI \
        --working_dir=example