## hardware
- 1x$5/month VPS (1CPU, 2gb ram, 50gb ssd)
- Arch Linux
- health dashboard: https://p.datadoghq.com/sb/0aa0fbdbd-3951b3e7fb934aa9df7ec6f1332108f2

## docker swarm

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