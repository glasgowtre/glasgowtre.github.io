---
title: R Studio
---

# R Studio IDE

## Overview

#### Service Offering

Glasgow TRE provides **RStudio Desktop** as an integrated development environment (IDE) for R statistical computing, exploratory data analysis, visualization, and reproducible reporting.

RStudio builds on the workstation's pre-installed **R 4.6.1** runtime and pre-installed analytical libraries (see [R Runtime & Package Management](r.md)), giving researchers a unified workspace with a source editor, interactive R console, environment/data viewer, plot pane, and project management tools.

#### Version & Curated Environment

- **RStudio Desktop 2026.10.1** (64-bit Windows desktop application)
- **Underlying R Runtime**: **R 4.6.1** (64-bit, automatically detected from the machine-wide installation)
- **Pre-Installed Analytical Libraries**: Inherits the core packages provisioned with the R runtime (`renv`, `dplyr`, `ggplot2`, `tidyr`, `data.table`, `readr`, `readxl`, `haven`, `arrow`).
- **Pre-Configured Internal CRAN Mirror**: Configured for  using the internal Glasgow TRE CRAN mirror (`cran.glasgowtre.ac.uk`). Direct external internet access to public CRAN or Bioconductor mirrors is disabled.

---

## Recommended Workstation Specifications

Interactive data analysis, visualization, and statistical modeling in RStudio are primarily memory-bound as R holds active data objects in RAM:

| Resource | Recommended Specification | Notes |
| :--- | :--- | :--- |
| **System Memory (RAM)** | **16 GB to 64 GB** | 16 GB is sufficient for standard tabular analysis. For datasets exceeding 5 million rows or complex mixed-effects models, 32 GB to 64 GB is strongly recommended. |
| **Processor (vCPU)** | **4 to 8 vCPUs** | Accelerates vectorized operations, parallel computing (`parallel`, `future`), and multi-threaded `data.table` workloads. |
| **Project Storage (`V:\`)** | **Variable by project** | Persistent, backed-up analytical share for `.Rproj` files, scripts, datasets, outputs, and `renv.lock` files. |
| **Local System Disk (`C:`)** | **30 GB+ free** | Accommodates local R package libraries (`%LOCALAPPDATA%\R`), `renv` caches, and RStudio session state. |

!!! note "Requesting Resource Adjustments"

    Please contact Glasgow TRE Support if you need your workstation's RAM or vCPU allocation adjusted for larger workloads.

---

## Getting Started

### Launching RStudio

You can launch RStudio Desktop using either of the following methods:

- **Desktop Shortcut**: Double-click the **RStudio** shortcut on your desktop.
- **Start Menu**: Open the Windows Start Menu, search for **RStudio**, and select the application.

!!! caution "Save Projects, Scripts, and Data to Your Analytical Workspace (`V:\`)"

    Always store your RStudio projects (`.Rproj`), scripts (`.R`), datasets, and outputs on your assigned project drive (`V:\`). Local machine storage (`C:`) is not backed up across sessions or maintenance re-imaging.

### Verifying Your R Session & Internal Mirror

Once RStudio opens, you can confirm the active R runtime and internal CRAN mirror in the **Console** pane:

```r
# Verify R version
R.version.string

# Verify configured package repository mirror
getOption("repos")
```

To verify that the pre-installed core analytical libraries load cleanly, run:

```r
libs <- c("renv", "dplyr", "ggplot2", "tidyr", "data.table", "readr", "readxl", "haven", "arrow")
invisible(sapply(libs, library, character.only = TRUE))
```

---

## How-To Guides


### 1. Connecting to Local PostgreSQL Databases

If your workstation runs a local PostgreSQL / PostGIS instance, you can query it directly from RStudio using `DBI` and `RPostgres`. See the [PostgreSQL — R (`DBI`, `RPostgres`, and `sf`)](postgresql.md#2-r-dbi-rpostgres-and-sf) guide for connection examples.

---

## Storage Best Practices

Understanding where RStudio and R store files prevents profile sync issues and SMB performance bottlenecks:

| Storage Location | Purpose | Guidelines |
| :--- | :--- | :--- |
| **`V:\<project-name>\`** | `.Rproj` files, R scripts (`.R`), R Markdown / Quarto files, datasets, outputs, and `renv.lock`. | Permanent, backed-up project storage shared across project members. |
| **`%LOCALAPPDATA%\R\`**<br>**`%LOCALAPPDATA%\RStudio\`** | Local R package libraries (`win-library\4.6`), `renv` caches, and RStudio local session state. | Fast local storage on `C:`. Keeps high file-count package trees off network shares. |
| **`%APPDATA%\RStudio\`**<br>**`%APPDATA%\`** | Lightweight RStudio user preferences, `.Rprofile`, and `.Renviron`. | Roams with your Active Directory profile across workstations. |


---

## Troubleshooting & Support

| Symptom | Probable Cause | Recommended Resolution |
| :--- | :--- | :--- |
| **`package 'xyz' is not available for this version of R`** | Package is not yet mirrored on `cran.glasgowtre.ac.uk`. | Submit an R package request via your TRE representative or [tre@glasgow.com](mailto:tre@glasgow.com?subject=R%20Package%20Request). |
| **`cannot open URL ...` when installing packages** | Session is attempting to reach public CRAN over the blocked internet. | Check `getOption("repos")` and ensure it points to `cran.glasgowtre.ac.uk`. |
| **`installation of package '...' had non-zero exit status`** | Attempted to compile a source package (`.tar.gz`) without Rtools compilers. | Request the pre-compiled Windows binary (`.zip`) on the internal mirror. |
| **`Error: cannot allocate vector of size ...`** | Dataset or model exceeded available workstation RAM. | Use chunked reads or `arrow::open_dataset()`, or request a workstation RAM increase. |
| **RStudio feels sluggish when opening a project on `V:\`** | Large data directories are being indexed or `.RData` is auto-loading at startup. | Disable **Restore .RData into workspace at startup** in **Tools → Global Options → General**, and avoid storing large raw datasets in the root project directory if unnecessary. |

---

## Related Documentation

- [R Runtime & Package Management](r.md) — Core R 4.6.1 runtime, CLI usage (`Rscript`), and package requests.
- [PostgreSQL](postgresql.md) — Connecting R and RStudio to local PostgreSQL / PostGIS databases.
- [JupyterLab Desktop](jupyter.md) — Interactive notebook environment for Python and R kernels.
- [Python Core](python-core.md) — Python runtime and package management with Astral `uv`.
- [Data Transfer Guidelines](../faq/data-transfer.md) — Importing data and exporting approved results.
