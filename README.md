# Mon home lab sous VirtualBox

**Hugo Feidenam-Remahore · BUT Réseaux et Télécommunications · IUT de Roanne**

En cours, on fait pas mal de TP réseau. J’avais envie de pouvoir refaire des tests chez moi, à mon rythme, avec un seul PC. J’ai donc créé trois machines virtuelles dans VirtualBox. Mon premier objectif, c’était qu’elles arrivent à communiquer entre elles.

![Mon réseau virtuel avec un serveur Ubuntu, un client Ubuntu et Kali Linux](reseau.svg)

J’ai utilisé **Ubuntu Server** comme serveur et **Ubuntu Desktop** comme poste client. J’ai ajouté **Kali Linux** pour avoir une troisième machine sur laquelle je pourrais faire des tests de sécurité dans mon propre réseau.

## Un disque de 42 Mo pour installer Kali

J’ai bloqué dès l’installation. Quand j’ai voulu préparer le disque, Kali m’affichait seulement **42,3 Mo**. En regardant la taille, j’ai compris que je n’aurais jamais assez de place pour installer le système.

![L’installateur de Kali détecte un disque virtuel de 42,3 Mo](partition.png)

Je suis retourné dans les paramètres de stockage de VirtualBox. Cette fois, j’ai configuré un disque virtuel de **25 Gio**, puis j’ai relancé l’installation.

![Dans VirtualBox, le disque de Kali a maintenant une capacité de 25 Gio](disque.png)

## Pourquoi le ping ne passait pas

Depuis le client Ubuntu, j’ai essayé de joindre le serveur avec `ping 192.168.111.1`. J’ai eu le message « Le réseau n’est pas accessible ». J’ai donc repris la configuration des machines une par une.

Sur Kali, j’ai utilisé deux commandes pour voir ce qui se passait.

- `nmcli con show` pour voir les connexions configurées et la carte utilisée par chacune.
- `ip -br a` pour vérifier rapidement les adresses de mes cartes réseau.

![Le profil homelab n’est associé à aucune carte et les deux interfaces sont UP sans adresse IPv4](reseau.png)

Ce qui m’a aidé, c’est la colonne `DEVICE`. Sur la ligne `homelab`, il y avait `--` à la place du nom d’une carte. Juste en dessous, `eth0` et `eth1` étaient bien marquées `UP`, mais aucune n’avait d’adresse IPv4 sur mon réseau.

## Le résultat

J’ai repris les réglages réseau dans VirtualBox et vérifié que chaque machine avait sa propre adresse sur le réseau `192.168.111.0/24`. J’ai ensuite refait les tests de ping entre les trois machines. **Cette fois, elles se répondaient toutes les trois.**

Ce que je retiens surtout, c’est qu’une carte peut être active sans avoir la bonne adresse IP. Maintenant, quand un ping ne passe pas, je regarde d’abord quelle carte est utilisée et quelle adresse elle a.
