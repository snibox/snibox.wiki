Pull service images:
```
docker-compose pull
```

Copy .env file:
```
cp .env.production.sample .env
```

Generate your personal secret key:
```
./bin/docker/secret
```

Setup services:
```
./bin/docker/setup
```

Launch project at `localhost:80`:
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