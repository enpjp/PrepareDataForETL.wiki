R may be run on almost any platform. The author uses MacOS and Linux, and has also tried these instructions on Windows 10. 

Some blogs report that getting a full installation of R and RStudio on Windows is difficult. This is not the case. It is tedious, but easy. You need to install a suite of software, rather than a single application which packages all the elements for you. Follow the steps in the order that they are given below, and it will work.

This YouTube video of the process shows each step in the process:

[https://youtu.be/2CgiWJrBKUw](https://youtu.be/2CgiWJrBKUw)

Always start by downloading the software and saving it locally. A good idea is to place the downloads in sequentially numbered folders as in the video. This will help to make the process orderly. 

## Which version of software?
The official Microsoft website can help you decide which version of software to use. The video shows installation on a 32-bit system because I expected users of older 32-bit systems to experience more problems that users of newer 64-bit systems.

Check here for advice from Microsoft:
[https://support.microsoft.com/en-gb/help/15056/windows-32-64-bit-faq](https://support.microsoft.com/en-gb/help/15056/windows-32-64-bit-faq)

## Installing R and RStudio on Window

A full installation of R on Windows will require additional packages to get full functionality. These are needed to install packages such as PrepareDataForETL, so it is worth the effort. Full instructions may be found at [https://cran.r-project.org/doc/manuals/R-admin.html#The-Windows-toolset](https://cran.r-project.org/doc/manuals/R-admin.html#The-Windows-toolset), but the following is a step by step list of the process.

1. Install R.exe from [https://cran.r-project.org/bin/windows/base/](https://cran.r-project.org/bin/windows/base/). Only ever get the official latest release from here. Do not trust other sources.
1. Download rtools.exe from [https://cran.r-project.org/bin/windows/Rtools/](https://cran.r-project.org/bin/windows/Rtools/) and install.
1. Download MiKTeX (LaTeX) from [https://miktex.org/howto/install-miktex](https://miktex.org/howto/install-miktex) and install. Allow MiKTeX to install required packages without asking by selecting the option when asked.
1. Download the latest version of Inno Setup installer marked unicode from [http://jrsoftware.org/isdl.php#stable](http://jrsoftware.org/isdl.php#stable) and install.
1. Pandoc enables options to convert output files into many formats and is needed to make dynamic documents. R Studio needs it too.  Download and install from [https://pandoc.org/installing.html](https://pandoc.org/installing.html).
1. RStudio is a versatile interface to R and the interface of choice in many courses and books. Download and install it from [https://www.rstudio.com/products/rstudio/download/](https://www.rstudio.com/products/rstudio/download/). If you are using an older computer and the latest version will not run, try an older version from [https://support.rstudio.com/hc/en-us/articles/206569407-Older-Versions-of-RStudio](https://support.rstudio.com/hc/en-us/articles/206569407-Older-Versions-of-RStudio). If you are running a 32-bit version of Windows on a new computer, you will still need the older version of RStudio.

If you managed to install this software without errors you are good to go!