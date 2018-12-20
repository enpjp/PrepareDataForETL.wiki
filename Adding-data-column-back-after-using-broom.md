ggmap does not understand geospatial object so we have to convert them to dataframes with broom::tidy()

    new_df <- tidy(shape)

The resulting new_df has lost the data columns, but has an ID column that starts a 0 rather than 1
    
    # Recover region 
    temp_df <- data.frame(shape@data$region)
    names(temp_df) <- c("region")
    # Create and append "id"
    temp_df$id <- seq(0,nrow(temp_df)-1)

Finally, join the data back to the the new_df

    new_df <- join(new_df, temp_df, by="id")

Now we need to know the class of each column

    sapply(ll_leics.data@data, class)
    Landscape  Priority   Comment      Area 
    "factor"  "factor"  "factor" "numeric" 