J'installe l'image 

`docker pull dougbtv/asterisk14`

Je monte les volumes 

`docker run --name asterisk -p 10000:20000/udp -p 5060:5060/udp -p 5036:5036/udp -v /mnt/docker/asterisk:/etc/asterisk -v /mnt/docker/asterisk/sounds:/var/lib/asterisk/sounds -d andrius/alpine-asterisk:11 `