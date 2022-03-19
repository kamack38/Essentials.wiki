# Docker

## Useful commands

Remove any stopped containers, volumes and all unused images

```docker
docker system prune -a
```

Remove all unused local volumes. Unused local volumes are those which are not referenced by any containers

```powershell
docker volume prune -f
```
