<div align="center">

<img src="https://raw.githubusercontent.com/GAWAD-LAB-STANFORD/.github/main/profile/assets/logo.png" alt="Gawad Lab" height="130">

# Gawad Lab

**Stanford Medicine · Department of Pediatrics**

### Creating biotechnologies that improve human health

We invent single-cell and cell-free genomics methods, then use them to understand how childhood cancers arise, evolve, and resist treatment — and to build faster, more accurate diagnostics.

[![Website](https://img.shields.io/badge/Website-gawadlab.org-8C1515?style=for-the-badge)](https://gawadlab.org)
[![Stanford Profile](https://img.shields.io/badge/Stanford-Charles_Gawad-2F5D70?style=for-the-badge)](https://profiles.stanford.edu/charles-gawad)
[![Contact](https://img.shields.io/badge/Contact-Email-8C1515?style=for-the-badge)](mailto:cgawad@stanford.edu)

</div>

---

## What we build

Methods that read genomes, transcriptomes, and cell-free DNA at single-cell or single-molecule resolution, and the analysis code that makes sense of the result. Each row links to the papers that introduced or applied the tool.

| Tool type | What it does | Papers |
| :-- | :-- | :-- |
| **Single-cell whole-genome amplification (PTA)** | Primary template-directed amplification copies a single cell's genome uniformly enough to call point mutations, indels, and copy number in one cell; available commercially as ResolveDNA | [PNAS 2021](https://doi.org/10.1073/pnas.2024176118) · [Methods Mol Biol 2019](https://doi.org/10.1007/978-1-4939-9240-9_14) · [PLoS One 2014](https://doi.org/10.1371/journal.pone.0105585) · [Nat Rev Genet 2016](https://doi.org/10.1038/nrg.2015.16) |
| **Same-cell genome + transcriptome** | Paired DNA and full-length RNA readouts from the same cell, so a mutation can be tied to the cell state it produces; methylation and surface-protein layers are in development | [bioRxiv 2025](https://www.biorxiv.org/content/10.1101/2025.03.19.644196v2) |
| **Single-cell variant calling & clonal reconstruction** | Computational methods that separate true somatic variants from amplification artifacts and rebuild clonal trees, applied to leukemia through diagnosis, therapy, and relapse | [PNAS 2014](https://doi.org/10.1073/pnas.1420822111) · [BMC Genomics 2017](https://doi.org/10.1186/s12864-017-4286-1) · [Nat Genet 2024](https://doi.org/10.1038/s41588-024-01920-6) · [Sci Adv 2025](https://doi.org/10.1126/sciadv.adt3873) |
| **Cell-free DNA sequencing** | Plasma DNA assays that predict bloodstream infection before symptoms appear and track leukemia and microbes in the same sample | [JAMA Oncol 2020](https://doi.org/10.1001/jamaoncol.2019.4120) · [Sci Adv 2022](https://doi.org/10.1126/sciadv.abj1360) · [Lancet Microbe 2026](https://doi.org/10.1016/j.lanmic.2025.101312) |
| **Single-microbe genomics** | PTA adapted to single bacterial cells: near-complete genomes without culture | [ISME Commun 2024](https://doi.org/10.1093/ismeco/ycae085) |
| **Somatic-mosaicism detection** | Single-cell and deep-sequencing approaches that find mutations present in only a fraction of cells, from human neurons to inherited cardiac disease | [Nat Genet 2022](https://doi.org/10.1038/s41588-022-01180-2) · [PNAS 2016](https://doi.org/10.1073/pnas.1607187113) |
| **Single-cell atlases & exploration tools** | Transcriptional atlases of developing and malignant tissue, and interactive viewers for single-cell data ([CellSeek](https://gawadlab.org/apps.html)) | [Curr Biol 2018](https://doi.org/10.1016/j.cub.2018.07.062) · [Nature 2019](https://doi.org/10.1038/s41586-019-1434-6) · [Genome Med 2023](https://doi.org/10.1186/s13073-023-01241-z) |

Full list: [gawadlab.org/publications](https://gawadlab.org/publications.html) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=Nbk0c_oAAAAJ)

## Pipelines & tools

These are the lab's pipelines and tools, listed with the ones a lab member is most likely to use first, and each has its own README. Gawad-Lab-Co-Scientists holds the lab's Claude plugins, SH800_Flow_Pipeline runs on a local computer, and gawadlab.org is the lab website. The others are written for Stanford's Sherlock cluster under SLURM, and their scripts name the lab's paths on Stanford's Oak storage and the lab's `cgawad` partition.

| Repository | What it does |
| :-- | :-- |
| [**Gawad-Lab-Co-Scientists**](https://github.com/GAWAD-LAB-STANFORD/Gawad-Lab-Co-Scientists) | The lab's Claude plugin marketplace. It holds **gawad-lab-toolkit** 0.1.1, whose four skills write weekly plans, results reports, protocols and project proposals in one lab format. A second plugin, **gawad-lab-onboarding** 0.2.0, orients new members, sets up each project as a private repository with goals, dated estimates, and methods and results logs for the paper, runs each member's weekly check-in across their projects, and records Chuck's response to each. The marketplace is private, so only lab members signed in to GitHub can open it, and anyone else gets 404 Not Found. In Claude Code, run `gh auth setup-git` in a terminal, then add it with `/plugin marketplace add GAWAD-LAB-STANFORD/Gawad-Lab-Co-Scientists` and install with `/plugin install gawad-lab-toolkit@gawad-lab-co-scientists` and `/plugin install gawad-lab-onboarding@gawad-lab-co-scientists`. The [lab orientation](https://gawad-lab-stanford.github.io/lab-orientation/) shows the whole workflow |
| [**Sentieon_Pipeline**](https://github.com/GAWAD-LAB-STANFORD/Sentieon_Pipeline) | End-to-end DNA pipeline: alignment and BAM construction, QC metrics, germline and somatic variant calling, joint genotyping, Ginkgo CNV, SCAN2 single-cell somatic calling (experimental, and it needs the lab's patched SCAN2 conda environment on Sherlock), mutational signatures with SigProfiler (a TODO in `submit_all.sh` says this step does not yet work), and ANNOVAR annotation including **AlphaMissense**. The repo also holds a launcher for the lab's PTATO install on Oak, which runs PTATO's own `run.config` and which `submit_all.sh` does not call |
| [**scan2-sherlock**](https://github.com/GAWAD-LAB-STANFORD/scan2-sherlock) | Run [SCAN2](https://github.com/parklab/SCAN2) single-cell somatic SNV and indel calling of PTA whole-genome data on Sherlock against assembly38 (hg38), with Sentieon for the GATK steps. It holds `sbatch` scripts for Sentieon BQSR, Haplotyper and GVCFtyper, for SCAN2 on one node or as a `--cluster` scatter, and for building a cross-sample PTA artifact panel, which in this SCAN2 build filters indels only. It also holds the fixes the stock SCAN2 package needed on Sherlock, and `GOTCHAS.md` records 14 problems, 10 of them with symptom, root cause, fix and verification. The pipeline scripts carry the paths and sample names of the 8-cell run they were built on, and the panel scripts carry the paths of a separate panel build. It wraps the stock SCAN2 package and carries a patched copy of one of its R scripts |
| [**Simple_Slurm**](https://github.com/GAWAD-LAB-STANFORD/Simple_Slurm) | Standalone SLURM scripts for the jobs that don't need a whole pipeline — SCAN2 (b37 only), SigProfiler, Ginkgo CNV, mosdepth, monovar, demultiplexing, tranche filtering |
| [**Single bacteria pipeline v2**](https://github.com/GAWAD-LAB-STANFORD/single-bacteria-assembly) | Genomes from single bacterial cells, the companion to our **single-microbe PTA** work. It runs on an **nf-core/mag** backbone: BBTools read QC, SPAdes `--sc` assembly for single cells and metaSPAdes for pools, binning with SemiBin2, MetaBAT2, COMEBin and MetaBinner (COMEBin and MetaBinner failed inside mag on the three test cells), scored by CheckM2 and classified by GTDB-Tk, a decontamination chain against negative controls and `nt` (the end-to-end run scripts run six stages, and the seventh, MDMcleaner, is off because its database download fails GTDB's checksum file), coverage uniformity (Gini), plasmids and viruses (geNomad, with CheckV and Pharokka on the virus calls), plasmid typing of the decontaminated assembly (MOB-suite), defense systems and resistance genes (DefenseFinder, AMRFinderPlus), CRISPR spacers in leader order traced to the genomes that carry their protospacers, biosynthetic gene clusters, and an HTML report. A cell with no reference genome is measured against the closest GTDB genome when GTDB-Tk places it in a known species. This is version 2 of the lab's bacteria pipeline. It is separate from the metagenomics pipeline and private until publication. Only lab members signed in to GitHub can open it, and anyone else gets 404 Not Found. Version 1 is the public [Bacteria_Pipeline](https://github.com/GAWAD-LAB-STANFORD/Bacteria_Pipeline) |
| [**metagenomics-v3**](https://github.com/GAWAD-LAB-STANFORD/metagenomics-v3) | The metagenomics pipeline: viral, bacterial and parasite sequence in sequencing libraries made from human material, in Nextflow. Viruses are called by competitive mapping of human and viral references with minimap2, weighed on coverage shape, alignment identity, negative controls and agreement between callers, with a multi-tool consensus and an HTML report. Bacteria are called by KrakenUniq, and parasites by Kraken2 on assembled contigs in a separate step. Private until publication. Only lab members signed in to GitHub can open it, and anyone else gets 404 Not Found |
| [**SH800_Flow_Pipeline**](https://github.com/GAWAD-LAB-STANFORD/SH800_Flow_Pipeline) | Sony **SH800** flow cytometry in R: saturated-event removal, PeacoQC, debris and size-aware doublet gating, and positive gates set from matched negative controls, with PNG figures and tables. It is packaged with a lab Results Report builder as Claude Code skills |
| [**RNA_Pipeline**](https://github.com/GAWAD-LAB-STANFORD/RNA_Pipeline) | STAR 2.5.4b alignment of paired-end RNA-seq and BAM construction, with GATK, QualiMap, PreSeq and bedtools QC metrics and a count of variant classes from bcftools calls that `--no_variant_class` turns off. It does not count reads per gene |
| [**basejumper-sherlock**](https://github.com/GAWAD-LAB-STANFORD/basejumper-sherlock) | Run BioSkryb's public **BaseJumper** single-cell pipelines (`basej-dnaqc`, `-wgs`, `-rnaqc`, `-somatic`, `-lineage`, `-google-deepvariant`, `-rnaproteinqc`) on SLURM + Apptainer — cluster configs, one driver script, a 20-image container mirror on GHCR, and a BWA-MEM2 index builder. It was written against upstream commit `be348188cee1`, and its README's status note, dated 2026-09-14, says it has not yet been exercised on Sherlock |
| [**gawadlab.org**](https://github.com/GAWAD-LAB-STANFORD/gawadlab.org) | The lab website and its three CellSeek data browsers (Pediatric ALL Treatment Resistance, Pediatric AML Target Discovery and Developing Cerebellum Atlas), R Shiny apps that run in the visitor's browser through shinylive and webR. `build.py` builds the pages from the HTML fragments in `src/pages/` and the JSON files in `data/`, and each push to `main` deploys them to GitHub Pages. `scripts/update_publications.py` refreshes the publication list from PubMed when someone runs it |

Also archived here: the original [**CellSeek**](https://github.com/GAWAD-LAB-STANFORD/CellSeek) (2017–2018), an interactive single-cell explorer that renders large datasets by binning cells into a hexagonal grid and sending only non-zero values over the wire. The current CellSeek browsers are on [gawadlab.org](https://gawadlab.org/apps.html).

Analysis code and source data for individual studies are released alongside each publication.

---

<div align="center">
<sub>Biomedical Innovations Building · Stanford University School of Medicine · <a href="https://gawadlab.org">gawadlab.org</a></sub>
</div>
