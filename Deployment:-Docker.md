Clone repository:
```
git clone https://github.com/snibox/snibox.git
```

Setup services:
```
./bin/docker/setup.sh
```

Generate your personal secret key:
```
./bin/docker/secret.sh
```

Set generated key to .env. You should have something like this at the top of the file:
```
# Secrets
SECRET_KEY_BASE=2be8c81574c946cd9e0a0c5022dc27291908853946aeb2ee45e327b4ac218922b0bae0fcbbd4b95172f051e4aac500b14e93f5bc1a7408fd5d8b1fb42cf01794
```

Launch [Snibox](https://github.com/snibox/snibox) at 8000 port:
```
./bin/docker/start.sh
```

To stop project:
```
./bin/docker/stop.sh
```

To restart project:
```
./bin/docker/restart.sh
```