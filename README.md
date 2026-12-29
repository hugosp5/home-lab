# Mon home lab sous VirtualBox

Hugo Feidenam-Remahore — BUT R&T, IUT de Roanne

Je voulais pouvoir refaire chez moi ce qu’on voit en TP de réseau. Comme j’ai un seul PC, j’ai utilisé VirtualBox pour faire tourner plusieurs machines dessus.

Au début, j’avais juste un serveur et un client sous Ubuntu. J’ai ensuite ajouté Kali Linux pour pouvoir faire des tests de sécurité sur mon propre réseau. Mon premier objectif était déjà que les trois machines se répondent au ping.

| Machine | Rôle | Adresse IP |
| --- | --- | --- |
| Ubuntu Server | Serveur | 192.168.111.1 |
| Ubuntu Desktop | Poste client | 192.168.111.20 |
| Kali Linux | Machine de test | 192.168.111.30 |

## L’installation de Kali

J’ai bloqué au moment de choisir le disque. Sur la ligne en bleu, on voit que j’avais seulement **42,3 Mo** de disponibles. C’était beaucoup trop petit pour installer Kali.

![Le disque de 42,3 Mo détecté pendant l’installation de Kali](partition.png)

Je suis retourné dans les paramètres de stockage de la machine virtuelle et j’ai mis un disque de **25 Gio**. J’ai ensuite pu relancer l’installation.

![Le nouveau disque de 25 Gio dans VirtualBox](disque.png)

## Mes premiers tests de ping

Depuis le client Ubuntu, j’ai lancé `ping 192.168.111.1` pour joindre le serveur. J’ai eu le message « Le réseau n’est pas accessible ». J’ai donc repris les réglages réseau de chaque machine.

Sur Kali, voilà ce que j’obtenais avec `nmcli con show` et `ip -br a`.

![Résultat des deux commandes réseau sur Kali](reseau.png)

Au début, je regardais surtout le `UP` à côté de `eth0` et `eth1`. Les deux cartes étaient actives, mais aucune n’avait d’adresse IPv4 sur mon réseau. En remontant à la ligne `homelab`, j’ai aussi vu les deux tirets dans la colonne `DEVICE`. J’avais bien créé le profil, mais aucune carte ne l’utilisait.

Après avoir repris la configuration, j’ai vérifié que chaque machine avait sa propre adresse sur le réseau `192.168.111.0/24`. J’ai refait les pings et cette fois, les trois machines se répondaient.
