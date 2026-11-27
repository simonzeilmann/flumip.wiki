`sudo ls -la /opt/pocket-id-staging/ ~/pocket-id.env`

`printf 'APP_URL=https://id.flumip-staging.simonzeilmann.com\nENCRYPTION_KEY=%s\nTRUST_PROXY=true\n' "$(openssl rand -hex 32)" | sudo tee /opt/pocket-id-staging/pocket-id.env >/dev/null && sudo chmod 600 /opt/pocket-id-staging/pocket-id.env`

`rm -f ~/pocket-id.env`

`simonz@v6761:~$ sudo ls -la /opt/pocket-id-staging/ ~/pocket-id.env
ls: cannot access '/opt/pocket-id-staging/': No such file or directory
ls: cannot access '/home/simonz/pocket-id.env': No such file or directory
simonz@v6761:~$ printf 'APP_URL=https://id.flumip-staging.simonzeilmann.com\nENCRYPTION_KEY=%s\nTRUST_PROXY=true\n' "$(openssl rand -hex 32)" | sudo tee /opt/pocket-id-staging/pocket-id.env >/dev/null && sudo chmod 600 /opt/pocket-id-staging/pocket-id.env
tee: /opt/pocket-id-staging/pocket-id.env: No such file or directory
simonz@v6761:~$ rm -f ~/pocket-id.env
simonz@v6761:~$ sudo docker run -d --name pocket-id-staging --restart unless-stopped --env-file /opt/pocket-id-staging/pocket-id.env -p 127.0.0.1:1411:1411 -v /opt/pocket-id-staging/data:/app/data ghcr.io/pocket-id/pocket-id:v2.19.1
docker: --env-file: open /opt/pocket-id-staging/pocket-id.env: no such file or directory

Run 'docker run --help' for more information
simonz@v6761:~$`