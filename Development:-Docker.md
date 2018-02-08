# Setup dev environment using Docker

Pull service images:
```
docker-compose pull
```

Copy .env file:
```
cp .env.production.sample .env
```

Generate you personal secret key:
```
./bin/docker/secret
```

Setup services:
```
./bin/docker/setup
```

Launch project at `localhost`:
```
./bin/docker/start
```

To stop project:
```
./bin/docker/stop
```

To restart project:
```
./bin/docker/start
```