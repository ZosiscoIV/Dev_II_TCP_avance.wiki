# Synthèse : Mécanismes de Fiabilité et de Contrôle de Congestion en TCP

## Introduction
Le **protocole TCP (Transmission Control Protocol)** est conçu pour assurer la fiabilité des transmissions de données, en assurant que celles-ci sont transmises sans erreur, dans le bon ordre, et en évitant les pertes et duplications. TCP utilise également des mécanismes de contrôle de congestion pour éviter la saturation des réseaux.

## 1. Fiabilité de la Transmission
La fiabilité de TCP repose sur plusieurs mécanismes : les numéros de séquence, les accusés de réception (ACK), les retransmissions, et le checksum.

### Numéros de Séquence et ACK
Chaque segment TCP est identifié par un **numéro de séquence** unique correspondant au numéro du premier octet du segment. Cela permet au récepteur de remettre les données dans le bon ordre, même si elles arrivent dans le désordre.

Le récepteur envoie des **acquittements (ACK)** pour signaler que les données sont bien reçues. Par exemple, un ACK portant le numéro 125signifie que tous les octets jusqu’à l’octet 124 ont été reçus, et que le récepteur attend l’octet 125 comme prochain octet. 

### Mécanismes Go-Back-N et Selective Repeat [5]

**Go-Back-N**  
- **Principe** : Lorsqu’un segment est perdu, l’émetteur retransmet non seulement le segment manquant, mais également tous les segments suivants, jusqu’à ce que le récepteur accuse réception (ACK) de tous les segments. Ce mécanisme permet de s'assurer qu'aucun segment ne manque dans la séquence reçue, bien qu'il puisse entraîner des retransmissions inutiles si plusieurs segments après le segment perdu sont déjà arrivés en bon ordre.

- **Illustration** : Si le segment B1 est perdu, l’émetteur retransmettra B1 ainsi que les segments suivants, par exemple B2 et B3, même si B2 et B3 ont été correctement reçus. Dans ce cas, la transmission reste bloquée au segment perdu (B1) jusqu’à la retransmission de celui-ci ainsi que des suivants.

**Selective Repeat**  
- **Principe** : Ce mécanisme optimise les retransmissions en ne renvoyant que les segments manquants, ce qui permet d'économiser de la bande passante et d'améliorer l'efficacité, en particulier sur les réseaux à grande capacité. Dans ce cas, le récepteur garde en mémoire les segments reçus dans le bon ordre et demande uniquement ceux qui n'ont pas été reçus.

- **Illustration** : Si le segment B1 est perdu, seul ce segment sera retransmis, tandis que les segments correctement reçus (comme B2 et B3) ne seront pas retransmis. Cela réduit le nombre de retransmissions inutiles, optimisant ainsi l'utilisation des ressources réseau.

### Checksum et Contrôle des Erreurs
TCP utilise un **checksum** dans chaque segment pour vérifier l’intégrité des données. Si une corruption est détectée, le segment n'est pas accepté et doit donc être retransmis.

### Temporisation et Retransmission
Si l’émetteur ne reçoit pas d’ACK pour un segment dans le délai imparti (défini par un **temporisateur de retransmission**), il retransmet le segment sans qu'on lui demande. Le délai est ajusté en fonction du temps de trajet aller-retour (RTT) moyen des segments.

![illustration retransmission](https://github.com/ZosiscoIV/Dev_II_TCP_avance/blob/main/image3.png) [2]

L'illustration ci-dessus montre que lorsqu'un segment est perdu (et donc que le ACK le concernant n'est pas reçu), après un certain temps, ce segment est renvoyé sans que le récepteur ne le demande explicitement.

## 2. Contrôle de Congestion
Le **contrôle de congestion** vise à réguler la quantité de données en circulation dans le réseau pour éviter la saturation. La **congestion** se produit lorsque trop de données sont envoyées trop rapidement pour les capacités du réseau, entraînant des pertes et des délais. TCP utilise des algorithmes pour adapter le débit d’envoi en fonction de la congestion détectée.

### Slow Start
Le **Slow Start** (démarrage lent) est le mécanisme appliqué au début d'une transmission : TCP commence avec une petite taille de fenêtre de congestion (cwnd) et l’augmente de manière exponentielle après chaque ACK reçu. Cela permet de détecter la capacité du réseau avant d’envoyer une grande quantité de données. La fenêtre augmente jusqu'à atteindre un seuil (*ssthresh*), après quoi TCP passe à une augmentation plus linéaire.

### Fast Retransmit et Fast Recovery [3]
En cas de perte détectée (par exemple, trois Dup ACK, indiquant une perte), le mécanisme **Fast Retransmit** retransmet immédiatement le segment perdu. Avec **Fast Recovery**, TCP ajuste cwnd pour reprendre progressivement le transfert sans revenir au Slow Start initial.

### TCP New Reno [4]
**TCP New Reno** est une version améliorée de TCP qui optimise le Fast Recovery en ne réduisant pas cwnd aussi fortement après une perte de segment, permettant un débit plus élevé et des récupérations rapides.

![illustration window size avec TCP New Reno](https://github.com/ZosiscoIV/Dev_II_TCP_avance/blob/main/image1.png) [4]

Cette illustration montre la taille de la fenêtre de congestion (cwnd) en fonction du temps. Chaque descente correspond à une erreur de transmission. La cwnd n'est pas autant réduite ici qu'avec d'autres algorithmes et permet de rapidement reprendre la transmission sans pertes importantes de débit.

## 3. Illustrations Wireshark
Déjà validée. 😄

## Bibliographie

1. Postel, J. (1981). Transmission Control Protocol. *RFC 793*. RFC Editor. [https://www.rfc-editor.org/rfc/rfc793](https://www.rfc-editor.org/rfc/rfc793), consulté le 10/11/2024.

2. Van den Schrieck, V. (2023). "Syllabus Admin I - Couche Transport." [https://vvandenschrieck.github.io/syllabus-admin-I/2-couche-transport/2.3.%20TCP.html](https://vvandenschrieck.github.io/syllabus-admin-I/2-couche-transport/2.3.%20TCP.html), consulté le 10/11/2024.

3. Greer, C. (2019). *TCP Congestion Control Algorithms*. YouTube. [https://www.youtube.com/watch?v=IRXP1vJ6-vM&ab_channel=ChrisGreer](https://www.youtube.com/watch?v=IRXP1vJ6-vM&ab_channel=ChrisGreer), consulté le 10/11/2024.

4. Tetcos. (2024). *Experiments on TCP Congestion Control Algorithms*. [https://www.tetcos.com/pdf/Experiments/TCP-Congestion-Control-Algorithms.pdf](https://www.tetcos.com/pdf/Experiments/TCP-Congestion-Control-Algorithms.pdf), consulté le 10/11/2024.

5. Dewulf, A. (2024). *Notions de protocole*, Chapitre 7. Consulté le 13/11/2024.