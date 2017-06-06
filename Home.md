Welcome to the Odin-Web wiki!


## Prerequisites

* This app is the front-end to some back-end API. Make sure to run the API first. See [Compiax/Odin-API Wiki](https://github.com/Compiax/Odin-API/wiki) for instructions on how to get API and databases running.
* Before building and bundling in docker, continue development using the ```npm run start:source```. This will serve the application on http://localhost:4200. When you make changes to source, the app will rebuild itself and auto-reload.

## Docker

**Environment: `source/default`**

Build

```shell
npm run build:source
docker build -t compiax/odin-web:source-latest .
```

Run Web

```shell
docker run \
  -it \
  --rm \
  --name odin-web-source \
  -p 80:80 \
  compiax/odin-web:source-latest
```

**Environment: `dev`**

Build

```shell
npm run build:dev
docker build -t compiax/odin-web:dev-latest .
```

Run Web

```shell
docker run \
  -it \
  --rm \
  --name odin-web-source \
  -p 80:80 \
  compiax/odin-web:dev-latest
```

## Docker Swarm

**Environment: `dev`**

```
docker service create \
  --name odin-web-dev \
  -p 80 \
  --network odinnet-private \
  --constraint 'node.labels.odinnet-node == true' \
  --with-registry-auth \
  compiax/odin-web:dev-latest
```

## Docker Swarm

**Environment: `dev`**

Run Web

```shell
docker service create \
  --name odin-web-dev \
  -p 80 \
  --network odinnet-private \
  --constraint 'node.labels.odinnet-node == true' \
  --with-registry-auth \
  compiax/odin-web:dev-latest
```