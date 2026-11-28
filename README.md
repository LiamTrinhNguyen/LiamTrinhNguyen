<p align="center">
  <img src="assets/logo.png" alt="Liam TrinhNguyen Logo" width="100%"/>
</p>

<h3 align="center">APHL-CDC Public Health Laboratory Fellow (2025–2027) | Data Scientist & Bioinformatician</h3>

<p align="center">
  <a href="https://github.com/LiamTrinhNguyen"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/liam-trinhnguyen-0a19a9162/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

<div align="center">

### About Me

Accomplished Data Scientist with an M.S. in Bioinformatics & Computational Biology and a track record of architecting reproducible, research-scale data pipelines. Expert in bridging the gap between ambiguous research questions and production-grade technical solutions through rigorous statistical analysis, ML-based imputation, and large-scale NGS data processing. Proven ability to optimize development workflows, lead cross-disciplinary collaborations, and maintain high standards for validation — from high-throughput genomic sequencing experiments to longitudinal environmental monitoring.

On the genomics side, **[ngs-variant-calling](https://github.com/LiamTrinhNguyen/ngs-variant-calling)** takes bacterial and viral sequencing reads from raw FASTQ (or an SRA accession) to an interactive results dashboard. It runs as an interactive script, a **Snakemake** workflow or a **Nextflow** pipeline, all with the same settings and the same results. It checks samples for contamination and mixed infections before alignment, flags weak calls instead of deleting them, and tests the calls with R statistics.

Also ships interactive products. **Ladybug Ludo** is a finished cross-platform game, built in TypeScript and React and prepared for the Apple App Store: a 3–10 player ladybug race with exact-distance rules, Wild items, and phone-to-phone play. Play it at [ludo-delux.vercel.app](https://ludo-delux.vercel.app). It runs on Vercel and stores temporary room data in Neon Postgres. The source stays private.

---

### Professional Experience

**APHL-CDC Public Health Laboratory Fellow**  
*Wisconsin State Laboratory of Hygiene (WSLH), University of Wisconsin–Madison*  
**2025 – 2027**

- **Automated Preliminary Review (APR)** — Python package automating SOP-300 for high-risk sample review with built-in visualizations and version control.
- **NADP TDep Measurement-Model Fusion (MMF)** — Developing production-grade application fusing CASTNET/NTN observations with CMAQ and PRISM models (Virtual NADP Fall 2025 Business Meeting).
- **Dual FFT & ACF Analysis** — Research on persistent seasonal cycles in wet and dry deposition chemistry (NADP 2026 Symposium).

---

### Featured Projects

| Project | Description | Repository |
|---------|-------------|----------|
| Automated Preliminary Review (APR) | Rule-based high-risk sample review automation (SOP-300) | [data_prelim](https://github.com/LiamTrinhNguyen/nadp_data_prelim) |
| NADP TDep Model Fusion | Measurement-Model Fusion pipeline for deposition mapping | [nadp_tdep](https://github.com/LiamTrinhNguyen/nadp_tdep) |
| Dual FFT-ACF Periodicity Analysis | Persistent cycle detection in environmental data | NADP 2026 |
| Automated NGS Variant Calling (bacteria & viruses) | SRA/FASTQ -> fastp -> contamination screen -> BWA-MEM -> BCFtools (haploid) -> SnpEff -> QUAL/DP/AF filter -> R statistics -> HTML dashboard. Runs as a script, Snakemake or Nextflow | [ngs-variant-calling](https://github.com/LiamTrinhNguyen/ngs-variant-calling) |
| NCBI Proteomics Fetcher & Analysis | Automated proteomics workflow with in-silico digestion | [ncbi-proteomics-fetcher](https://github.com/LiamTrinhNguyen/ncbi-proteomics-fetcher) |
| Ladybug Ludo| Cross-platform ladybug race for 3–10 players. Live on Vercel. Temporary room data on the Neon Console. Source is private. Apple App Store submission. | [Play](https://ludo-delux.vercel.app) |

---

### Visual Demo

| Name | Description | DEMO | Suggestion |
|-----------|-------------|------------|------------|
| **GIS_TDEP** | Collects site IDs from CASTNET / NTN networks and provides interactive GIS mapping, statistical analysis, and FFT/ACF trend detection of wet & dry deposition data | [GIS_TDEP](https://liamtrinhnguyen.github.io/GIS_TDEP/) | [Ideas/Suggest](https://github.com/LiamTrinhNguyen/GIS_TDEP/issues) |
| **NGS Variant Calling** | Results dashboard from a sample run: QC, reference screen, coverage, filters, variant table and R statistics | [RUN](https://liamtrinhnguyen.github.io/ngs-variant-calling/) | [Ideas/Suggest](https://github.com/LiamTrinhNguyen/ngs-variant-calling/issues) |
| **Ladybug Ludo** | Ladybug race. Boards for 3–10 players, 20-second turns, exact-distance kicks, Wild rocket / black hole / golden die / suffer. Postgres managed in the Neon Console. Built for iPhone and the App Store. | [Play](https://ludo-delux.vercel.app) | [Ideas/Suggest](https://github.com/LiamTrinhNguyen/LiamTrinhNguyen/issues) |

---

### Tech Stack

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

**Data Science & Analysis**  
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-4A90E2?style=flat&logo=polars&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)

**Product & App**  
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Neon](https://img.shields.io/badge/Neon%20Console-00E699?style=flat&logo=neon&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat&logo=webrtc&logoColor=white)
![iOS](https://img.shields.io/badge/App%20Store-0D96F6?style=flat&logo=appstore&logoColor=white)

**Bioinformatics**  
![NCBI](https://img.shields.io/badge/NCBI-4B0082?style=flat)
![ENA](https://img.shields.io/badge/ENA-4B0082?style=flat)
![Biopython](https://img.shields.io/badge/Biopython-4B0082?style=flat)
![fastp](https://img.shields.io/badge/fastp-FF69B4?style=flat)
![BWA-MEM](https://img.shields.io/badge/BWA-4B0082?style=flat)
![SAMtools](https://img.shields.io/badge/SAMtools-4B0082?style=flat)
![BCFtools](https://img.shields.io/badge/BCFtools-8B4513?style=flat)
![SnpEff](https://img.shields.io/badge/SnpEff-228B22?style=flat)
![Kraken2](https://img.shields.io/badge/Kraken2%20%2B%20Bracken-8B4513?style=flat)
![Bioconda](https://img.shields.io/badge/Bioconda-44A833?style=flat)

**Workflow Managers**  
![Snakemake](https://img.shields.io/badge/Snakemake-039475?style=flat)
![Nextflow](https://img.shields.io/badge/Nextflow-0DC09D?style=flat)

**Tools & Infrastructure**  
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=github-actions&logoColor=white)
![Conda](https://img.shields.io/badge/Conda-44A833?style=flat&logo=conda-forge&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![ArcGIS Pro](https://img.shields.io/badge/ArcGIS-FF0000?style=flat&logo=esri&logoColor=white)
![SQL Server](https://img.shields.io/badge/Microsoft%20SQL%20Server-CC2927?style=flat&logo=microsoft-sql-server&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Codespaces](https://img.shields.io/badge/GitHub%20Codespaces-181717?style=flat&logo=github&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat&logo=anthropic&logoColor=white)

**Visualization & Reporting**  
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)
![Seaborn](https://img.shields.io/badge/Seaborn-4A90E2?style=flat)
![Geopandas](https://img.shields.io/badge/Geopandas-4A90E2?style=flat)
![R Markdown](https://img.shields.io/badge/R%20Markdown-276DC3?style=flat&logo=r&logoColor=white)

---

### Selected Publications & Presentations

- **Dual FFT and ACF Analysis Reveals Persistent Annual and Semi-Annual Cycles in Both Wet and Dry Deposition Chemistry Across U.S. Monitoring Networks** — NADP 2026 Scientific Symposium
- **TDep Annual Report 2024–2025** — [Download PDF](https://nadp.slh.wisc.edu/wp-content/uploads/2026/03/TDepAnnualReport2024-2025.pdf)
- **2026 TDep Poster Session** — [View Poster](https://nadp.slh.wisc.edu/2026-poster-session/)

---

### Connect With Me

**GitHub**: [@LiamTrinhNguyen](https://github.com/LiamTrinhNguyen)  
**LinkedIn**: [Liam TrinhNguyen](https://www.linkedin.com/in/liam-trinhnguyen-0a19a9162/)  
**Email**: TrinhNguyen@wisc.edu | LiamTrinhNguyen@gmail.com  
**Location**: Madison (Wisconsin), Dallas (Texas)

</div>

---

*Building reproducible pipelines that turn complex environmental and biological data into actionable scientific insights — and shipping the occasional product end to end, on Vercel with Neon.*
