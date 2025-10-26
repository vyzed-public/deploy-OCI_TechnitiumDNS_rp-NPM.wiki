## Understanding `systemd` services and `systemctl`-based utilities

### Listing `systemd` services

To list services in a Linux system using `systemd`, the `systemctl` command is the primary tool. 

Here are the key commands to help you manage and view services effectively.

#### List _All_ Services
To see all loaded services, whether they are active or not, use:
```
systemctl list-units --type=service
systemctl list-units --type=service | grep resolved
```

#### List _Active_ Services
To filter and display only the currently running services, use:
```
systemctl list-units --type=service --state=active
```

#### Check _Specific_ Service Status
To check the status of a specific service, such as `sshd`, use:
```
systemctl status sshd
systemctl status systemd-resolved
systemctl status systemd-resolved.service
```


---

### Useful `systemctl` commands for Troubleshooting `resolved` services:
Check your existing IP address(es):
```
ip a
```

---

```
sudo netplan try
```
```
sudo netplan apply
```

---

```
systemctl list-units --type=service | grep resolved
```
```
systemctl status systemd-resolved
```
```
systemctl restart systemd-resolved
```
```
systemctl restart systemd-resolved.service
```

---

```
systemd-analyze cat-config systemd/resolved.conf
```

---

```
resolvectl status
```
`resolvectl status wlo1`
```
resolvectl flush-caches
```

---

### _More?_ (DDG): [systemd list services](https://duckduckgo.com/?t=lm&q=systemd%20list%20services&ia=web)
