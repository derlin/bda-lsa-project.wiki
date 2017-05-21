# Tips and Tricks

### Set master in sparkContext

For setting the master, there are 4 precedence level (1 to 4 , 1 being the highest priority):

1. `SparkConf` set in the application
2. Properties set using `spark-submit`
3. Properties set in a property file, which is given as argument during the job's submission
4. Default values

So it is very important _not to hardcode the master_ in the code with:

     SparkSession.builder().master("local[*]").getOrCreate()

The problem is, when running inside the JVM, we will get an error "master not set". To overcome it, use the following JVM option:

    -Dspark.master="local[*]"
