## Installation

These are the steps I followed to install Apache Spark on Arch linux. Note that there is a copy of spark on AUR, but it didn't build correctly for me. As always, if something doesn't work google is your friend.

1. Make sure Java 8 and Maven are installed with
```bash
# pacman -S jdk8-openjdk
# pacman -S maven
```
2. Clone the spark rep
```bash
git clone https://github.com/apache/spark
```
3. Build (this took my old X200 thinkpad about half an hour, its old and slow, but we still love him). There are precompiled binaries available, which are probably a smarter choice.
```bash
mvn -DskipTests clean package
```
## Starting Spark

To start the master from within the build spark repo:
```bash
./sbin/start-master.sh
```
You should now be able to direct your browser to [localhost:8080](localhost:8080) and see a dashboard for the spark instance. It shouldn't have any slave instances.

To create 4 slave instances create the environment file using
```bash
cp ./conf/spark-env.sh.template ./conf/spark-env.sh
echo "export SPARK_EXECUTOR_INSTANCES=4" >> ./conf/spark-env.sh
```
Now start the slaves with
```bash
./sbin/start-slaves.sh
```
You should be able to see the slaves on the masters web dash board.

You can start and stop the master and slaves withlocalhost:8080
```bash
./sbin/stop-all.sh
./sbin/start-all.sh
```