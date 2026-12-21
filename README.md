# Ubuntu Samba File Server

A file-sharing server built on Ubuntu Server in VirtualBox,
accessed from a Windows 10 client. Done as coursework for
Server Administration (CIS-SEA-321) at MUBAS.

## What it does
- Static IP configured with Netplan
- Shared directory served with Samba to an authenticated user
- Backups with an rsync script scheduled by cron
- Read and write access tested from Windows 10

## Setup

### 1. Static IP (Netplan)
The VM uses a bridged adapter. Interface `enp0s3`:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [172.20.10.10/28]
      routes:
        - to: default
          via: 172.20.10.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

Applied with `sudo netplan apply`.
