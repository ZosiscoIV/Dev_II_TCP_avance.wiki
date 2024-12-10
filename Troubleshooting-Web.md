**Bontems Antoine 2TL2**

**Schoonyans Ann-Lore 2TL2**



# Exercice 1
## Identification du problème
L'adresse blog.woodytoys.lab affiche le site web principal (www.woodytoys.lab) au lieu du blog lui-même.


## Collecte des symptômes

### Links
![image](https://github.com/user-attachments/assets/a6c0202a-00aa-4541-8c90-2cda2441df18)

Lors de l'exécution depuis le poste du directeur du links, on reçoit la page WWW dans les deux cas (links http://www.woodytoys.lab/ et links http://blog.woodytoys.lab/).

### Netstat
Lors de l'exécution de la commande netstat -nlt sur le serveur web, on peut voir ceci :

![image](https://github.com/user-attachments/assets/46f6cd90-fb4e-4cc7-93b3-a9eb27f92311)

On peut en déduire que le serveur écoute sur 2 ports, le 80 et le 8000.


### Apache2ctl -S
Lors de l'exécution de la commande sur le serveur web, on peut voir que le port pour la page blog est le 8000.

![image](https://github.com/user-attachments/assets/b63118a6-d1bb-49aa-8b69-e1914aa048bd)

Si le port n'est pas précisé lors du Links, on ne peut donc pas avoir la page blog.


## Description du problème 

Lorsque le port n'est pas spécifié dans une requête, le port par défaut utilisé est le port 80. Dans la configuration des Virtual Hosts, seul l'un des deux (www) est configuré pour écouter sur le port 80, tandis que l'autre (blog) écoute uniquement sur le port 8000. Par conséquent :
* Une requête sur le port 80 ne peut pas être associée au Virtual Host du blog, car celui-ci n'écoute pas sur ce port.
* Le Virtual Host de www, étant le seul à écouter sur le port 80, traite automatiquement la requête et renvoie la page correspondante.

## Proposition de solution 

### Solution 1 :
Une solution possible est de simplement préciser le numéro de port lors de la requête :

![image](https://github.com/user-attachments/assets/eaa2bea6-0708-45c9-a236-36306e924417)

Le problème est alors résolu.

![image](https://github.com/user-attachments/assets/3ffe0e8a-e2a1-42ac-8079-a750f54065b6)


### Solution 2 :
On peut également changer le port dans le fichier de configuration du VirtualHost comme suit : 

![image](https://github.com/user-attachments/assets/661e3af1-1590-4b2e-bb69-2f7fe7b77a1c)

Il suffit ensuite de reload le service :

![image](https://github.com/user-attachments/assets/6fd46012-de3b-4c10-846f-68d557bec755)

Le site est ensuite accessible via son nom uniquement.

![image](https://github.com/user-attachments/assets/943ebd14-819a-45aa-b3f7-e2b02572398c)

![image](https://github.com/user-attachments/assets/45507132-529f-46fe-b956-150e021dd60e)



***

# Exercice 2
## Identification du problème
Le site http://www.woodytoys.lab refuse de s'afficher, par contre, la page d'accueil est bel et bien accessible via http://www.woodytoys.lab/index.html.  Le blog, quant à lui, est accessible dans les 2 cas.

## Collecte des symptômes

### Apache2ctl -S

![image](https://github.com/user-attachments/assets/16e01059-4fd7-4f43-b8f7-0641ec51acb0)

La configuration ne semble pas présenter de problèmes flagrants lors de l'exécution de la commande sur le serveur web.

### Fichier access.log

![image](https://github.com/user-attachments/assets/92827725-c851-4db2-9a5a-1323b9519452)

On peut remarquer que la requête où le "index.html" n'est pas spécifié depuis le poste directeur aboutit en une erreur 404, ce qui peut également être constaté via un links :

![image](https://github.com/user-attachments/assets/237a07d5-3171-4e0f-9192-ba685b56eeb5)

### Réflexion

Le problème pourrait se trouver au niveau du module dir.conf sur le serveur web, mais le problème serait alors identique pour les deux pages, le problème pourrait donc venir de la config de la page WWW.


## Description du problème 

En allant jeter un oeil dans la config de la page WWW, il est possible de voir ceci :

![image](https://github.com/user-attachments/assets/ac55ef15-fd0f-46c8-92aa-46da4e42b065)

On peut y voir la directive DirectoryIndex qui prend comme valeur "home.html".
Cette directive est également présente dans le module dir.conf mais prend ici la valeur "index.html".
Celle qui sera prise pour la page est donc celle présente directement dans la config, donc ici, "home.html".

Le problème ici est donc que lors d'une requête sans chemin précisé, le fichier pris par défaut est celui de la directive DirectoryIndex, dans le cas de la page blog, tout va bien car c'est celle par défaut du dir.conf qui est prise en compte mais dans celui de la page WWW, le fichier cherché est "home.html", qui n'existe donc pas et ne peux pas être trouvé par le serveur.

## Proposition de solution 

Une solution possible serait de tout simplement renommer le fichier "index.html" de la page WWW en "home.html".

Une autre serait de simplement retiré la directive DirectoryIndex du fichier de config de la page WWW ou de la remettre à la valeur "index.html".

![image](https://github.com/user-attachments/assets/83d21b67-cb49-451b-b402-0e382ad84169)

Il suffit ensuite de reload le service :

![image](https://github.com/user-attachments/assets/6fd46012-de3b-4c10-846f-68d557bec755)

Tout fonctionne ensuite correctement lorsqu'on réalise un links http://www.woodytoys.lab/ comme illustrer ci-dessous : 

![image](https://github.com/user-attachments/assets/a08a4f06-8fd0-41ee-99ac-ef289f608966)




