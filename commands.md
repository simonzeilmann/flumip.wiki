`sudo ls -la /opt/pocket-id-staging/ ~/pocket-id.env`

`printf 'APP_URL=https://id.flumip-staging.simonzeilmann.com\nENCRYPTION_KEY=%s\nTRUST_PROXY=true\n' "$(openssl rand -hex 32)" | sudo tee /opt/pocket-id-staging/pocket-id.env >/dev/null && sudo chmod 600 /opt/pocket-id-staging/pocket-id.env`

`rm -f ~/pocket-id.env`