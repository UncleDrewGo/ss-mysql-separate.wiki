###get docker image
1.pull docker image
sudo docker pull uncledrewgo/ss-mysql-separate

2.build docker image

git clone https://github.com/UncleDrewGo/ss-mysql-separate.git

docker build .

docker tag <image id> uncledrewgo/ss-mysql-separate

###run container
sudo docker run -itd --name ss-mysql uncledrewgo/ss-mysql-separate
