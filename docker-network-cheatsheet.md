Create network
```
// format: docker network create -d {type} {network-name}
docker network create -d overlay swarm1-overlay1
```

Start a swarm service connected to a network
```
docker service create --name webapp -d --network swarm1-overlay1 -p 3000:3000 adonisv7/test-api
```