First you should install docker on your machine 

Then pull the official mongo db image

> docker pull mongo


> create network
> docker network create my-mongo-cluster

Run three mongodb containers in different ports 27017,27018, 27019

> docker run -d --net my-mongo-cluster -p 27017:27017 --name mongo1 mongo mongod --replSet my-mongo-set --port 27017 <br/>
> docker run -d --net my-mongo-cluster -p 27018:27018 --name mongo2 mongo mongod --replSet my-mongo-set --port 27018 <br/>
> docker run -d --net my-mongo-cluster -p 27019:27019 --name mongo3 mongo mongod --replSet my-mongo-set --port 27019 <br/>

Edit the /etc/hosts in your host machine
> 127.0.0.1       mongo1 mongo2 mongo3

Setup replica set , in the first container 
> docker exec -it mongo1 mongo
> db = (new Mongo('localhost:27017')).getDB('test')
> config={"_id":"my-mongo-set","members":[{"_id":0,"host":"mongo1:27017"},{"_id":1,"host":"mongo2:27018"},{"_id":2,"host":"mongo3:27019"}]}
> rs.initiate(config)

Then using the below connection URI you can connect to the replica from an external machine
> mongodb://localhost:27017,localhost:27018,localhost:27019/{db}?replicaSet=my-mongo-set
