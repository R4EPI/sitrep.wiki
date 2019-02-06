Welcome to the epireports wiki!

# Idea of the package

The idea of the package is give you standardised data cleaning, analysis and reporting tools to cover common types of outbreaks and population based surveys that would be conducted in an MSF emergency response setting. The templates cover outbreak investigations (acute jaundice syndrome, cholera, measles, meningitis) and three of the MSF ERB pre-approved surveys: mortality, nutrition and vaccination.

All of the templates are contained within the package as RStudio templates that can easily be used from within RStudio. These templates should demonstrate, ideally using a public dataset, what can be done. The user then changes the  version of the template and modifies it to his/her needs.

The templates address all aspects of:
* data cleaning of outbreak linelists and survey data (household and individual level)
* analysis of data to report in terms of time/place/person (more for linelist analysis)
* analysis of survey data (including accounting for survey design)

The package itself can hold specific functions that are relevant to the reports but do not fit in any other packages that we control. For example:

* Code to plot specific age pyramids
* Sample size calculations
* Functions to reformat the epitools 2x2 table output
* ...


## Structure of Wiki 

This wiki is made up of subpages. 
A list of which can be seen on the right ->

## Configuring RStudio

It's important to start R every time with a clean working session. To do this, you must ensure that RStudio is set up correctly. Go to <kbd> Options > Global Options </kbd> and do the following:

1. **de-select** "Restore .RData into workspace at startup". This ensures R never loads any previous workspaces
2. **Select "Never"** from the dropdown menu for "Save workspace to .RData on exit". This ensures that R will never attempt to save your workspace when you close it.

Your Global Options window should look like this:

![RStudio global options window showing a setting optimal for reproducibility](https://camo.githubusercontent.com/31b8d1aefe773391abc2cf535520fd649ed1c381/68747470733a2f2f636f6d6d756e6974792e7273747564696f2e636f6d2f75706c6f6164732f64656661756c742f6f7074696d697a65642f31582f626465303437353839393339336336303037313965646434373234393831613665366630373135665f315f353232783530302e6a7067)


- ADD A POINT HERE ABOUT 80 CHARS PER LINE AND HOW TO ADD THAT GUIDE LINE ON RSTUDIO

## Updating your R version 

Please make sure you have the latest version of R installed. 
To do this you can use the *installr* package. 
See [this page](https://www.r-statistics.com/tag/installr/) for details. 

For MSF Field Epidemiologists, you do not have full access to be able to do this on your field laptops. Please liaise with someone in your headquarters to ask what the best way is to do this.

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

To access the templates:
* Go into Rstudio
* Under the 'File' button (top left of your screen), click on the "+" 
* Then click on "R markdown...", 
* and select "From template"; 
you should be able to see all the options of templates that are available. For example "Outbreak Report". 

If you are not seeing these, then please take a look at this [GitHub post](https://github.com/R4EPI/sitrep/issues/35). 
