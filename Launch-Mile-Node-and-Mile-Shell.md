## Start/stop Mile Node service

Start Mile Node

```
$ systemctl start mile
```

Check Mile Node status

```
$ systemctl status mile
```

Stop Mile Node

```
$ systemctl stop mile
```

## Launch Mile Shell  

You can either start Mile Shell on node host or on remote host.

Mile Shell connects to Mile Node through [JSON-RPC v1.0](https://www.jsonrpc.org/specification_v1) protocol.  

By default the connection will be established through raw protocol (JSON-RPC over TCP). **Currently full Mile Node functionality is supported only through JSON-RPC over HTTP/HTTPS protocol.** To connect through the HTTP/HTTPS protocol you'll need to manually configure Mile Node.

### Configure Mile Node to run Shell through the HTTP/HTTPS protocol

Open mile.conf file and modify options:

```
$ vim /etc/mile/mile.conf
```

```
XML="mile.xml"
GB="/etc/mile/genesis_block.txt"
WORKDIR="/opt/mile"
EXEC="mile"
OPT1="--passive"
OPT2="--http_server"
OPT3="--http_server_address=0.0.0.0"
OPT4="--http_server_port=4011"
OPT5="--http_server_cert=i.mile.global.pem"
DEBUG="--debug_level=error"
LOGFILE="/var/log/mile/mile.log"
```

Where:

* `--http_server` - enables HTTP/HTTPS server<br>
* `--http_server_address=0.0.0.0`
* `--http_server_port=<http port>`, where `<http port>` is any unreserved port starting from 1024. *Firewall should be properly configured to open port if port number lower than 1024*<br>
* `--http_server_cert=i.mile.global.pem` - (optional) certificate file, used for HTTPS connections


### Launch Mile Shell through the HTTP/HTTPS protocol

```
$ shell.chaos -i <http(s)://your.node.address> -p <http.port>
```

Where:<br>
`<http(s)://your.node.address>` — your node host address (for launching on node host use 0.0.0.0 or 127.0.0.1).<br>
`<http.port>` — the unreserved port specified in `mile.conf` file (e.g. 4011).

### Launch Mile Shell through the TCP protocol

You can launch Mile Shell trough the TCP protocol without any additional configuration of Mile Node. 

**Note:** Not all the features might work through the TCP protocol.

#### Start Mile Shell on same host with Mile Node:

```
$ shell.chaos
```

#### Start Mile Shell and connect to Mile Node remote host:

```
$ shell.chaos -i <your.node.address>
```
Where:<br>
`<your.node.address>` — your Node host address


### Exit from Mile Shell

```
[chaos@mile]> exit
```

For full list of available commands see [Mile Shell Commands](mile-shell-commands).