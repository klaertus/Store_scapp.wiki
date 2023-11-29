# Deploying application

Before deploying, you need to modify the backend URL in the frontend source code.
To do this, You need to modify these files:

- `front-end/src/routes/admin/+page.svelte` : line 22 by your IP host
- `front-end/src/stores/auth.ts` : line 4 by your IP host
- `front-end/src/stores/product.ts` : line 4 by our IP host
- `front-end/src/stores/cart.ts`: line 4 by our IP host

Then, you need to create docker swarm:

```bash
docker swarm init --advertise-addr IP_OF_YOUR_HOST
```

You will also need to create the docker newtork if it hasn't been created:

```bash
docker network create --driver overlay --attachable scapp-net
```

Then, you need to allow excecution of theses two scripts by excecute followings commands:
```bash
chmod +x deploy.sh
chmod +x front-end/deploy.sh
```

To deploy applications and services, use the following command at root of the project :

```bash
make deploy 
```

The front-end website is listenning on the port 3000 of the host.

The back-end services are listenning on the port 80 of the host.

The interface of databases of the services are available on port host:8080/[name_of_the_service]/_utils.
There are five services names :
- cart
- user
- log
- product
- order

See API Reference for more details.