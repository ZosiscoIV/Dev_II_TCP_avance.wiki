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


### apache2ctl -S
Lors de l'exécution de la commande, on peut voir que le port pour la page blog est le 8000.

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

## Collecte des symptômes

### Outils 1

### Outils 2

## Description du problème 

## Proposition de solution 
