
# Overview (EasyAmplicon 总览) 

EasyAmplicon 是一个简单易用的扩增子分析流程，支持二代（Illumina）和三代（PacBio、Nanopore）测序数据分析，以及分析结果统计与绘图。

EasyAmplicon is a simple and easy-to-use amplicon analysis workflow that supports analysis of second-generation (Illumina) and third-generation (PacBio, Nanopore) sequencing data, as well as statistics and graphing of analysis results.

##  Quick start (快速开始)

Using Windows 10+ as example:
1. Open RStudio, set termianl as Git Bash (Tools -- Global Options -- Terminal -- New termianls -- Git Bash -- OK)
2. File -- Open File -- EasyAmplicon folder -- pipeline.sh (windows/linux) or pipeline_mac.sh (mac)
3. Setup the work directory(wd), and EasyMicrobiome directory(db), then run each line by click run in top right corner


## 分析流程模块

- [Software and database installation 软件和数据库安装](Install.md)  

- [二代扩增子分析流程](Pipeline_Illumina.md)  
  执行命令：
  ```bash
  bash pipeline.sh
  ```

- [三代 PacBio 数据分析流程](Pipeline_PacBio.md)  
  执行命令：
  ```bash
  bash PacBio_pipeline.sh
  ```

- [三代 Nanopore 数据分析流程](Pipeline_Nanopore.md)  
  执行命令：
  ```bash
  bash Nanopore_pipeline.sh
  ```

- [统计与绘图流程](StatPlots.md)  
  执行命令：
  ```bash
  bash StatPlots.sh
  ```


