# socat

## Install

```bash
sudo pacman -Syu socat

sudo apt install -y socat

sudo yum install -y socat
```

Verify: `socat -V`

## Goal

We want to be able to call home from a remote node which we know the IP to. This will terminate to our bastion host. The bastion host will be configured to accept connectivity from an un-authneticated but secure tunnel and allow for unauthenticated reverse tunneling back to the remote node. This should allow us to login to the bastion and drop into XYZ node.

### Bastion

Generate Certificate

```bash
sudo openssl req -x509 -nodes -days 3650 -newkey rsa:2048 \
  -keyout /etc/ssl/bastion-socat.pem \
  -out /etc/ssl/bastion-socat.pem \
  -subj "/CN=bastion"
sudo chmod 600 /etc/ssl/bastion-socat.pem
```

Generate Systemd Service

```bash
[Unit]
Description=Socat Inbound Reverse Shell Bridge
After=network.target

[Service]
Type=simple
# 192.168.1.1 is the allowed public/source IP of your remote node
ExecStart=/usr/bin/socat \
  OPENSSL-LISTEN:8443,cert=/etc/ssl/bastion-socat.pem,verify=0,range=192.168.1.1/32,reuseaddr \
  TCP-LISTEN:2222,bind=127.0.0.1,reuseaddr
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
```

Manage Service

```bash
# Reload daemon
sudo systemctl daemon-reload

# Turn ON the listener
sudo systemctl start reverse-bridge

# Turn OFF the listener
sudo systemctl stop reverse-bridge

# Check connection status
systemctl status reverse-bridge
```

## Remote Side

Single shot command

```bash
# 10.10.10.10 would be the bastion target

socat OPENSSL:10.10.10.10:8443,verify=0 EXEC:"/bin/bash -l",pty,stderr,setsid,sigint,sane
```

Kill: `pkill -f "socat OPENSSL:10.10.10.10:8443"`


Loop based

```bash
while true; do
  socat OPENSSL:10.10.10.10:8443,verify=0 EXEC:"/bin/bash -l",pty,stderr,setsid,sigint,sane
  sleep 3
done
```

Kill: `pkill -f "socat OPENSSL:10.10.10.10:8443"`

Detached No-hangup

```bash
nohup bash -c 'while true; do socat OPENSSL:10.10.10.10:8443,verify=0 EXEC:"/bin/bash -l",pty,stderr,setsid,sigint,sane; sleep 3; done' >/dev/null 2>&1 &
```

Kill: `pkill -f "while true.*socat" && pkill -f "socat OPENSSL:10.10.10.10:8443"`
