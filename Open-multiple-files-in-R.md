We could open multiple files at a time in R using the following syntax.

```r
# Read all the temperature data ------------------
library(plyr)
mydata = plyr::ldply(list.files(
  path="DataOutline/Temperature",
  # Very important to use full.names
  pattern = "\\.DAT", full.names = T),
  function(filename) {
    dum = read.table(filename,skip=1, header=F, sep="")
    #If you want to add the filename as well on the column
    dum$filename = filename
    return(dum)
  })
```