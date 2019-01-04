Hydrophone can be tested with docker compose by making some small changes in docker-compose.yml and making changes in local /etc/host

docker-compose.yml
```
HYDROPHONE_HOST=host.docker.internal
# HYDROPHONE_HOST=hydrophone
```

and then add the floowing hakken line in your local host:
- Windows: C:\Windows\System32\drivers\etc\hosts
- Linux: /etc/hosts

```
127.0.0.1   hakken
```
