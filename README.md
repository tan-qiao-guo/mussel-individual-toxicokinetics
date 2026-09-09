# Individual-level toxicokinetics in mussels

This repository contains the data and R code associated with the individual-level toxicokinetic analyses in:

**Xu, J.-Y., Qian, J., Liao, Y., et al.  
Individual Toxicokinetics Reveal Body-Size Effects beyond Concentration Allometry in Mussels.**

The study estimates individual uptake (*k*<sub>u</sub>) and elimination
(*k*<sub>e</sub>) rate constants for Zn, Cd, Pb, Cu, Ag, and Tl in
*Mytilus galloprovincialis* using stable-isotope tracer experiments.

## Files

- **`SI_data.xlsx`**  
  Data used for toxicokinetic model fitting and subsequent analyses.

  - `Isotope in mussel`: mussel size, dry weight, and newly accumulated
    isotope or natural-abundance metal masses.
  - `Isotope in seawater`: measured dissolved isotope concentrations
    during the exposure experiment.
  - `Toxicokinetics`: individual fitted *k*<sub>u</sub> and
    *k*<sub>e</sub> values and corresponding measured and modeled metal
    masses.

- **`Individual-level_toxicokinetics.Rmd`**  
  R code for individual-level toxicokinetic model fitting using the
  single-isotope and double-isotope approaches. The file also includes
  model–measurement comparisons and code for reproducing the
  body-size–toxicokinetic relationships shown in Figure 4.

## Running the code

Place `Individual-level_toxicokinetics.Rmd` and `SI_data.xlsx` in the
same directory and open the R Markdown file in RStudio.

Required R packages:

`readxl`, `dplyr`, `ggplot2`, `deSolve`, `FME`, `moderndive`, `ggpp`,
`patchwork`

The R Markdown file contains user-defined settings for temperature and
isotope tracers. Cu and Zn are provided as representative examples of
the single-isotope and double-isotope fitting procedures, respectively.
Complete fitted results for all six metals are provided in the
`Toxicokinetics` worksheet.

## Contact

Qiao-Guo Tan  
College of the Environment and Ecology, Xiamen University  
tanqg@xmu.edu.cn
