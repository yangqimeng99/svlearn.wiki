### This page documents all code information used to compare genotyping performance with SVLearn. The software included in the comparison is [Paragraph](https://github.com/Illumina/paragraph/releases/tag/v2.4a), [GraphTyper2](https://github.com/DecodeGenetics/graphtyper/releases/tag/v2.7.5), [BayesTyper](https://github.com/bioinformatics-centre/BayesTyper/releases/tag/v1.5), and [SVTyper](https://github.com/hall-lab/svtyper/releases/tag/v0.7.1).

### Input files
```
# alignment reference
ref.fasta

# samples short reads
sample1_R1.fastq.gz
sample1_R2.fastq.gz
...

# SV set
ref_sorted_format_filtered_sv.vcf
```

### Mapping
```
# Index
bwa-mem2.avx512bw index ref.fasta

# Reads mapping
bash /software/svlearn/script/bwa_dedup.sh sample1_R1.fastq.gz sample1_R2.fastq.gz ref.fasta sample1

# output BAM: sample1.dedup.sort.bam
```

### Paragraph version 2.4a
```
# depth
mkdir -p ./depth ./manifest
idxdepth -b sample1.dedup.sort.bam -r ref.fasta -o /depth/outname.json --threads 16
echo -e "id\tpath\tdepth\tread length" > ./manifest/sample1.manifest.txt
Depth_ReadsLength=$(awk '{match($0,/],"depth":([0-9]+\.[0-9]+)/,a);match($0,/"read_length":([0-9]+)/,b);print a[1]"\t"b[1]}'  depth/sample1.json)
echo -e "sample1\tsample1.dedup.sort.bam\t${Depth_ReadsLength}" >> ./manifest/sample1.manifest.txt
manifest=./manifest/sample1.manifest.txt
Depth=`cut -f3 ${manifest} | tail -1`
maxDepth=`echo 20*${Depth}/1 | bc`

#genotype
mkdir -p tmp
multigrmpy.py -i ref_sorted_format_filtered_sv.vcf -M ${maxDepth} -m ${manifest} -r ref.fasta -t 16 -o sample1 --scratch-dir tmp
```




