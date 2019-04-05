Welcome to the PrepareDataForETL wiki!

# How to install this package
This package is currently designed to work with RStudio which can be downloaded from:
https://www.rstudio.com/products/rstudio/download/

The free version is fine.

You will need to cut and paste  the code snippets below in the R console in RStudio.

## Support video

The is a YouTube video of these instructions being used on a Mac at: [Go to YouTube Video](https://youtu.be/XMLLHJ3ZCuw)

## First steps
If you have not updated R in a while update all your installed packages. This may take a while so get it to update all.

     update.packages(ask = FALSE)

## A note for Mac users

If you are sharp eyed you will notice in the video that the package "cluster" does not update correctly on my Mac at this time. Repeating the process but using the binary version by answering no to the question about compiling works fine. A search on the internet will reveal that mac users need to load some additional tools not included by the update process from the following site to correct this issue.
[https://cran.r-project.org/bin/macosx/tools/](https://cran.r-project.org/bin/macosx/tools/)
You will probably need to reboot your system for them to be completely installed.

Every operating system has its quirks and you should pay attention to installation notes from authoritative sources to help resolve problems, which fortunately are few and far between with R.

## Next

Install devtools:

     install.packages("devtools")

Load devtools. (The use of the quotes is different for install and library):

     library(devtools)

Install PrepareDataForETL

    install_github("enpjp/PrepareDataForETL")

And then:

     library(PrepareDataForETL)

Repeating these two steps will download any new updates from the remote file store.

## Using R studio
If you complete the install without errors then you will be able to create "markdown" files using my templates by going to:


File >> New file >> R Markdown... In the dialogue that opens select "From Template".

Look for: "01: A demonstration template" and select it. You system may also have other templates loaded as well. This one is marked as belonging to _PrepareDataForETL_.

Select a directory to save the file and give it a name. This is important as this test also saves some image files.

The final step is to use the "Knit" button and all being well you will end up with a nicely formatted PDF.

## Results

If you have ended up with a PDF and some saved images in a subdirectory called images, then the test has been successful! You have analysed the built in package data. 

## Next steps

The next steps will be to design templates that are user friendly and work with your data. This template can be modified, but you will need to be carefull. 

## Removing package software
If you want to delete the package from your system use:

    remove.packages("PrepareDataForETL")