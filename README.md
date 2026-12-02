# R You Reproducible? Making the Most of Your Microbiome (Meta)data

Hands-on workshop at the **4th African Microbiome Symposium**, Wednesday 2 December 2026, Biomedical Research Institute (BMRI), Tygerberg Campus, Stellenbosch University, Cape Town.

In one morning you will build a small reproducible project, clean and harmonise messy sample metadata from three (synthetic) study sites using community standards, link it to microbiome diversity results (alpha diversity and a Bray-Curtis ordination), and finish with a report that reruns from raw data to results, plus a draft Methods section that reports exactly what was done.

## Before the workshop

1.  **Download the workshop folder.** Open the workshop Google Drive folder, **Workshop (R You Reproducible)**: <https://drive.google.com/drive/folders/1FcJw4rOkTxpAax2BEL0_Kp5Kma1IXsvD?usp=sharing>. Download **r-you-reproducible.zip** and unzip it somewhere easy to find (e.g. your Documents folder). Do not work inside the ZIP file.
2.  **Install the software** (R, RStudio and the R packages). Step-by-step instructions are in [SETUP.md](SETUP.md).
3.  **Run the setup check.** Open `r-you-reproducible.Rproj` in RStudio, open `check_setup.R` and click **Source**. It should end with `ALL CHECKS PASSED`.
4.  **Cannot install software on your laptop?** Use Posit Cloud in your web browser instead (free; instructions in [SETUP.md](SETUP.md#option-b-posit-cloud-no-installation)).

Please bring your laptop and charger. If the setup check fails, email Kristien ([**knvz\@sun.ac.za**](mailto:knvz@sun.ac.za)) with a screenshot of the output before the workshop, so we can help you in advance. On the day, helpers will be at the venue from 08:00.

## Programme

| Time          | Session                                                                |
|---------------|------------------------------------------------------------------------|
| 08:00 to 08:45 | Arrival, registration and setup check                                 |
| 08:45 to 09:20 | **Part I: Principles of reproducible microbiome data**                |
| 09:20 to 10:15 | **Part I: Setting up a reproducible project** (hands-on)              |
| 10:15 to 10:30 | Comfort break                                                          |
| 10:30 to 11:40 | **Part II: Metadata wrangling and diversity data** (hands-on)         |
| 11:40 to 12:15 | **Part II: Closing the loop: render and write up reproducible Methods** |
| 12:15         | Lunch                                                                  |

## What is in this folder

| Path | What it is |
|------------------------------------|------------------------------------------|
| `r-you-reproducible.Rproj` | Double-click to open the workshop in RStudio |
| `SETUP.md` | Installation instructions (laptop or Posit Cloud) |
| `check_setup.R` | Checks that R, the packages and Quarto are ready |
| `materials/raw-data/` | The data "as received": metadata from three sites, a codebook, the sequencing run sheet, and diversity results (alpha diversity, Bray-Curtis PCoA) |
| `materials/reference/mixs_subset.csv` | The MIxS terms we use |
| `materials/templates/` | Templates for the data README, data dictionary and the analysis document (`harmonise_metadata.qmd`) |
| `R/make_project.R` | Catch-up script: builds the project structure in one go if you fall behind |

The data are synthetic and were created for this workshop.

## Contact

Dr Kristien Nel Van Zyl, African Microbiome Institute, Stellenbosch University · [knvz\@sun.ac.za](mailto:knvz@sun.ac.za)
