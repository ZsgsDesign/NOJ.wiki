1. Install Docker;

> To install Docker CE, you need a maintained version of CentOS 7. Archived versions aren’t supported or tested.
> The centos-extras repository must be enabled. This repository is enabled by default, but if you have disabled it, you need to re-enable it.
> The overlay2 storage driver is recommended.

```
$ sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine

$ sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2

$ sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo

$ sudo yum install docker-ce docker-ce-cli containerd.io

$ sudo systemctl start docker
```

2. You also need to install `docker-compose`;

```
$ sudo curl -L "https://github.com/docker/compose/releases/download/1.23.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

$ sudo chmod +x /usr/local/bin/docker-compose

$ docker-compose --version
```

3. Clone the `JudgeServer` from GitHub and Pull the Docker Image;

```
NOT AVAILABLE
```

4. Add `test_case` to the `/data/backend/test_case` folder,like `/data/backend/test_case/NOJ2344`.