## Pihole-Unbound
- **Host**: pihole (192.168.1.200)
- **Ports**: 443, 53, 80, 67
- **Storage**: /etc/pihole (Docker Volume)
- **Access**: http://pihole.swamp/admin
- **Notes**: Image has unbound in the same container for recursive DNS
## Traefik
- **Host**: swamp (192.168.1.10)
- **Ports**: 8080, 80, 443, 8095
- **Storage**: /etc/traefik (Docker Volume)
- **Access**: http://traefik.swamp (http basic auth)
	- **Depends On**: 
		- pihole (192.168.1.200) for local DNS resolutions
		- step-swamp (192.168.1.10) for tls certificates
- **Notes**: Reverse proxy for all docker services with web interfaces
## Filebrowser
- **Host**: swamp (192.168.1.10)
- **Ports**: 80
- **Storage**: /config, /database (Docker Volumes)
- **Access**: https://filebrowser.swamp (user accounts)
- **Notes**: 
## Syncthing
- **Host**: syncthing (192.168.1.201)
- **Ports**: 8384
- **Storage**: /var/syncthing, /var/sync2 (Docker Volumes)
- **Access**: https://syncthing.swamp (user accounts)
- **Notes**: Used for syncing images, notes, backups, certificates, etc.
## HomeAssistant
- **Host**: homeassistant (192.168.1.202)
- **Ports**: 8123
- **Storage**: /config (Docker Volumes)
- **Access**: https://ha.swamp (user accounts)
- **Notes**: HTTPS is required for homeassistant in docker
## SearXNG
- **Host**: swamp (192.168.1.10)
- **Ports**: 8080
- **Storage**: /etc/searxng, /var/cache/searxng (Docker Volumes)
- **Access**: https://searxng.swamp
- **Notes**: 
## Wireguard
- **Host**: swamp (192.168.1.10)
- **Ports**: 51820-51821
- **Storage**: /etc/wireguard (Docker Volume)
- **Access**: https://wg.swamp (Webui, Admin Login), Tunnel connection (Public.IP:51820, Private Key)
- **Notes**: 
## Vaultwarden
- **Host**: vaultwarden (192.168.1.206)
- **Ports**: 80
- **Storage**: /data (Docker Volume)
- **Access**: https://vw.swamp (user account)
- **Notes**: 
## Baikal
- **Host**: swamp (192.168.1.10)
- **Ports**: 80
- **Storage**: /var/www/baikal/config, /var/www/baikal/Specific (Docker Volumes)
- **Access**: https://baikal.swamp, CalDAV (/.well-known/caldav)
- **Notes**:
## Calibre Web Automated (CWA)
- **Host**: cwa (192.168.1.205)
- **Ports**: 8083
- **Storage**: /config, /calibre-library, /cwa-book-ingest (Docker Volumes)
- **Access**: https://library.swamp
- **Notes**: 
## Step-CA
- **Host**: swamp (192.168.1.10)
- **Ports**: 9000
- **Storage**: ${HOME}/.step
- **Access**: https://step.swamp:9000/acme/acme/directory
- **Notes**: Certificate Authority provides TLS certificates to services with Traefik via ACME
## Swamp Web
- **Host**: swamp (192.168.1.10)
- **Ports**: 80, 443
- **Storage**: /var/www/html (Docker Volume)
- **Access**: https://home.swamp
- **Notes**: PHP and MySQL backend for user auth and preferences. Image updated with PHP vulnerability fixes 10/29/26
## FreshRSS
- **Host**: swamp (192.168.1.10)
- **Ports**: 443
- **Storage**: /config (Docker Volume)
- **Access**: https://freshrss.swamp
- **Notes**: RSS feed aggregator with support for multiple accounts. For use in browser or with 3rd party rss feed clients (ex. Cappy Reader for Android)
## Gluetun
- **Host**: swamp (192.168.1.10)
- **Ports**: 8080 (for connected containers)
- **Storage**: none
- **Access**: Shell in terminal
- **Notes**:
## qBittorrent
- **Host**: swamp (192.168.1.10)
- **Ports**: 8080
- **Storage**: /config, /downloads (Docker Volumes)
- **Access**: https://qb.swamp
- **Notes**:
## Jellyfin
- **Host**: jellyfin (192.168.1.204)
- **Ports**: 8096
- **Storage**: /config, /cache, /media, /media2 (Docker Volume)
- **Access**: https://jellyfin.swamp
- **Notes**: 
