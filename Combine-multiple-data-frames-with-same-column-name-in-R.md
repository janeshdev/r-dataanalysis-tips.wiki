In R, it is often required to combine multiple data frames with the same column name. There is merge function but by default it only combines 2 data frames only. 

So, we can write a function such that we can take the list of data frames and use reduce function to return the desired data frame of combined values. 

> `i_pp_combinedall <- Reduce(function(x, y) merge(x, y, by="time"), `
>                      `list(df1, df2, df3,`
>                           `df4, df5, df6,`
>                           `df7, df8))`

