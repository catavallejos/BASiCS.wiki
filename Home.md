Welcome to the BASiCS wiki!

**WARNING: Page under development in preparation for Bioconductor submission. The documentation included in this Wiki relates to the 'BioC' branch of the repository, which is still under development. Please ignore this page until this warning has been removed** 

This wiki provides documentation that complements the BASiCS vignette. Subpages provide easily accessible information regarding particular features of the BASiCS library. Please contact us if you find any issues or have any suggestions. 

As part of the [Bioconductor](https://bioconductor.org) submission of BASiCS, several functions have changed with respect to our original release. We aimed to minimise these changes, implementing only those that improve the functionality of the library. A summary of the main changes is provided below:

- **Data class**. The `BASiCS_Data` class has been removed and replaced by the [SingleCellExperiment](https://bioconductor.org/packages/devel/bioc/html/SingleCellExperiment.html) class. This provides easier interaction with other Bioconductor packages that are based on this newly created data class. 

- **MCMC chain storage**. If requested, the output of the `BASiCS_MCMC` function is now stored as a single `.Rds` file (as opposed to multiple `.txt` files). 

- **HVG/LVG detection**. A new rule has been implemented to choose a posterior probability threshold. This is defined by setting the EFDR to a user-defined value.

- **Differential tests**. Several changes have been implemented in the `BASiCS_TestDE` function (which replaces the `BASiCS_D_TestDE`:
  * Log-fold changes are now defined in a log2 scale.
  * Enhanced plots are provided to summarise the offset effect and the results of the differential test.
  * Separate tables are provided to summarise the results of the differential mean and over-dispersion tests.
  * The differential over-dispersion test excludes those genes detected by the differential mean test. 