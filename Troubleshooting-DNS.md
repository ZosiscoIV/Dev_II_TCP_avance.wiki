**Bontems Antoine 2TL2**


Comme précisé oralement jeudi 21/11, les "forwards only" manquant n'étant pas intentionnels, ils ne sont pas précisés dans se rapport.


# Exercice 1
## Identification du problème
Les pings sur les noms ne fonctionnent pas, que ce soit interne ou externe (bad address pour www.google.com tout comme pour www.woodytoys.lab) 

## Collecte des symptômes


### Dig
Sur le poste du directeur (dig @192.168.0.2 soa.woodytoys.lab)
![](https://github.com/ZosiscoIV/Dev_II_TCP_avance/blob/main/image-t1-1.png)

Pas d'IP en retour et status : REFUSED. Dans les logs du resolveur, on peut également voir qu'il a refusé de répondre mais qu'il a bien reçu la demande.
En revanche, aucun problème pour ce même dig sur l'ip du SOA (dig @192.168.0.3 soa.woodytoys.lab) qui renvoie bien l'IP demandée avec le status : NOERROR

### Fichier named.conf du resolveur (comme le SOA répond correctement mais pas le resolveur pour le dig ci-dessus, le problème est probablement au niveau du résolveur et/ou entre le résolveur et le SOA)
![](https://github.com/ZosiscoIV/Dev_II_TCP_avance/blob/main/image-t1-2.png)

L'addresse IP du réseau dans allow-recursion est incorrecte, cela pourrait expliquer le fait que le résolveur refuse de répondre aux requêtes bien qu'il les reçoit (allow-recursion étant les adresses pour lesquelles le résolveur accepte de faire des requêtes récursives pour répondre aux query)

## Description du problème 
Dans le fichier de configuration du résolveur, le allow-recursion est incorrect, ce qui empêche les machines du réseau 192.168.0.0/24 de faire des requêtes au résolveur.
Le lien entre tout les symptômes était que les pings ne fonctionnaient pas sur les noms uniquement et que tout ce qui devait être fait au niveau du résolveur ne fonctionnait pas (ping extérieur au réseau et également intérieur ne fonctionnant pas donc le SOA ne gérant pas l'extérieur, il n'était pas le principal suspect mais aurait pu être impliqué).

## Proposition de solution 
Pour régler le problème, il suffit de changer le réseau dans allow-recursion de 192.168.1.0/24 à 192.168.0.0/24.
Le problème est ensuite résolu et le dig précédent fonctionne ensuite correctement (il donne bien l'IP souhaitée avec le status : NOERROR) ainsi que les pings vers des noms de machines tel que www.google.com ou www.woodytoys.lab.

![](https://github.com/ZosiscoIV/Dev_II_TCP_avance/blob/main/image-t1-3.png)






***

# Exercice 2
## Identification du problème
L'utilisateur ne peut pas réaliser de ping vers le réseau interne, il peut par contre contacter l'extérieur (ex : www.google.com)
![](https://github.com/ZosiscoIV/Dev_II_TCP_avance/blob/main/image-t2-1.png)

## Collecte des symptômes

### Dig + Wireshark
J'ai lancé des captures Wireshark entre le poste de direction et le switch pour voir si il avait des réponses aux digs ci-dessous ainsi qu'un capture entre le switch et le SOA
J'ai réalisé un dig sur le poste de direction pour le resolver puis pour le soa pour avoir l'ip de www.woodytoys.lab.
Je n'ai pas eu l'ip dans les 2 cas mais dans le cas du SOA, je n'ai même pas su le contacter.
Sur ma capture Wireshark entre le switch et le SOA, je vois que le SOA n'est pas joignable (image ci-dessous).

![](https://github.com/ZosiscoIV/Dev_II_TCP_avance/blob/main/image-t2-2.png)

J'en déduis que la configuration du SOA est probablement en cause.

### fichier named.conf du SOA

Je remarque dans la config que le listen-on est configuré sur l'adresse de loopback, le SOA n'accepte donc que de s'écouter lui même

## Description du problème 
L'erreur se trouve dans le fichier de configuration du SOA, au niveau du listen-on qui n'autorise pas d'autres adresse que lui même à communiquer avec lui.

![](https://github.com/ZosiscoIV/Dev_II_TCP_avance/blob/main/image-t2-3.png)

## Proposition de solution 
Pour régler le problème, il suffit ici de spécifier listen-on{ any; }; (car la sécurité est quand même assurée au niveau du allow-query), ce qui permettra de communiquer avec le SOA depuis les postes utilisateurs (et surtout au résolveur qui sera le seul à communiquer directement avec lui).
Comme illustré ci-dessous, tout se passe ensuite comme prévu et le resolveur sait à nouveau interroger le SOA pour ce qui concerne la zone interne et fournir une réponse aux postes utilisateurs. 
![](https://github.com/ZosiscoIV/Dev_II_TCP_avance/blob/main/image-t2-4.png)






***

# Exercice 3
## Identification du problème
L'utilisateur ne peut pas réaliser de ping vers le réseau interne, il peut par contre contacter l'extérieur, tout comme lors de l'exercice 2 (ex : www.google.com)


![image-t3-1](https://github.com/user-attachments/assets/af02092d-27b8-4d08-81b9-f7718861a343)


## Collecte des symptômes

### Dig
Sur le poste du directeur (dig @192.168.0.3 www.woodytoys.lab) ainsi que sur le resolveur (dig @192.168.0.3 www.woodytoys.lab), les deux répondent correctement et me donnent l'ip 192.168.0.4

![image-t3-2](https://github.com/user-attachments/assets/512402f8-3cb0-471d-9300-fb3b0cfef985)


![image-t3-3](https://github.com/user-attachments/assets/c93d70f6-aa64-489d-8bf8-22d388d2708f)

J'en déduis que le problème se trouve dans la configuration du resolveur, probablement au niveau de la zone woodytoys.lab ou l'ip du SOA est peut-être mauvaise.

## Description du problème 
Le problème se situe bien au niveau de la configuration du resolveur, la zone woodytoys.lab n'étant pas présente du tout, il tente d'en faire la résolution en contactant le serveur racine qui ne sait donc pas lui répondre.

## Proposition de solution 
Pour régler ce problème, il suffit d'ajouter ceci au fichier de configuration du resolveur :

![image-t3-4](https://github.com/user-attachments/assets/96d889aa-9c98-4b28-a9ea-d9f7853ce613)

Les pings vers www.woodytoys.lab fonctionnent ensuite correctement : 

![image-t3-5](https://github.com/user-attachments/assets/3b0c9834-e999-4472-87f7-a0407a680642)


