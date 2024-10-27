# Description
In this lab I joined a Linux Apache server to my domain using realms.

## Commands
### sudo yum install epel-release
### sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
### realm discover nathan.local
### sudo realm join nathan.local -U nathan.kreit-adm
### realm list