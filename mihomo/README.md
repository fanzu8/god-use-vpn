
## Usage

### use in terminal

run linux binary in terminal
```bash
gunzip mihomo-linux-<xxx>.gz 
chmod +x mihomo-linux-<xxx>

# maybe deps mmdb
cp Country.mmdb ~/.config/mihomo/Country.mmdb

# run
./mihomo-linux-<xxx> -f config
```

requeried proxy terminal:
```bash
export https_proxy=http://127.0.0.1:<port> http_proxy=http://127.0.0.1:<port> all_proxy=socks5://127.0.0.1:<port>
```

### use in Docker
dockerd proxy configuration:
```bash

# configure file
/lib/systemd/system/docker.service
or
/etc/systemd/system/multi-user.target.wants/docker.service -> /usr/lib/systemd/system/docker.service

# append to docker service file
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:<port>/"
Environment="HTTPS_PROXY=http://127.0.0.1:<port>/"
...

# reload and restart docker service
systemctl daemon-reload 
systemctl restart docker
```
