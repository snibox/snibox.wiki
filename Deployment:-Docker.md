1. Clone the repository:
```
git clone https://github.com/snibox/snibox.git
```

2. Setup services:
```
./bin/docker/setup
```

3. Generate your personal secret key:
```
./bin/docker/secret
```

4. Set generated key to .env. You should have something like this at the top of the file:
```
# Secrets
SECRET_KEY_BASE=2be8c81574c946cd9e0a0c5022dc27291908853946aeb2ee45e327b4ac218922b0bae0fcbbd4b95172f051e4aac500b14e93f5bc1a7408fd5d8b1fb42cf01794
```

5. Launch [Snibox](https://github.com/snibox/snibox) at 8000 port:
```
./bin/docker/start
```

To stop the project:
```
./bin/docker/stop
```

To restart the project:
```
./bin/docker/restart
```

Visit http://localhost:8000/ to view the project!