Put Pocket ID on NPM's Docker network and forward to it by container name. Then it doesn't need a port on the host at all.

1. Find NPM's network:

docker ps --format '{{.Names}}' | grep -i -E 'npm|proxy'
docker inspect <npm container> --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}'

For an NPM started with docker compose this is usually <folder>_default. If it only shows bridge, see the note at the end.

2. Start Pocket ID on that network, with no published port. If you already ran the earlier command, remove that container first with sudo docker rm -f pocket-id-staging. The data and key in /opt/pocket-id-staging stay.

sudo docker run -d --name pocket-id-staging --restart unless-stopped --network <npm network> --env-file /opt/pocket-id-staging/pocket-id.env -v /opt/pocket-id-staging/data:/app/data ghcr.io/pocket-id/pocket-id:v2.19.1

3. In NPM's proxy host for id.flumip-staging.simonzeilmann.com:

Scheme http
Forward Hostname / IP: pocket-id-staging
Forward Port: 1411
SSL tab: request a Let's Encrypt certificate and enable Force SSL

Check:

curl -s https://id.flumip-staging.simonzeilmann.com/.well-known/openid-configuration | head -c 200

Run this on the staging host itself. The FLUMIP server reaches Pocket ID the same way, through the public name and NPM. If you get JSON with "issuer":"https://id.flumip-staging.simonzeilmann.com", both the proxy and the route back from the host work.

If NPM is only on the default bridge network: container names don't resolve there. Create a shared network and attach both containers. The docker run command above then uses --network proxy.

sudo docker network create proxy && sudo docker network connect proxy <npm container>