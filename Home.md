# Deployment notes

## Running with podman

It needs root podman to bind to port 443 because of the way TLS-ALPN challenge works for securing the API server on 443.  It must be listening directly on this port.

```
podman run -p 443:443 -v /etc/vat:/etc/vat -v /var/vat:/var/vat -v /root:/root server:latest
```

With UFW rules, iptables have to be set to accept packet forwarding on the CNI interface:

```
iptables -I CNI-FORWARD -p tcp ! -i cni-podman0 -o cni-podman0 -j ACCEPT
```

If that doesn't work, verify that `cni-podman0` is the name of the network.  Check `route` and `iptables -v -L FORWARD`

### Running in a pod

This can be useful if it eventually has more moving parts.  It runs several containers in a single namespace similar to docker compose.

```
podman pod create --name vat -p 443:443 --share net
podman run -v /etc/vat:/etc/vat -v /var/vat:/var/vat -v /root:/root server:latest
```

### Inspecting logs and managing containers

List all containers

```
podman ps -a
```

Get logs

```
podman logs <container generated name>
```

Remove old stuff - only things that are exited, will not affect running pods

```
podman rm -a
```

# Managing service with systemd

Service unit file at /etc/systemd/system/vat.service

```
[Unit]
Description=Vatinator server container
Wants=syslog.service

[Service]
Restart=always
ExecStart=/usr/bin/podman run --pod vat -v /var/vat:/var/vat -v /etc/vat:/etc/vat -v /root:/root server:latest
ExecStop=/usr/bin/podman stop -t 45 $(podman ps --format "{{.Image}} {{.Names}}" | grep server:latest | cut -d ' ' -f 2)

[Install]
WantedBy=multi-user.target
```

Then

```
systemctl daemon-reload
systemctl enable vat.service
systemctl start vat.service
```

## Backup Timers

backup.service
```
[Unit]
Description=Backs up the vat database

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup-db
```

backup.timer
```
[Unit]
Description=Runs daily db backups

[Timer]
OnCalendar=*-*-* 03:00:00

[Install]
WantedBy=timers.target
```
Then enable and start `backup.timer`.