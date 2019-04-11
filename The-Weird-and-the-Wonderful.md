# Docker related issues

Learning from our own mistakes ... a collection of unexpected issues and some workarounds to avoid the pain

### docker image is not runnable when build under linux
****symptoms****:
- portainer logs are not showing anything, checking manually on the running node also shows nothing
- ENTRYPOINT and CMD are defined before a FROM clause

****solution****:
- move the ENTRYPOINT and CMD after the last FROM clause


***

### script does not run inside a docker container
****symptoms****:
- code checked out on a windows host
- docker container running on a windows host
- when running an error message of the following type appears:  
`'/boot.sh: source: line 2: can't open '/home/app/venv/bin/activate`

****solution****:
- ensure the script (e.g. boot.sh) copied into the docker image has LF (Unix type) endings and not CRLF (Windows type)


***

## Windows: allow using docker inside the bash subsystem
#### using symlinks

[running docker on bash on windows](https://blog.jayway.com/2017/04/19/running-docker-on-bash-on-windows/)


#### using a TLS connexion from the linux client ([WSL]) to the windows docker engine (better)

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
5. Create a docker setup script in home folder that will automatically mount the c drive such that docker-compose is happy and start the docker-relay Go script.
```bash
nano setup_docker.sh
```
copy-paste the following script:
```bash
#!/bin/bash
echo "linking /c to /mnt/c"
if [ ! -e /c ]; then
  sudo mkdir /c;
fi
sudo mount --bind /mnt/c /c
echo "starting docker relay.."
sudo ./docker-relay &
```
***

### Named volume mounts
****Pass volume from one container to the next (as in the sidecar)****

Container A uses a named volume mount `mountA` from the host. If A wants to pass that mount to another dynamically created container B, this volume mount becomes `PROJECT_mountA` where `PROJECT` by default is the parent directory name where the corresponding docker-compose file sits. It can be redefined as
```
docker-compose -p other_name up
```

***

### Mounting folders in the [WSL]'s home directory

- if you open [WSL] console, your home directory is actually at ``%userprofile%\AppData\Local\lxss\home`` in the windows file system
- If you try mounting volumes within the [WSL]'s home directory into a docker container you will find that it does not work out of the box:
```shell
 cd
 docker run -it -v $(pwd):/devel alpine /bin/sh -c "ls /devel"
```
- [vscode] is also having troubles recognizing the paths, e.g. when opening terminal for a given path 
- The reason seems related with the permissions associated to that folder although I still did not investigated

- Proposed **workaround**: avoid home and checkout all your code outside, e.g. under ``/c/devp``


***

## Windows: Volume mount does not work

Symptom: You cannot mount windows host volumes into your docker image anymore using docker run -v a:b ?
Solution: Got to the docker daemon settings --> Shared Drives and uncheck the relevant drives, apply, check the relvant drives, apply. And there you go. Typically happens after you switch from windows to linux container and vice versa

![volume_mount](https://user-images.githubusercontent.com/33161876/55971135-2d2d7080-5c81-11e9-8536-29197ab40d64.gif)
***

<!--  KEEP THE BOTTOM ONLY FOR REFERENCES -->

[WSL]:https://docs.microsoft.com/en-us/windows/wsl/install-win10
[vscode]:https://code.visualstudio.com/