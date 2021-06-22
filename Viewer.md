# DataFrame Views

One of the drawbacks associated with persisting dataframes to the drive is that large datasets can quickly take up large amounts of space. This is exacerbated with our use of HDF5 as the HDF5 file size will keep increasing if you use HDF5 file to store the intermediate results. 

To mitigate this problem, we can use:
1. a memory based dataframe, like Pandas
2: a memory based content index
Given the huge memory consumption and low performance in joins of Pandas, the Viewer function of ExeTera implement method 2, that is store the index of selected content in the memory for fast processing.


![](https://raw.githubusercontent.com/deng113jie/ExeTera/c35d9e40d0cf0e738a6f72ae5cdac191499784b4/Screenshot%20from%202021-06-10%2010-23-38.png)

With the viewer, one can get access to partial of content from a dataframe, as well as compute, manipulate the content. 
While the viewer is focused on the operations, the Mask{link} performs the actual filtering of the content.

### Mask
The Mask consists of an index-filter and a column-filter to determine what content are shown from the original dataframe. The index filter is an ndarray of integers (not True/False, for flexible length), the column filter is an ndarray of  strings (the name of columns).
 
### Create a mask

`idxlist = np.array([1, 3, 5, 7])`

`clmlist = np.array(['a', 'b', 'c', 'd'])`

`mask = ViewerMask(idxlist, clmlist)`


### Mask operations (logical and/or)

`m1 = mask & msk2  # logical and to select intersected elements`

`m2 = mask | msk2  # logical or to select unioned elements`

`m2 = m2 & ViewerMask(m2.index, np.array(['a', 'b']))  # change only the index or column filter`

### Create dataframe viewer

`mask = ViewerMask(np.where(num.data[:] > 3), np.array(['num']))`

`view = Viewer(df, mask)`

Or you can change the mask afterwards:

`view.mask = mask`

### Access content from viewer

`view[:]  # everything`

`view['num']  # a specific column`

`view[['num', 'id', 'date']]  # a list of columns`

`view[1:3, 'num']  # partial from a specific column` 

### Export content to a dataset

`view.export(ds, 'new_df')` 
