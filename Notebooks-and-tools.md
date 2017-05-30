# Notebooks for spark-scala

## spark-notebook

Source and Download: https://github.com/spark-notebook/spark-notebook 

Works out of the box, but the interface is not very smooth (compared to jupyter).

## toree / jupyter

[Apache Toree](https://github.com/apache/incubator-toree) is an extension to work with spark and scala in the Jupyter notebook (originally made for IPython) (discovered in [this article](https://medium.com/@faizanahemad/machine-learning-with-jupyter-using-scala-spark-and-python-the-setup-62d05b0c7f56)). The current "stable" version is still at spark 1.X and uses __scala 2.10.4__. 

There is a workaround to make it work with scala 2.11 though (see [here](http://stackoverflow.com/questions/39535858/installing-scala-kernel-or-spark-toree-for-jupyter-anaconda)). First, download the dev version of toree and then use the `pip` from anaconda (in `~/anaconda/bin`):
    
    # download 
    wget https://dist.apache.org/repos/dist/dev/incubator/toree/0.2.0/snapshots/dev1/toree-pip/toree-0.2.0.dev1.tar.gz
    tar xvf toree-0.2.0.dev1.tar.gz
    # install
    pip install -e toree-0.2.0.dev1
    # configure
    jupyter toree install --interpreters=Scala --spark_home=$SPARK_HOME --user --kernel_name=apache_toree --interpreters=PySpark,SparkR,Scala,SQL

You will then have a _toree scala_ option in the _new_ tab of the jupyter notebook.

_Note_: for Mac users, if you installed spark with homebrew, ensure `$SPARK_HOME` points to `/usr/local/Cellar/apache-spark/XXXX/libexec`. Without the `/libexec` at the end, jupyter will complaint it does not find the executables.