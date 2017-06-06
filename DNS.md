# Pour mettre en place le service DNS:
J'ai utilisé l'image Docker de l'un de mes partenaires, Christophe. 
Dans mon terminal je commence par installer l'image grâce à la commande suivante: 

`docker pull superkumkum/docker-bind`

Pour lancé l'image et monter les volumes j'utilise la commande suivante:

`docker run -d --name bind --publish 53:53/udp --publish 53:53/tcp --volume /srv/docker/bind:/data superkumkum/docker-bind`

Le container est maintenant créé. Pour "rentrer" dans mon container j'utilise la commande suivante: 

`docker exec -ti bind bash`

Une fois dans mon container je peux accéder au fichier de configuration de Bind. 

Je modifie 2 fichier de config : 
- named.conf.local

Je déclare ma zone : 

`zone "wt9.ephec-ti.be" {
	type master;
	file "/etc/bind/db.wt9.ephec-ti.be";
};`

- named.conf.options

On édite le fichier:

 ` forwarders {
		8.8.4.4;
	 };
`

Et enfin pour finir on créer un fichier de zone correspondant à notre domaine.
Fichier de zone: db.wt9.ephec-ti.be





`;`
`;`

`$TTL 604800`     
`$ORIGIN wt9.ephec-ti.be.`
`@       IN SOA  ns1.wt9.ephec-ti.be. admin.wt9.ephec-ti.be. (`
                                1
                                3600
                                3000   
                                4619200
                                604800)
                                

`@               IN      NS      ns1.wt9.ephec-ti.be.`
`@		IN	NS	ns2.wt9.ephec-ti.be.`
`ns1             IN      A       151.80.119.133`
`ns2		IN	A	151.80.119.133`
`web             IN      A       151.80.119.133`
`www             IN      CNAME	web`
`

