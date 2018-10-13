Welcome to the HDP2.5_notes wiki!

docker load < HDP_2.5_docker.tar.gz
docker images

Start the container: The first time you start the container, you need to create it via the run command. The run command both creates and starts the container.

sudo ./sandbox_run.sh  --> this file is available in avneet10july/SparkConcepts

For all future container starts, you only need to run the docker start command:
sudo docker start sandbox

Then ssh into docker vm
ssh -p 2222 root@localhost

Then:
./start_ambari.sh --> inside ssh machine


Reference: https://community.hortonworks.com/articles/58458/installing-docker-version-of-sandbox-on-mac.html


Then 
/etc/init.d/startup_script start to start all services

verify all services started on Ambari maria_dev/maria_dev

export SPARK_MAJOR_VERSION=2
