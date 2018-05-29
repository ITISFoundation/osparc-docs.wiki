# Docker related issues

### script does not run inside a docker container
****symptoms****:
- code checked out on a windows host
- docker container running on a windows host
- when running an error message of the following type appears:  
`'/boot.sh: source: line 2: can't open '/home/app/venv/bin/activate`
**### **solution****:
- ensure the script (e.g. boot.sh) copied into the docker image has LF (Unix type) endings and not CRLF (Windows type)

### Windows: allow using docker inside the bash subsystem
[running docker on bash on windows](https://blog.jayway.com/2017/04/19/running-docker-on-bash-on-windows/)

### Named volume mounts
****Pass volume from one container to the next (as in the sidecar)****

Container A uses a named volume mount `mountA` from the host. If A wants to pass that mount to another dynamically created container B, this volume mount becomes `PROJECT_mountA` where `PROJECT` by default is the parent directory name where the corresponding docker-compose file sits. It can be redefined as
```
docker-compose -p other_name up
```
