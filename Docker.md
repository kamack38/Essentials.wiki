# Docker

## Useful commands

Remove any stopped containers, volumes and all unused images

```bash
docker system prune -a
```

Remove all unused local volumes. Unused local volumes are those which are not
referenced by any containers

```bash
docker volume prune -f
```
