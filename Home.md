###get docker image
1.pull docker image
sudo docker pull uncledrewgo/ss-mysql-separate

2.build docker image

git clone https://github.com/UncleDrewGo/ss-mysql-separate.git

docker build .

docker tag <image id> uncledrewgo/ss-mysql-separate

###run container
sudo docker run -itd -p 3306:3306 --name ss-mysql -v /YourCustomDir/backup:/opt/ss-mysql/backup uncledrewgo/ss-mysql-separate

###sql dump and import
sudo docker exec -it < container id > /bin/bash

cd /opt/ss-mysql

./mysql-backup.sh dbName

./mysql-import.sh xxx.sql
