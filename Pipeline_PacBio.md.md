# EasyAmplicon 2 PacBio Pipeline

This pipeline processes full-length amplicon sequencing data (e.g. 16S from PacBio) to produce curated feature tables (OTUs or ASVs), taxonomic annotations, and diversity analyses. It uses command-line tools (USEARCH, VSEARCH, Cutadapt, seqkit) under a Bash/Conda environment, with helper R scripts for metadata and filtering. The main steps are outlined below.

## 1. Setup and Input Data

- **Working directory and environment:**  
  ```bash
  wd=/c/EasyAmplicon2
  db=/c/EasyMicrobiome
  PATH=$PATH:${db}/win
  cd ${wd}
  ```
  Activate the Conda environment: `conda activate easyAmplicon2`.

- **Metadata:** Prepare `result/metadata.txt` with at least `SampleID` and `Description`. Remove Windows carriage returns if needed:  
  ```bash
  sed -i 's/\r//' result/metadata.txt
  ```

- **Sequencing reads:** Place raw PacBio reads in `seq/`. Summarize with:  
  ```bash
  seqkit stat seq/*.fastq > result/seqkit.txt
  ```

- **Reference databases:** Ensure 16S reference databases (e.g., SILVA) are available and uncompressed.

## 2. Read Merging and Renaming

```bash
for i in $(cut -f1 result/metadata.txt | tail -n+2); do
  usearch -fastx_relabel seq/${i}.fastq -fastqout temp/${i}.merged.fastq -prefix ${i}.
done
cat temp/*.merged.fastq > temp/all.fq
```

## 3. Primer Trimming and Quality Filtering

- **Primer removal with Cutadapt:**  
```bash
cutadapt -g "AGRGTTYGATYMTGGCTCAG...RGYTACCTTGTTACGACTT" \
         --error-rate=0.1 -j 10 --discard-untrimmed \
         -o temp/allfilter.fastq temp/all.fq
```

- **Length filtering with VSEARCH:**  
```bash
vsearch --fastx_filter temp/allfilter.fastq \
        --fastq_minlen 1200 --fastq_maxlen 1800 \
        --fastaout temp/filtered.fa --fastq_qmax 93
```

## 4. Dereplication and Clustering/Denoising

- **Dereplication:**  
```bash
vsearch --derep_fulllength temp/filtered.fa --fasta_width 0 \
        --sizeout --relabel Uni_ --minuniquesize 2 \
        --threads 8 --output temp/uniques.fa
```

- **OTU clustering (97%) or ASV denoising (UNOISE3):**  
```bash
usearch -cluster_otus temp/uniques.fa -minsize 2 -otus temp/otus.fa -relabel OTU_
# or
usearch -unoise3 temp/uniques.fa -minsize 2 -zotus temp/zotus.fa
sed 's/Zotu/ASV_/g' temp/zotus.fa > temp/otus.fa
```

## 5. Feature Table Generation and Filtering

```bash
vsearch --usearch_global temp/filtered.fa --db result/raw/otus.fa \
        --id 0.97 --threads 4 --otutabout result/raw/otutab.txt
```

- Remove chloroplasts/mitochondria (optional) using SINTAX classifier and `otutab_filter_nonBac.R`.

## 6. Alpha and Beta Diversity

- **Rarefaction:**  
```bash
Rscript ${db}/script/otutab_rare.R --input result/otutab.txt --depth 327 --seed 1 \
  --normalize result/otutab_rare.txt --output result/alpha/vegan.txt
```

- **Alpha diversity:**  
```bash
usearch -alpha_div result/otutab_rare.txt -output result/alpha/alpha.txt
```

- **Beta diversity:**  
```bash
usearch -cluster_agg result/otus.fa -treeout result/otus.tree
usearch -beta_div result/otutab_rare.txt -tree result/otus.tree -filename_prefix result/beta/
```

## 7. Taxonomic Summaries

- **OTU-to-taxon map:**  
```bash
cut -f1,4 result/otus.sintax | sed 's/\td/\tk/;s/:/__ /g;s/,/;/g;s/"//g' > result/taxonomy2.txt
```

- **Taxonomic counts:**  
```bash
usearch -sintax_summary result/otus.sintax -otutabin result/otutab_rare.txt -rank p -output result/tax/sum_p.txt
```

## 8. Reference-Based Quantification (Optional, PICRUSt2)

```bash
mkdir -p result/gg
usearch -otutab temp/filtered.fa -otus ${db}/gg/97_otus.fa -otutabout result/gg/otutab.txt -threads 4
```

- **PICRUSt2 pipeline:**  
```bash
picrust2_pipeline.py -s result/otus.fa -i result/otutab.txt -o result/picrust2/out -p 8
```

## 9. Phylogenetic Tree of Selected Features

1. Extract selected OTUs:  
```bash
usearch -fastx_getseqs result/otus.fa -labels selected_otus.txt -fastaout selected_otus.fa
```

2. Align sequences with MUSCLE:  
```bash
muscle -in selected_otus.fa -out otus_aligned.fas
```

3. Build tree with FastTree or IQ-TREE:  
```bash
fasttree -gtr -nt otus_aligned.fas > otus.nwk
# or
iqtree -s otus_aligned.fas -bb 1000 -alrt 1000 -nt AUTO -pre iqtree/otus
```

4. Visualize in iTOL or ETE.

---

**References:**

使用此脚本，请引用下文：

If used this script, please cited:

Yong-Xin Liu, Lei Chen, Tengfei Ma, Xiaofang Li, Maosheng Zheng, Xin Zhou, Liang Chen, Xubo Qian, Jiao Xi, Hongye Lu, Huiluo Cao, Xiaoya Ma, Bian Bian, Pengfan Zhang, Jiqiu Wu, Ren-You Gan, Baolei Jia, Linyang Sun, Zhicheng Ju, Yunyun Gao, Tao Wen, Tong Chen. 2023. EasyAmplicon: An easy-to-use, open-source, reproducible, and community-based pipeline for amplicon data analysis in microbiome research. iMeta 2: e83. https://doi.org/10.1002/imt2.83

