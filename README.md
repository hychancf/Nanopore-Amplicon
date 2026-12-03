# Nanopore-Amplicon
A Linux command-line pipeline for analyzing Oxford Nanopore amplicon sequencing data

# Workflow

1. Quality control (NanoPlot)
2. Read filtering (chopper)
3. Import reads into QIIME 2
4. Dereplication
5. OTU clustering
6. Chimera removal
7. Consensus polishing (Racon)



#Requirements
Before you start, make sure the following tools are installed:
- [NanoPlot](https://github.com/wdecoster/NanoPlot)
- [chopper](https://github.com/wdecoster/chopper)
- [QIIME 2](https://qiime2.org/) (tested with version 2024.10)
- [minimap2](https://github.com/lh3/minimap2)
- [Racon](https://github.com/lbcb-sci/racon)



1. Quality Control
   Read quality is assessed using NanoPlot. For a full list of available parameters, see the https://github.com/wdecoster/nanoplot .
```
NanoPlot --fastq *.gz -t 70 --maxlength 40000 --plots hex dot kde -o nanoplot
```

2. Sequence filtering
   Low-quality and short reads are removed using [chopper](https://github.com/wdecoster/chopper). Here, reads shorter than 1,200 bp or with an average quality score below Q20 are discarded.
```
chopper -l 1200 -q 20 --threads 70 -i <IN .gz> | gzip > <OU .gz>
```

3. Generate draft sequence
   Filtered single-end reads are imported into [QIIME 2](https://qiime2.org/) using a manifest file, which maps each sample ID to its FASTQ file.
```
qiime tools import --type 'SampleData[SequencesWithQuality]' --input-path manifest_filtering --output-path single-end-demux.qza --input-format SingleEndFastqManifestPhred33V2
```

4. Dereplicate sequence data and create a feature table and feature representative sequences
   Sequences are dereplicated to create a feature table and representative sequences. See [vsearch dereplicate-sequences](https://docs.qiime2.org/2024.10/plugins/available/vsearch/dereplicate-sequences/).
```
qiime vsearch dereplicate-sequences --i-sequences single-end-demux.qza --p-no-derep-prefix --o-dereplicated-table table.qza --o-dereplicated-sequences rep-seqs.qza
```

5. Generate draft OTU
Features are clustered de novo into OTUs at 97% identity. See [vsearch cluster-features-de-novo](https://docs.qiime2.org/2024.10/plugins/available/vsearch/cluster-features-de-novo/).
Note: If you have a reference database, you can use `cluster-features-closed-reference` instead.
```
qiime vsearch cluster-features-de-novo --i-table table.qza --i-sequences rep-seqs.qza --p-perc-identity <0-100> --o-clustered-table table-97.qza --o-clustered-sequences rep-seqs-97.qza --p-threads 70
```

6. Remove chimeric feature sequences
   Chimeric sequences are identified de novo. See [vsearch uchime-denovo](https://docs.qiime2.org/2024.10/plugins/available/vsearch/uchime-denovo/).
```
qiime vsearch uchime-denovo --i-table table-97.qza --i-sequences rep-seqs-97.qza --output-dir uchime-denovo-out
```

7. Polishing and de-redundancy
   The OTU representative sequences are polished with three rounds of [Racon](https://github.com/lbcb-sci/racon), using the filtered reads.
   Export the non-chimeric sequences to FASTA (this creates `dna-sequences.fasta`)
   Combine all filtered reads into one file:
```
cat ./chopper_fq/*gz > fq_for_racon.fq.gz
```

   Run three rounds of polishing. Each round maps the reads to the current draft with minimap2 and then polishes it with Racon
```
racon <sequences> <overlaps> <target sequences>
```

   
