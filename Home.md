# Les mécanismes mis en oeuvre pour garantir la fiabilité de la transmission :
TCP est considéré comme fiable car il est prévu pour éviter les dégâts ou l’altération de la trame, les trames perdues ou encore celles dupliquées ou même reçue dans le désordre.

Pour éviter les erreurs de transmission, il existe un champ checksum dans l’en-tête permettant de détecter certaines erreurs de transmission qui auraient altérés la trame.

Pour s’assurer que la totalité des informations est bien envoyée, un numéro de séquence est assigné à chaque octet transféré, chaque segment porte celui de son premier octet, l’émetteur attend ensuite une réponse du récepteur pour signaler qu’il a bien reçu le segment, c’est ce qu’on appelle un ACK. Si l’émetteur ne reçoit pas d’ACK dans le délai de son timer de retransmission, il renvoi directement le segment. Ces numéros de séquence permettent ensuite au récepteur de redemander les numéros manquant à l’émetteur, d’éliminer les trames dupliquées et de les remettre dans l’ordre si celle-ci sont arrivée dans un ordre différent.

Le ACK permet également de demander les données suivantes à l’émetteur, par exemple, un ACK 127 signifierait que les données jusqu’à l’octet n°126 ont bien été reçue et que le suivant attendu est le n°127.

![illustration transmission](https://github.com/ZosiscoIV/Dev_II_TCP_avance/blob/main/Image2.png)





# Les mécanismes de contrôle de congestion :
En début d’échange, nous sommes en Slow Start, donc la taille de fenêtre est basse et augmente progressivement (la taille de fenêtre étant la quantité de données en cours d’échange entre l’émetteur et le récepteur). Celle-ci augmente jusqu’à la taille maximale de l’un des deux communicants et reste alors stable. En cas de perte de paquet, un Fast Retransmit à lieu, qui permet de renvoyer ce qui a été perdu et la taille de fenêtre est remise à une taille basse, ce qui permet d’éviter trop de pertes de paquets et de remonter ensuite progressivement vers une taille de fenêtre plus importante.

L'algorithme de contrôle de congestion illustrer ci-dessous est TCP New Reno. Lors d'une perte de paquet, le Slow Start ne repart pas de la valeur basse initiale mais de la moitié de la taille de fenêtre précédente pour garder un débit plus élevé que certain autres algorithmes repartant chaque fois à la valeur basse initiale

![illustration window size](https://github.com/ZosiscoIV/Dev_II_TCP_avance/blob/main/image1.png)
 




### Bibliographie :

- Postel, J. (1981). Transmission Control Protocol (RFC 793). https://www.rfc-editor.org/rfc/rfc793
- https://vvandenschrieck.github.io/syllabus-admin-I/2-couche-transport/2.3.%20TCP.html
- https://www.youtube.com/watch?v=IRXP1vJ6-vM&ab_channel=ChrisGreer
- https://www.tetcos.com/pdf/Experiments/TCP-Congestion-Control-Algorithms.pdf
