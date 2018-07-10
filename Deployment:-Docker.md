1. Clone the repository:
```
git clone https://github.com/snibox/snibox.git
```

2. Setup services:
```
./bin/docker/setup
```

3. Launch [Snibox](https://github.com/snibox/snibox) at 8000 port:
```
./bin/docker/start
```

- to stop:
```
./bin/docker/stop
```

- to restart:
```
./bin/docker/restart
```

Visit http://localhost:8000/ to view the project!

4. To update project:
```
git pull
```
```
./bin/docker/setup
```