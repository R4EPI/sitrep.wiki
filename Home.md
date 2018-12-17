Welcome to the epireports wiki!

# Idea of the package

The idea of the package is to bundle various templates for standard reports for MSF. These reports cover outbreak investigations and three types of pre-approved surveys: mortality, nutrition and vaccination.

All of the templates are contained within the package as RStudio templates that can easily be used from within RStudio. These templates should demonstrate, ideally using a public dataset, what can be done. The user then changes the instantiated version of the template and modifies it to her needs.

The package itself can hold specific functions that are relevant to the reports but do not fit in any other packages that we control. For example:

* Code to plot specific age pyramids
* Sample size calculations
* Functions to reformat the epitools 2x2 table output
* ...