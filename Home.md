
---
title: "EasyAmplicon Wiki"
output: github_document
---

# EasyAmplicon Wiki

EasyAmplicon 是一个简单易用、开源且可复现的扩增子数据分析流程，支持二代（Illumina）和三代（PacBio、Nanopore）测序数据分析，以及分析结果的统计与绘图。

# 快速开始

```bash
git clone https://github.com/baidefeng/EasyAmplicon
cd EasyAmplicon
bash Install.sh
```

运行对应脚本：
- 二代扩增子分析：`bash pipeline.sh`
- 三代 PacBio 数据：`bash PacBio_pipeline.sh`
- 三代 Nanopore 数据：`bash Nanopore_pipeline.sh`
- 统计与绘图：`bash StatPlots.sh`

# 安装依赖（Install.sh）

```bash
wget -c https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -b -f
~/miniconda3/condabin/conda init
source ~/.bashrc
conda config --add channels bioconda
conda config --add channels conda-forge
conda env create -f EasyAmplicon2.yaml
conda activate easyamplicon2
```

# 二代扩增子分析流程（pipeline.sh）

1. 预处理：fastp 质控、KneadData 去宿主  
2. 读长分析：HUMAnN3, MetaPhlAn4, Kraken2+Bracken, LEfSe  
3. 组装分析：MEGAHIT/metaSPAdes, QUAST, 基因预测/去冗余/定量, eggNOG/CAZy/CARD 注释  
4. 分箱分析：MetaWRAP, dRep 去冗余, GTDB-tk 注释  

运行：
```bash
bash pipeline.sh
```

# 三代 PacBio 流程（PacBio_pipeline.sh）

适配 PacBio 长读扩增子数据：质控与剪切, 长读分类与聚类, 注释与功能分析, 可选组装与基因注释  
运行：
```bash
bash PacBio_pipeline.sh
```

# 三代 Nanopore 流程（Nanopore_pipeline.sh）

适配 Nanopore 流程：质控, 分类与聚类, 丰度与功能注释  
运行：
```bash
bash Nanopore_pipeline.sh
```

# 分析结果统计与可视化（StatPlots.sh）

生成多种统计与图表：Alpha/Beta 多样性, 丰度堆叠图/箱式图, STAMP 差异分析, MaAsLin2 火山图, SparCC 网络图, Kraken2/Bracken 多样性图, Rarefaction/Sankey/UpSet/树状图/热图  

运行：
```bash
bash StatPlots.sh
```

# 常见问题 FAQ

- 系统要求：Ubuntu 20.04+ 或 CentOS 7.7+  
- 脚本顺序：Install → pipeline → StatPlots  
- 缺失 R 包：手动安装 CRAN/Bioconductor 包  
- 网络不便：支持国内镜像或预装环境下载  


