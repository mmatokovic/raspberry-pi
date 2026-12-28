# Raspberry-Pi

instructions for configuring Raspberry Pi Zero 2 w with docker running:
* Portainer
* AdGuard
* nginx
* certbot
* nginx proxy manager
* Heimdall

## Requirements

* Raspberry Pi Zero 2 w
* USB SD card reader adapter
* micro usb to usb for Power
* Zenmap software

## Configuration

* Using [Raspberry Pi Imager](https://www.raspberrypi.com/software/) boot [Raspberry Pi OS Lite](https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-64-bit) and configure settings
    * (Optional) Setup WiFi on a Pi Manually using `wpa_supplicant.conf` by moving a file to :/boot

* Open nmap and Quick scan `nmap -T4 -A -v 192.168.5.0/24`
    * W8 few mi for RaspberryPi to boot
    * try to see if you can see if there is a IP and green light stoped flashing
    * Login to router and check	> Active clients to see hostname and IP address and MAC address


## Installation

SSH into pi `ssh pi@raspberrypi`.

Update OS `sudo apt update && sudo apt upgrade -y`

Reboot `sudo reboot`

Install docker `sudo apt install docker.io`

### Install Portainer with Docker on Linux

First, create the volume that Portainer Server will use to store its database:
* `docker volume create portainer_data`

Then, download and install the Portainer Server container:

```
docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ee:latest

```


### Local credentials and container access

Keep credentials out of version control. The File Browser Compose file requires `FILEBROWSER_SMB_USER` and `FILEBROWSER_SMB_PASSWORD` in the local environment or an untracked `filebrowser/.env` file (restrict its permissions). Docker can expose CIFS driver options in its metadata; for a production host, prefer mounting the share outside Docker with a protected credentials file and bind-mounting the verified host mount.

Pi-hole reads its web password from `pihole/secrets/pihole_password` using Docker Compose secrets. Create that file locally with a unique strong password and restrictive permissions before starting the service. Back up the existing Pi-hole configuration before changing image versions or migrating. Never print the credentials or commit them.

Docker socket mounts give the container powerful access to the host; even a read-only mount does not restrict Docker API operations. Portainer needs host management access, and Uptime Kuma can use the socket for monitoring. Keep these services on a trusted network; remove the socket if the relevant feature is not used. Do not expose management interfaces directly to the internet. Review and pin image versions before a deployment.

- [Docker Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)
- [Pi-hole Docker configuration](https://docs.pi-hole.net/docker/configuration/)
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)

### Useful links

https://docs.portainer.io/user/kubernetes

https://docs.docker.com/engine/install/ubuntu/  
https://docs.portainer.io/start/install/server/docker/linux

https://www.youtube.com/watch?v=vBgCZvCDFh8
https://www.youtube.com/watch?v=o7nn