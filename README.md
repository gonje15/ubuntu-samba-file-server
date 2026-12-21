# Ubuntu Samba File Server

A file-sharing server built on Ubuntu Server in VirtualBox,
accessed from a Windows 10 client. Done as coursework for
Server Administration (CIS-SEA-321) at MUBAS.

## What it does
- Static IP configured with Netplan
- Shared directory served with Samba to an authenticated user
- Backups with an rsync script scheduled by cron
- Read and write access tested from Windows 10
