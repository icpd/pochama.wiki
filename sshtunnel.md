One key starts multiple ssh tunnels

## Usage

1. create a config file in $HOME/.config/pochama/sshtunnel.yaml, like this:
```yaml
user: "whoisix"
password: "r^!#3vC12340KjH"
privatekey: "/Users/whoisix/.ssh/id_rsa"
server: "123.45.67.89:22"
tunnels:
    - local: ":3388"
      remote: "mysql.rds.com:3306"

    - local: ":6379"
      remote: "redis.rds.com:6379"
```
or use `pochama sshtunnel --initconfig` to create this config file.

user: your ssh username
password: your ssh password, if set privatekey, will use privatekey to login
privatekey: your ssh private key
server: your ssh server

tunnels: list of tunnels
local: local listen address
remote: remote server address

You can also set the single-end server, user, privatekey and password for each tunnel

2. run `pochama sshtunnel` to start the ssh tunnels