Welcome to the epireports wiki!

# Idea of the package

The idea of the package is to bundle various templates for standard reports for MSF. These reports cover outbreak investigations and three types of pre-approved surveys: mortality, nutrition and vaccination.

All of the templates are contained within the package as RStudio templates that can easily be used from within RStudio. These templates should demonstrate, ideally using a public dataset, what can be done. The user then changes the instantiated version of the template and modifies it to her needs.

The package itself can hold specific functions that are relevant to the reports but do not fit in any other packages that we control. For example:

* Code to plot specific age pyramids
* Sample size calculations
* Functions to reformat the epitools 2x2 table output
* ...


## Structure of Wiki 

This wiki is made up of subpages. 
A list of which can be seen on the right ->


## Updating your R version 

Please make sure you have the latest version of R installed. 
To do this you can use the *installr* package. 
See [this page](https://www.r-statistics.com/tag/installr/) for details. 

``` r
install.packages("installr") # install package
installr::updateR() # updating R.
# If you wish it to go faster, run: installr::updateR(T)
```

## Installing the package 

To install from GitHub you will first need to install the *devtools* package. 
Once installed you can use the *install_github* function to install *sitrep* 
from the appropriate repo. 


``` r
# install.packages("devtools")
devtools::install_github("R4EPI/sitrep")
```

If you are getting errors, check the FAQ section of this wiki. 


## Opening up templates 

Once the packages have been installed you can use the R-markdown templates
provided to create automated reports. 

If you click on the "+" underneath the file button on the top left of your
screen. Then click on "R markdown...", and select "From template"; you should
be able to see all the options. For example "Outbreak Report". 

If you are not seeing these, then please take a look at this [GitHub post](https://github.com/R4EPI/sitrep/issues/35). 
