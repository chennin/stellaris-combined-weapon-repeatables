# Making

`./make.py`

# Uploading

```
STEAMUSER=
podman run --rm -v $PWD:/code:ro -v steamcmd-root:/root/.local/share/Steam -it index.docker.io/steamcmd/steamcmd:debian-13 \
  +login $STEAMUSER +workshop_build_item /code/steamcmd.txt +quit
```
