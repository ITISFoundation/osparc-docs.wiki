# script does not run inside a docker container
### symptoms:
- code checked out on a windows host
- docker container running on a windows host
- when running an error message of the following type appears:  
`'/boot.sh: source: line 2: can't open '/home/app/venv/bin/activate`
### solution:
- ensure the script (e.g. boot.sh) copied into the docker image has LF (Unix type) endings and not CRLF (Windows type)