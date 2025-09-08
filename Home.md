## Welcome to the EasyAmplicon wiki!

# EasyAmplicon2 PacBio Pipeline Wiki

欢迎来到 **EasyAmplicon2 PacBio Pipeline** Wiki！本 Wiki 提供详细的使用说明和教程，帮助你从原始 PacBio 测序数据到分析结果。

## 页面导航

- [[Pipeline|Pipeline]] : 完整的 PacBio 分析流程（详细 vignettes）
- [[Installation|Installation]] : 环境与依赖安装说明
- [[Troubleshooting|Troubleshooting]] : 常见问题与解决方案
- [[Snakemake|Snakemake]] : 如何将流程封装到 Snakemake 中

# Installation

本页面介绍如何安装 EasyAmplicon2 PacBio Pipeline 所需的依赖环境。

## 1. 基础环境
- Linux 或 WSL2
- Conda/Mamba
- Git
- R (>= 4.1)

## 2. 主要依赖软件
- `usearch` 或 `vsearch`
- `cutadapt`
- `seqkit`
- `csvtk`
- `Rscript` 及相关 R 包
- `muscle` 或 `mafft`
- `fasttree` 或 `iqtree`

## 3. 推荐做法
建议使用 Conda 管理环境，并为不同步骤建立独立的 environment YAML 文件。例如：
- envs/cutadapt.yaml
- envs/vsearch.yaml
- envs/usearch.yaml
- envs/dada2.yaml

# Pipeline

以下是 EasyAmplicon2 PacBio Pipeline 的完整流程说明。

（此处为主 Vignette 的正文内容，包含从数据准备、质控、去冗余/去噪、构建特征表、物种注释、多样性分析、功能预测到进化树构建的详细步骤。）

> 提示：由于篇幅过长，请参考 `Pipeline_vignette.md` 文件获取完整内容。

# Snakemake

本页面介绍如何将 PacBio Pipeline 封装为 Snakemake workflow。

## 基本结构
一个典型的 Snakefile 包含多个 rule，例如：

```python
rule all:
    input:
        "results/ASV_table.tsv",
        "results/taxonomy.tsv"

rule cutadapt:
    input: "temp/all.fq"
    output: "temp/allfilter.fastq"
    shell: "cutadapt -g PRIMER -o {output} {input}"

rule derep:
    input: "temp/allfilter.fastq"
    output: "temp/uniques.fa"
    shell: "vsearch --derep_fulllength {input} --output {output}"
```

## Conda 支持
Snakemake 支持在 rule 中指定 conda 环境，例如：

```python
rule dada2:
    input: "filtered/{sample}.fastq"
    output: "results/{sample}_ASV.tsv"
    conda: "envs/dada2.yaml"
    shell: "Rscript run_dada2.R {input} {output}"
```

# Troubleshooting

本页面记录常见问题及解决方案。

## 1. command not found
- 确认软件是否安装，建议用 conda 或容器运行。

## 2. path null 错误
- 检查输入文件路径是否为空或写错。
- 在 WSL 下请使用 `/mnt/c/...` 格式而不是 `C:\...`。

## 3. CRLF (^M) 问题
- Windows 编辑的文件可能带有 CRLF，需用 `sed -i 's/\r//' file` 清理。

## 4. Failed to publish file
- 出现于 WSL 的 `/mnt/` 挂载目录，建议把工作目录放在 WSL 本地路径 `/home/...`。

## 5. 内存不足
- 在 Nextflow/Snakemake 配置里调低 `memory` 要求，或使用更大内存的机器。

