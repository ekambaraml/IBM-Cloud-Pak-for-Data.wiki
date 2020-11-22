system("java -version")
install.packages("h2o")
library(h2o)
h2o.init(nthreads = -1)
?h2o.glm
?h2o.gbm
demo(h2o.glm)
demo(h2o.gbm)