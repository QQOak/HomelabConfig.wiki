Welcome to the HomelabConfig wiki!

# Configuration of ubuntu server 21.10

Ubuntu server 21.10 64bit armhf chosen as the official RabbitMQ ARM docker image seems to need a 64bit host.

## Postinstallation
```
sudo apt get
sudo apt update
```
(obviously!)

## Enable control of the CPU/Case & POE+ Hat fan
Ubuntu doesn't control the official Raspberry Pi fan, or the POE+ Hat fan as part of the standard installation.

Add the following to /boot/firmware/config.txt:

```
dtoverlay=gpio-fan,gpiopin=14,temp=80000
```

where 800000 is degrees * 1000, so 80 degrees in this case.

## Installation of Docker

### Portainer

### Docker container repo

### RabbitMQ