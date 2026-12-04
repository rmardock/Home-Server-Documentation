# LAN Network Details
- Subnet - `192.168.1.0/24`
- Gateway - `192.168.1.1`
- DHCP Pool - `192.168.1.11 - 192.168.1.190`
- DNS - `192.168.1.200`
# Homelab Server (swamp)
### Host
- Hostname - `swamp`
- IP Address - `192.168.1.10`
### Docker
###### *Pihole*
- Hostname - `pihole`
- IP Address - `192.168.1.200`
###### *Syncthing*
- Hostname - `syncthing`
- IP Address - `192.168.1.201`
###### *HomeAssistant*
- Hostname - `homeassistant`
- IP Address - `192.168.1.202`
###### *Jellyfin* 
- Hostname - `jellyfin`
- IP Address - `192.168.1.204`
###### *Calibre-Web-Automated*
- Hostname - `cwa`
- IP Address - `192.168.1.205`
###### *Vaultwarden*
- Hostname - `vaultwarden`
- IP Address - `192.168.1.206`
### Docker Networks
###### *docker_macvlan*
- Network mode - `macvlan`
- Parent Interface - `enp1s0`
- Gateway - `192.168.1.1`
- Subnet - `192.168.1.0/24`
###### *reverse_proxy*
- Network mode - `bridge`
- Gateway - `172.21.0.1`
- Subnet - `172.21.0.0/16`
### Virtual Interfaces
*Macvlan-shim (Virtual Network Interface)*
- IP Address - `192.168.1.210`
- *`Traffic is routed from docker macvlan subnet through this interface for host to container communication`*
