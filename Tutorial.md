This tutorial will demonstrate the key functionality of the lazy library. For demonstration purposes the `iris` dataset will be used going forward.


```
setwd("/Users/xander.horn/Documents/Personal/lazy/R/")
file.sources = list.files(pattern="*.R")
sapply(file.sources,source,.GlobalEnv)

library(data.table)
library(lubridate)

library(devtools)
devtools::install_github("XanderHorn/lazy")

# Tabular exploratory data analysis 
out <- lazy::describe(iris)

# Visual exploratory data analysis without target
out <- lazy::eda(data = iris)
out$eda # Same as describe(iris)
out$plots$Species
out$plots$Sepal.Width

# Exploratory data analysis with target
out <- lazy::eda(data = iris,y = "Species",numeric.plot = "density")
out$eda # Same as describe(iris)
out$plots$Sepal.Width
out$pipeline # Look at pipeline used in eda process

# Define a custom pipeline to pre-process data
pl <- lazy::design.pipeline(kmeans.features = TRUE)
settings <- as.data.frame(do.call(rbind, pl$settings)) # Look at pipeline settings
pl$description # Look at in depth pipeline documentation

# Pre-process data using defined pipeline
pp <- lazy::pre.process(data = iris, y = "Species", pipeline = pl)
new.iris <- pp$data # Pre-processed iris dataset
pl <- pp$pipeline # Production ready pipeline

# Manually add features to base iris dataset
# - Numeric interactions
nm <- lazy::map.numeric.interactions(x = names(iris)[1:4]) # Creates mapping list
nints <- lazy::apply.numeric.interactions(data=iris, numeric.combination.frame = nm) # Applies mapping list
new.iris <- cbind(iris, nints)

# - Kmeans features
km <- lazy::map.kmeans.features(data=iris, x = names(iris)[1:4])
new.iris <- lazy::apply.kmeans.mappings(data=iris,km)

# Extract feature importance
imp <- lazy::feature.importance(data=iris, y="Species")
imp$importance.table # Tabular importance table
imp$importance.plot
imp$cuml.importance.plot

# Explore and optimize pipelines for 1 minute
out <- lazy::explore.pipelines(train = iris, 
                         valid = iris, # Demonstration purposes only
                         y = "Species", max.runtime.mins = 1)
  
# - Look at summary table
out$summary
# - Look at pipeline evolution plots
out$plots
# - Best pipelines for random forest, lasso and mean
out$best.pipelines$average

# Data leakage
out <- lazy::data.leak(train = iris, test = iris)

# Automated machine learning
out <- lazy::automl(train = iris, y = "Species",
              pipeline.search.max.runtime.mins = 1,
              automl.search.max.runtime.mins = 1)
# - Leaderboard
lb <- out$leaderboard

# - Data partitioning during training 
out$partitions

# - Data leakage
out$data.leak

# - Pipeline search
out$pipeline.search

# - Pipeline used for model training
out$pipeline

# - Feature importance after fitting optimized pipeline
out$feature.importance

# - Model development documentation
out$modelling.development.info

# - Data pre-processing documentation
out$pipeline$description

# - Model objects
names(out$models)
out$models[[names(out$models)[1]]]

# Predict by pre-processing using same pipeline used in development and using best model
p <- lazy::lazy.predict(data = iris, model.object = out$models[[names(out$models)[1]]],
                  pipeline = out$pipeline, mapping.list = out$mapping.list)

```

