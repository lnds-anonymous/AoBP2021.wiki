**Welcome to the BioConReview2020 wiki!**

Below is a brief description of all files present in the _Code_ tab of this repository:

**Data**
- TP_emergence_data.xlsx: This file contains the seedling emergence data (percent of emerged seeds given per maternal family) for both island and mainland populations. 
- TP_seeds_maternal_fmt.xlsx: This file contains the seed morphological measurements summarized by maternal families (total = 110, mainland = 80, and island = 30).
- TP_seeds_R_fmt.xlsx: This file contains the seed morphological measurements summarized by seeds (total = 677, mainland = 493, and island = 184).

**R scripts**
- LMMs.R: This script aims to construct a linear mixed model (LMM) using variation in Torrey pine seed morphology and evaluate the contribution of population (mainland, island) and maternal ID (individual trees) to explaining this variation.
- Sampling_Simulations.R: This script aims to simulate within-population resampling (mainland, island) to provide raw data to estimate the number of maternal families needed to capture 95% of seed morphological variation within each seed collection.
- Simulations_analysis.R: This script aims to analyze simulations performed and estimate the summary statistic (_Nc/Nt_) for each Torrey pine population separately.
- Table1.R: This script performs all the calculations and statistics associated with _Table 1_ in the manuscript.
- TP_seed_measurements_mainScript.R: This scripts performed the principal component analysis as well as all statistical analyses associated with seedling emergence data (_Friedman test_, _Student/Wilcoxon test_).

**Simulation_Outputs**

This directory contains all raw files given by the simulations. Raw files contain the summary statistic (_Nc/Nt_) calculated for varying number of maternal families resampled (between one and the total number of maternal families available within each seed collection; columns). For each population and number of maternal families resampled, the summary statistic was recalculated 500 times (rows).
