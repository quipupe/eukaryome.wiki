Welcome to the eukaryome wiki!

**Generate a list file called samples**
```
ls *_L001_R1_001.fastq.gz | cut -f 1-2 -d "_" > samples
```
**Loop for cutadapt**
```
for sample in $(cat samples)
do echo "On sample: $sample"
cutadapt -a ^CYGCGGTAATTCCAGCTC...CRAAGAYGATYAGATACCRT -A ^AYGGTATCTRATCRTCTTYG...GAGCTGGAATTACCGCRG -m 200 -M 300 -o ${sample}_L001
done
```
**Create a file with the QC stats**

```
paste samples <(grep "passing" cutadapt_primer_trimming_stats.txt | cut -f3 -d "(" | tr -d ")") <(grep "filtered" cutadapt_primer_trimming_stats.txt | cut -f3 -d "(" | tr -d ")") > trimmed.stats.txt
```


