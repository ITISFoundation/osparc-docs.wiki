# Docker related issues

### docker image is not runnable when build under linux
****symptoms****:
- portainer logs are not showing anything, checking manually on the running node also shows nothing
- ENTRYPOINT and CMD are defined before a FROM clause

****solution****:
- move the ENTRYPOINT and CMD after the last FROM clause

### script does not run inside a docker container
****symptoms****:
- code checked out on a windows host
- docker container running on a windows host
- when running an error message of the following type appears:  
`'/boot.sh: source: line 2: can't open '/home/app/venv/bin/activate`

****solution****:
- ensure the script (e.g. boot.sh) copied into the docker image has LF (Unix type) endings and not CRLF (Windows type)

### Windows: allow using docker inside the bash subsystem

## using symlinks

[running docker on bash on windows](https://blog.jayway.com/2017/04/19/running-docker-on-bash-on-windows/)

## using a TLS connexion from the linux client to the windows docker engine

1. [The workflow](https://blogs.msdn.microsoft.com/commandline/2017/12/08/cross-post-wsl-interoperability-with-docker/)
2. [Installation of docker in WSL](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
3. [Installation of docker-compose in WSL](https://docs.docker.com/compose/install/#install-compose)
4. The following shall be done to ensure correct mounting of volumes in docker from WSL (https://github.com/Microsoft/WSL/issues/1854):
```bash
sudo mkdir /c
sudo mount --bind /mnt/c /c
cd /c/path/to/project
docker-compose ...
```

### Named volume mounts
****Pass volume from one container to the next (as in the sidecar)****

Container A uses a named volume mount `mountA` from the host. If A wants to pass that mount to another dynamically created container B, this volume mount becomes `PROJECT_mountA` where `PROJECT` by default is the parent directory name where the corresponding docker-compose file sits. It can be redefined as
```
docker-compose -p other_name up
```
