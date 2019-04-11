R may be run on almost any platform. The author used MacOS and Linux, so has not tried these instructions for Windows. These links are to **Official CRAN sources** so should be authoritative.

## Downloading R

Only ever get the official latest release from: [https://cran.r-project.org/bin/windows/base/](https://cran.r-project.org/bin/windows/base/). Do not trust other sources.

## The Windows toolset

A full installation of R on Windows will require additional packages to get full functionality. These are needed to install packages such as PrepareDataForETL, so it is worth the effort. Full instructions may be found at [https://cran.r-project.org/doc/manuals/R-admin.html#The-Windows-toolset](https://cran.r-project.org/doc/manuals/R-admin.html#The-Windows-toolset), but the following is a step by step list of the process.


1. Install R.exe from [https://cran.r-project.org/bin/windows/base/](https://cran.r-project.org/bin/windows/base/)
1. Download rtools.exe from [https://cran.r-project.org/bin/windows/Rtools/](https://cran.r-project.org/bin/windows/Rtools/) and install.
1. Download MiKTeX (LaTeX) from [https://miktex.org/howto/install-miktex](https://miktex.org/howto/install-miktex) and install. Allow MiKTeX to install required packages without asking by selecting the option when asked.
1. Download the latest version of Inno Setup installer marked unicode from [http://jrsoftware.org/isdl.php#stable](http://jrsoftware.org/isdl.php#stable) and install.
1. Pandoc enables options to convert output files into many formats so is highly recommended. Download and install from [https://pandoc.org/installing.html](https://pandoc.org/installing.html).
1. RStudio is a handy interface to R. Download and install it from [https://www.rstudio.com/products/rstudio/download/](https://www.rstudio.com/products/rstudio/download/). If you are using an older computer and the latest version do not run, try an older version from [https://support.rstudio.com/hc/en-us/articles/206569407-Older-Versions-of-RStudio](https://support.rstudio.com/hc/en-us/articles/206569407-Older-Versions-of-RStudio). If you are running a 32-bit version of Windows on a new computer, you will still need the older version of RStudio.

If you managed to install this software without errors you are good to go!