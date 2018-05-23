### install mongodb  
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927  
echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list  
sudo apt-get update  
sudo apt-get install -y mongodb-org  
sudo systemctl start mongod  
sudo systemctl status mongod  
sudo systemctl enable mongod  

### setup user  
mongo 
use tronwatch  
```
db.createUser({
    user: 'tronwatch',
    pwd: '',
    roles: [{ role: 'readWrite', db:'tronwatch'}]
});
```

### enable access  
sudo vim /etc/mongod.conf

```
### network interfaces
net:
  port: 27017
###  bindIp: 127.0.0.1  <- comment out this line

security:
  authorization: 'enabled' <------- THIS HAS TO BE THERE OTHERWISE PUBLIC ACCESS obviously set pw before...
```
  
### restart server
sudo service mongod restart



# connect to db with user and set up indexes
mongo --host 127.0.0.1:27017 -u tronwatch -p ""

# INDEXES AND STUFF

```
db.createCollection("blocks");
db.blocks.createIndex( {"block_id": 1, "block_hash":1, "block_parent_hash": 1}, {unique: true});

db.createCollection("accounts");
db.blocks.createIndex({"address": 1}, {unique: true});

db.contracts.createIndex({contract_desc: 1})
db.contracts.createIndex({owner_address: 1})
db.contracts.createIndex({to_address: 1})

db.accounts.createIndex({address: 1})
```
