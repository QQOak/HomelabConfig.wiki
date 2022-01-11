Welcome to the HomelabConfig wiki!

# Configuration of ubuntu server 21.10

Ubuntu server 21.10 64bit armhf chosen as the official RabbitMQ ARM docker image seems to need a 64bit host.

## Postinstallation

### Update (obviously!)
```
sudo apt get
sudo apt update
```

When i did this, it needed a restart as there was a newer kernel version available.

### Hostname

## Enable control of the CPU/Case & POE+ Hat fan
Ubuntu doesn't control the official Raspberry Pi fan, or the POE+ Hat fan as part of the standard installation.

Add the following to /boot/firmware/config.txt:

```
dtoverlay=gpio-fan,gpiopin=14,temp=80000
```

where 800000 is degrees * 1000, so 80 degrees in this case.

## Installation of Docker

### Docker engine

Use the reposistory method.  Details are available here: https://docs.docker.com/engine/install/ubuntu/

1. Update the apt package index and install packages to allow apt to use a repository over HTTPS:
```bash
sudo apt install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```
(all of these seemed to be already installed when i ran the update)

2. Add Docker’s official GPG key:
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

3. Set up the stable repository.
```
 echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

4. Install docker engine
```
 sudo apt-get update
 sudo apt-get install docker-ce docker-ce-cli containerd.io
```

5. Verify that Docker Engine is installed correctly by running the hello-world image.
```
sudo docker run hello-world
```


### Portainer

```
sudo docker volume create portainer.data

sudo docker run -d -p 8000:8000 -p 9443:9443 --name portainer \
    --restart=always \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v portainer.data:/data \
    cr.portainer.io/portainer/portainer-ce
```

SSL Certificate


### Docker container repo

### RabbitMQ
```
sudo docker run -d --restart always --hostname my-rabbit --name rabbitmq -p 15672:15672 -p 5672:5672 -v rabbitmq.data:/var/lib/rabbitmq rabbitmq:3-management
```