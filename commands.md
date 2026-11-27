`sudo mkdir -p /opt/pocket-id-staging/data`

`printf 'APP_URL=https://id.flumip-staging.simonzeilmann.com\nENCRYPTION_KEY=%s\nTRUST_PROXY=true\n' "$(openssl rand -hex 32)" | sudo tee /opt/pocket-id-staging/pocket-id.env >/dev/null && sudo chmod 600 /opt/pocket-id-staging/pocket-id.env`

`sudo docker run -d --name pocket-id-staging --restart unless-stopped --env-file /opt/pocket-id-staging/pocket-id.env -p 127.0.0.1:1411:1411 -v /opt/pocket-id-staging/data:/app/data ghcr.io/pocket-id/pocket-id:v2.19.1`

`sudo docker ps --filter name=pocket-id-staging --format '{{.Status}}'`

`curl -s http://127.0.0.1:1411/.well-known/openid-configuration | head -c 200`