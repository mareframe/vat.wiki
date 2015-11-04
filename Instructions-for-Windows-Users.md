Windows users may be unable to install `vat` because of issues associated with the `ncdf4` library. 

Window users should first install `ncdf4` as a binary using the instructions [here](http://cirrus.ucsd.edu/~pierce/ncdf/) and should download one of the ZIP files for MS-Windows depending on whether they have a 32- or 64-bit operating system. Once a ZIP file has been downloaded (presuming it's saved to Downloads), it should be installed by typing the following in `R`:
```
# Assuming you have a 64-bit operating system
install.packages("Downloads/ncdf4_1.12.zip", repo = NULL)  
``` 

Second, you will need to install the following:
```
install.packages("devtools", "plyr", "dplyr", "tidy", 
        "stringr", "shiny", "DT", "markdown", "ggplot2", "scales")
```


Then, you'll need to run the following code. I would recommend saving the code in an R script.

```
library("devtools")
source_url("https://raw.githubusercontent.com/mareframe/vat/master/R/vadt.R")
source_url("https://raw.githubusercontent.com/mareframe/vat/master/R/create_vadt.R")
source_url("https://raw.githubusercontent.com/mareframe/vat/master/R/animate_vadt.R")
library("ncdf4")
library("plyr")
library("dplyr")
library("tidyr")
library("stringr")
library("shiny")
library("DT")
library("markdown")
library("ggplot2")
library("scales")

# Set working directory to where your model is 
setwd('/AtlantisModel')

# Run create_vadt() function
# This function has the following arguments
# - outdir - The name of the Atlantis output directory
# - fgfile - The functional group CSV file
# - ncout - The name of the output files (excluding the .nc suffix)
# - startyear - The start year of the model
# - toutinc - How often is output being written? (in days)
# - biolprm - The name of the biology parameter file
# - diet - Whether diet diagnostics are being reported (this needs to be set up in the run prm file). Defaults to true
obj <- create_vadt(outdir = "ZooBio/", fgfile = "GroupsIceland.csv", ncout = "OutputNoFish", startyear = 1948, toutinc = 30, biolprm = "BiologyNoFishZoo.prm", diet = TRUE)

# Run the vadt() function
# Takes two arguments
# - The name of the object where you saved the output from create_vadt()
# - anim - The directory where the animated plots are saved.
vadt(obj, anim = NULL)
