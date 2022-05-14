## hardware
- 1x$5/month VPS (1CPU, 2gb ram, 20gb ssd)
- Arch Linux
- health dashboard: https://p.datadoghq.com/sb/0aa0fbdbd-3951b3e7fb934aa9df7ec6f1332108f2

```
                   -`
                  .o+`                 cia-1
                 `ooo/                 OS: Arch Linux
                `+oooo:                Kernel: x86_64 Linux 5.9.1-arch1-1
               `+oooooo:               Uptime: 1d 20h 9m
               -+oooooo+:              Packages: 377
             `/:-:++oooo+:             Shell: zsh 5.8
            `/++++/+++++++:            Disk: 19G / 21G (94%)
           `/++++++++++++++:           CPU: Intel Core (Haswell, no TSX) @ 2.095GHz
          `/+++ooooooooooooo/`         GPU: Cirrus Logic GD 5446
         ./ooosssso++osssssso+`        RAM: 528MiB / 1935MiB
        .oossssso-````/ossssss+`
       -osssssso.      :ssssssso.
      :osssssss/        osssso+++.
     /ossssssss/        +ssssooo/-
   `/ossssso+/:-        -:/+osssso+-
  `+sso+:-`                 `.-/+oso:
 `++:.                           `-/+/
 .`                                 `/
```

## nameservers
TODO

## https/ssl certificate management

To renew the certs use `certbot`:

```bash
sudo certbot renew
```

## host setup

### user configuration
TODO

### nginx (on the host)
nginx is used on the host to multiplex between the prod and staging apps as well as manage ssl support using certbot.

#### log permissions

For some reason nginx logs need a certain permission.

```bash
sudo chmod -R 766 /var/log/nginx/crossroadsajax.church
```
seems to do the trick

#### viewing logs

```bash
sudo systemctl status nginx.service
```

#### certbot

### data
The app currently requires a working directory on the host to store data. The data consists of a database file (`db.sqlite3`) and a `media` directory to store user uploaded content.

## static files
Static file serving is a bit tricky because they are handled differently in dev than they are in staging/prod. The Django dev server will serve static assets for convenience (so they don't have to be re-collected every time).

In prod it's not desirable for Django to be managing the assets. They are built using
```bash
python manage.py collectstatic
```
which will build and store the assets to the `./static` directory of the project. This is run when building the docker image so the assets are baked into the container. These are then served with an nginx container.

This also means that there are different nginx configurations between dev and prod. The dev nginx does not have to deal at all with static files and the prod nginx does.


## docker swarm

[docker swarm](https://docs.docker.com/engine/swarm/) is used to orchestrate the app.

### registry
A service has to be published to a registry for swarm workers to pull down. Originally github packages were being used but due to https://github.com/moby/moby/issues/34153 the switch was made to the new github container registry (ghcr).

### deploying

## secrets
Secrets are managed with [docker secrets](https://docs.docker.com/engine/swarm/secrets/). Secrets have to be created on a manager node in the swarm.

To create a secret:

```bash
docker secret create django_secret -
# or from a secret stored in a file
cat django_secret.txt | docker secret create django_secret - 
```

Note that secrets are not and can not be stored in environment variables.

A service must list a secret in its definition in order to access it.

```yaml
services:
  app:
    secrets:
      - django_secret

secrets:
  django_secret:
    external: true  # created with docker secrete
    # or
    file: ./django_secret.txt  # must be available on the host
```

This will mount the secret as a file at `/run/secrets/django_secret`.


## docker registry
In order to support the docker swarm a registry is required.

- https://docs.docker.com/registry/
- hosted at https://registry.crossroadsajax.church

### set-up

- Create a new A-record for registry.crossroadsajax.church
- Edit the nginx configuration to handle the subdomain

```bash
sudo vim /etc/nginx/nginx.conf
```
```nginx
http {
    server {
         server_name registry.crossroadsajax.church;  # this probably has to come before the crossroadsajax.church entry
         location / {
              proxy_pass http://localhost:7999;
         }
    }
}
```

- restart nginx

```bash
sudo systemctl restart nginx.service
```

- generate https/tls certificates for the subdomain and update the nginx config

```bash
sudo certbot --nginx
```

- test that nginx is working correctly by starting up a basic server on port 7999

```bash
mkdir /tmp/test
python -m http.server 7999 --directory /tmp/test
# navigate to https://registry.crossroadsajax.church/ and check that the server is accessible
```

### references
- https://certbot.eff.org/docs/using.html#certbot-commands
- https://wiki.archlinux.org/index.php/Certbot
- https://docs.docker.com/registry/deploying
- https://docs.docker.com/registry/deploying/#deploy-your-registry-using-a-compose-file
- https://gist.github.com/u1i/1ec704b5c099b407875128fe0b864735
- https://docs.github.com/en/free-pro-team@latest/actions/guides/publishing-docker-images

## help

### i'm running out of disk space

`ncdu` can be used to figure out where space is being used.

This is probably due to docker left-overs

```bash
docker system df
```

will print out usage and how much space is reclaimable

```bash
docker system prune
```

Some space might also be taken up by old arch packages. `pacman` does not delete older packages so that they can be rolled back if need-be. To clean up the pacman cache:

```
pacman -Sc
```

or used up by a bunch of logs

```
# clear out anything older than 2 days
journalctl --vacuum-time=2d
```


### github is down

Fortunately the app can still be deployed quite easily manually in the event that github does down. Since the apps are defined in docker-compose files, docker-compose can be used to run the app in prod.

```
ssh crossroadsajax.church
cd prod
# git clone from a mirror or scp/rsync the code to the server into the prod directory
docker-compose up -d -f docker-compose.yml -f prod.yml
```

### the new release is broken
docker swarm has a [rollback feature](https://docs.docker.com/engine/reference/commandline/service_rollback/).

## the app didn't update for some reason
Yeah this might be a race condition with uploading the package to the registry. An update can be triggered with

```bash
DOCKER_HOST=ssh://kyle@crossroadsajax.church docker stack deploy -c docker-compose.yml -c prod.yml --with-registry-auth prod
```

### how to get a shell into the running app containers

```sh
$ docker ps
CONTAINER ID        IMAGE                                            COMMAND                  CREATED             STATUS                  PORTS                NAMES
8cf8163a3eb3        ghcr.io/crossroadsinajax/app:staging             "sh -c 'python manag…"   12 hours ago        Up 12 hours                                  staging_app.1.v2wkirsjrp60juy0ozi4e6dlf
```

```sh
$ docker exec -it 8cf8163a3eb3 fish
Welcome to fish, the friendly interactive shell
root@8cf8163a3eb3 /app# 
```


### backup

```sh
docker exec -i <db container hash> /bin/bash -c "PGPASSWORD=password pg_dump --username postgres crossroads" > dump.sql
```