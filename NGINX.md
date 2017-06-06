J'installe l'image : 

`docker pull nginx`

Je lance l'image et je monte les volumes:

`docker run --name nginx -p 80:80 -p 443:443 -v /home/amine/siteweb:/usr/share/nginx/html:rw -d nginx`

Je rentre dans mon container:

`docker exec -ti nginx bash`

 

 
