Welcome to the docker wiki!

### Docker Restart policy
1. * `no` Do not automatically restart the container. (the default)

2. * `on-failure` Restart the container if it exits due to an error, which manifests as a non-zero exit code.

3. * `always` Always restart the container if it stops. If it is manually stopped, it is restarted only when Docker daemon restarts or the container itself is manually restarted.

4. * `unless-stopped` Similar to always, except that when the container is stopped (manually or otherwise), it is not restarted even after Docker daemon restarts.
> * `$ docker run -d --restart unless-stopped redis`
> * `$ docker update --restart unless-stopped redis`
* And this command will ensure all currently running containers will be restarted unless stopped.
> * `$ docker update --restart unless-stopped $(docker ps -q)`

### all continer will stop
`> docker stop $(docker ps -a -q)`

### all container start
`> docker start $(docker ps -a -q)`

### Limited memory use while creating
`> docker run -d -P --restart always --memory 500M nginx`