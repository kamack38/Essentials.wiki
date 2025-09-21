# Docker

## Useful commands

Remove any stopped containers, volumes and all unused images

```bash
docker system prune -a
```

Remove all unused local volumes. Unused local volumes are those which are not referenced by any
containers

```bash
docker volume prune -f
```

## Backup

Create a new image from a container's changes

```bash
docker commit <container>
```

Save one or more images to a tar archive

```bash
docker save -o backup.tar <image>
```

Load an image from a tar archive

```bash
docker load -i backup.tar
```

- [Volume migration](https://docs.docker.com/engine/storage/volumes/#back-up-restore-or-migrate-data-volumes)
- [muesli/docker-backup](https://github.com/muesli/docker-backup)
