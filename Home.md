Welcome to the PrepareDataForETL wiki!

# How to install this package
This package is currently designed to work with RStudio which can be downloaded from:
https://www.rstudio.com/products/rstudio/download/

The free version is fine.

You will need to cut and paste  the code snippets below in the R console .

## First steps
If you have not updated R in a while update all your installed packages. This may take a while so get it to update all.

     update.packages(ask = FALSE)

## Next

Install devtools:
     install.packages("devtools")

Load devtools. (The use of the quotes is different for install and library):

     library(devtools)

Install PrepareDataForETL

    install_github("enpjp/PrepareDataForETL")
