## How to setup

### Run locally using docker-compose

Clone the [repository](https://github.com/thoughtworks/epirust).  

```
cd infra
docker-compose -f mongodb-kafka.yml -f docker-compose-web.yml up --build -d
```

Navigate to localhost:3000 and you should see the application up and running!


***

### Run all services locally

1. Start Zookeper

`zookeeper-server-start /usr/local/etc/kafka/zookeeper.properties`

2. Start Kafka

`kafka-server-start /usr/local/etc/kafka/server.properties`

3. Start MongoDB

`mongod`

4. Start Kafka Consumers

```
cd web/server
npm install 
npm run start-consumers
``` 

5. Run Epirust engine

```
cd engine
cargo run --release -- --daemon
```

6. Run server

```
cd web/server
npm install
npm start
```

7. Run front end react app

```
cd web/react-spa
npm install
npm start
```

Navigate to the front end running on localhost:3001 and play!