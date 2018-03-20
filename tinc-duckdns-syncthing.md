# Tinc with DuckDNS and Syncthing

This is an example of a simple Tinc environment:
  - Tinc connects two sites (siteA and siteB)
  - DuckDNS add a static address for the sites. Because the sites don't have static IP address (or have multiple WAN connections with automatic failover)
  - Syncthing syncronizes the Tinc site config files between the tinc hosts

## Prerequisites

  - setup a port forward for the tinc ports to the tinc host on the company's WAN router
  - setup a custom route on the company's router (default GW) to LAN network of another site, the gateway is the tinc host


## Configuration parameters

Use this parameters on site's docker-compose file.

| Parameter | value on siteA | value on siteB | note |
|---|---|---|---|
|SUBDOMAINS|mycompany-siteA|mycompany-siteB| example: mycompany-sitea.duckdns.org |
|TOKEN|||this is your DUCKDNS API token|
|SITENAME|siteA|siteB| |
|PORT|6955|7955|
|PUBADDR|mycompany-sitea.duckdns.org|mycompany-siteb.duckdns.org|
|LANIP|192.168.0.253|192.168.99.253|
|SUBNET|192.168.0.0/24|192.168.99.0/24|

## Docker host

Basic install commands of the docker host:

```
apt-get update && apt-get install -y curl git
curl -S -L get.docker.com | bash -
curl -L https://github.com/docker/compose/releases/download/1.19.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```

`mkdir /srv/duckdns && vi /srv/duckdns/docker-compose.yml`
```
version: '3'

services:
  duckdns:
    image: linuxserver/duckdns
    environment:
      - SUBDOMAINS=mycompany-sitea
      - TOKEN=YOUR_DUCKDNS_TOKEN
    volumes:
      - /etc/localtime:/etc/localtime:ro
    restart: always
    network_mode: host
```
docker-compose -f /srv/duckdns/docker-compose.yml up -d

`mkdir /srv/tinc && curl -L -k -o /srv/tinc/docker-compose.yml https://raw.githubusercontent.com/crocandr/docker-tinc/master/docker-compose_syncthing.yml`

Edit the docker-compose file and define site data:
`vi /srv/tinc/docker-compose.yml`
  - SITENAME
  - PORT
  - PUBADDR
  - LANIP
  - SUBNET
```
docker-compose -f /srv/tinc/docker-compose.yml up -d
chmod 777 /srv/tinc/sync/config
chmod 777 /srv/tinc/tinc/config
```

- Configure Syncthing to sync the site config files between the Tinc hosts of the sites.
  - Open the Syncthing web UI URL
    - http://mycompany-sitea.duckdns.org:8384
    - http://mycompany-siteb.duckdns.org:8384
  - copy the ID from the "Actions" - "Show ID" menu
  - add the ID on the other host with "Add remote device" button and check the "Default folder" at the end of the form 
- wait 2-5 mins
- Restart the tinc stack to connect to all other hosts: `docker-compose -f /srv/tinc/docker-compose.yml restart`

## Problems

- If any docker container restart continuously, check the container's log. Maybe a permission error or other small misconfiguration occurs an error.
```
docker ps -a
docker-compose -f /srv/tinc/docker-compose.yml logs
```

- If tinc not connects, check the site config files on the docker hosts:
```
cat /srv/tinc/tinc/config/*
```

