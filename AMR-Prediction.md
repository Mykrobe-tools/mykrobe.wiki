This page describes the use of `mykrobe predict` to make AMR predictions on the species supported by mykrobe - at the time of writing these are 
_Mycobacterium tuberculosis_, _Staphylococcus aureus_, and _Shigella sonnei_. You can see the available panels by running:
```
mykrobe panels describe
```
If no panels are installed, then run:
```
mykrobe panels update_metadata
mykrobe panels update_species all
```


When running on _Shigella sonnei_ samples, the output should be post-processed as described at [https://github.com/katholt/sonneityping](https://github.com/katholt/sonneityping).

## Data files

Please note that the first time you run `mykrobe predict` on each species, new files are created in `mykrobe/data/skeletons/`. This means that if you are running more than one sample in parallel, you need to run one sample first to generate those files. Otherwise, it will crash on some of the samples.

## Examples of basic usage

Run on a _Mycobacterium tuberculosis_ sample with one FASTQ file as input, writing the results to a tab-delimited file:
```
mykrobe predict tb sample_name --seq reads.fastq --out out.tsv
```
Replace `sample_name` with the name of your sample - whatever is used here will appear in the output.
Replace `tb` with `staph` or `sonnei` for _Staphylococcus aureus_ or _Shigella sonnei_ samples.

As above, but the input is two gzipped FASTQ files:
```
mykrobe predict tb sample_name --seq reads_1.fastq.gz reads_2.fastq.gz --out out.tsv
```

As above, but the input is a BAM file:
```
mykrobe predict tb sample_name --seq reads.bam --out out.tsv
```

The default output format is TSV, and contains the essential information on the lineage of the sample (Mtb and sonnei only), and the AMR calls. For more detailed output, instead make a JSON file:
```
mykrobe predict tb sample_name --seq reads.fastq --format json --out out.json
```

Make both a JSON and a TSV file, called `out.json` and `out.tsv`:
```
mykrobe predict tb sample_name --seq reads.fastq --format json_and_csv --out out
```

## Important options

### Nanopore data

By default, the assumption is that the input reads are Illumina. If instead you have nanopore data, then use the option `--ont`. Example:
```
mykrobe predict tb sample_name --ont --seq nanopore_reads.fastq --out out.tsv
```

### Minor resistance calls

By default, if a variant call is identified where a significant minority (enough to trigger a heterozygous call) of the reads have the variant, then it triggers a resistance call, reported as a lowercase "r" in the output. An uppercase "R" is used for a normal resistance call where the majority of reads have the variant (homozygous call). Use the option `--ignore_minor_calls` to ignore these minor calls when predicting resistance. Example:
```
mykrobe predict tb sample_name --ignore_minor_calls --seq reads.fastq --out out.tsv
```

### Getting all call information

The default behaviour is to only report detailed call information when it is a non-reference call (and therefore causes a resistance call). For debugging, or other in-depth analysis, it can be useful to see all calls with the `--report_all_calls` option. If the output is in JSON format, this will add information for all calls in the panel into the output. Example:
```
mykrobe predict tb sample_name --report_all_calls --seq reads.fastq --format json --out out.json
```

### Other options

The other options are more advanced, and we do not recommend to use them unless you know what you are doing.




## Output

Please see the [[AMR prediction output page |AMR-prediction-output]] for a description of the output.