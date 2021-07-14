Docker networks are for connecting containers together. For example for connecting container for database with container for PHP.

For list of running Docker networks use command:
```bash
docker network ls
```

Shows detail about network and its linked containers (replace `db_docker_network` with name of your Docker network):
```bash
docker network inspect db_docker_network
```

Connects container to the network (replace `db_docker_network` with name of your Docker network and `php-7.1` with name of your container):
```bash
docker network connect db_docker_network php-7.1
```