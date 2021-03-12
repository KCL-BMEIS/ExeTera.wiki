# Python and R
The analytics API is written in python, but should be usable though R via [reticulate](https://rstudio.github.io/reticulate/). Detailed examples of how to do this will be provided as soon as possible.

## Known limitations

It is possible to access ExeTera DataFrames and Fields through R but as it stands, it is not possible to write to Fields or change the contents of DataFrames. This is due to Reticulate requiring that all interaction with Reticulate-wrapped python objects being manipulated only on the thread on which it runs. We are looking at techniques to work around this.

## Accessing ExeTera through Rediculate

This example shows how you can access data from a given field (WORK IN PROGRESS!).
```
library(reticulate) 
use_virtualenv("avirtualenv") 
bi = import_builtins() 
all = bi$slice(NULL) 
exetera = import("exetera") 
s = exetera$core$session$Session() 
src = s$open_dataset('adataset.hdf5', 'r', 'src') 
s$get(src['adataframe']['afield'])$data[all])
```