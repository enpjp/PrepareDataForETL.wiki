Welcome to the PrepareDataForETL wiki!

A few points when developing a package.

Load these libraries:

`library(devtools)`

`library(roxygen2)`

When setting up data in a package:

    usethis::use_data_raw()

Put the raw data in the data-raw directory which is ignored during build.

To save data to the data directory:

    usethis::use_data(spider.data)

or to overwrite existing data

    usethis::use_data(spider.data, overwrite = TRUE)

When renaming names use the following base package code:

    names(spider.data) <- make.names(names(spider.data))

This returns a list of valid names

Update documentation

    devtools::document()

Create a skeleton directory for template

    dir.create("inst/rmarkdown/templates/report/skeleton", recursive = TRUE)

Exclude directories from a package. This also works for check() despite what the online forums try to tell you!

     usethis::use_build_ignore("inst/dev")