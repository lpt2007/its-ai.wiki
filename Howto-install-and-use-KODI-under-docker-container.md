I used raspbian-lite image from link
[https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/)

I enabled ssh with first:
`sudo apt-get update`
`sudo systemctl enable ssh`
`sudo reboot`

I update host system:
`sudo apt-get upgrade -y`

run raspi-config:
`sudo raspi-config`

go to -> "Interfacing Options" -> "Camera" -> Enable,
go to -> "Advanced Options" -> "Memory Split" -> 256
go to -> "Finish" -> "Reboot"

I installed docker:
`curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh`
`sudo usermod -aG docker pi`

I Installed x11docker
`sudo apt-get install -y xdg-utils`
`wget https://raw.githubusercontent.com/mviereck/x11docker/master/x11docker -O /tmp/x11docker`
`sudo bash /tmp/x11docker --update`
`rm /tmp/x11docker`

I create folders:
`mkdir /home/pi/docker`
`mkdir /home/pi/docker/kodi`

create and edit Dockerfile:
`nano /home/pi/docker/kodi/Dockerfile`
add this:
`FROM raspbian/stretch`
`RUN apt-get update && apt-get dist-upgrade -y`
`RUN apt-get install -y fbset libraspberrypi0 kodi vlc`
`CMD kodi`

build docker container:
`sudo docker build -t kodi /home/pi/docker/kodi`

from ssh I run this:
`export DISPLAY=:0`
`x11docker --homedir /home/pi/docker/kodi --gpu -- --privileged -- kodi`

When kodi starts:
go to -> "system" -> "player settings - Expert" -> check "Allow hardware acceleration - OMXPlayer"

Enjoy. :)

todo: keyboard not working (only remote over cec)
