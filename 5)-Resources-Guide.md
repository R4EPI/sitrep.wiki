This will serve as a short guide for resources needed to operate these templates:

# NECESSARY COMPONENTS

## R

The templates need at least R version 3.3. We recommend [getting R directly from CRAN](https://cran.r-project.org), but [the MRAN version of R](https://mran.microsoft.com/) will work as well.

> **Caveat for MRAN**: MRAN is a version of R that has modifications that are outside the scope of this project, however, it should be noted that it also locks the version of all packages to a specific date, so care is needed to specify repositories when installing R packages.

## RStudio Desktop

[RStudio](https://www.rstudio.com) is an Integrated Development Environment for R that comes bundled with pandoc for publishing automated reports. Please have [version 1.1.463 or greater installed](https://www.rstudio.com/products/rstudio/download/#download).

## R packages

The necessary R packages for these templates are described in the DESCRIPTION file. To obtain these packages, run the following from within R:

```r
install.packages("remotes", repos = "https://cran.rstudio.com")
remotes::install_github("R4EPI/sitrep", repos = "https://cran.rstudio.com")
```

# NICE-TO-HAVE COMPONENTS

### Tools for building packages

Most packages will have windows binaries available for installation. For those that don't, [the RTools suite](https://cran.r-project.org/bin/windows/Rtools/) is a straightforward, easy-to-install (with administrator priviledges) toolset that gives the user the ability to compile and install R packages directly from source on windows machines. 

# Other Sources

### Online manuals

