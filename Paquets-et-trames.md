# 📦 Cours Complet : Packets & Frames
 
> Synthèse complète pour la formation cybersécurité
> Parcours : Pre Security > Network Fundamentals
 
---
 
## Introduction
 
On a vu dans le modèle OSI que les données sont découpées en unités
différentes selon la couche. Deux de ces unités sont fondamentales
et reviennent constamment en cybersécurité : les paquets (couche 3)
et les trames (couche 2).
 
Comprendre comment ils fonctionnent, ce qu'ils contiennent, et comment
ils voyagent sur un réseau est indispensable pour analyser du trafic,
détecter des anomalies, ou comprendre comment une attaque se construit.
 
---
 
## Partie 1 : La différence entre Paquet et Trame
 
Beaucoup confondent les deux. Voilà la distinction nette.
 
**La trame (Frame) opère à la couche 2 (Liaison de données)**
Elle contient les adresses MAC et permet la communication entre deux
appareils directement connectés sur le même réseau local. Elle ne sort
pas du réseau local : un routeur désencapsule la trame et en crée une
nouvelle pour le prochain segment de réseau.
 
**Le paquet (Packet) opère à la couche 3 (Réseau)**
Il contient les adresses IP et permet la communication entre des réseaux
différents. Le paquet lui traverse les routeurs et voyage d'un bout à
l'autre du réseau, d'une source à une destination finale.
 
**L'analogie**
Imagine que tu envoies un colis en livraison internationale.
Le paquet c'est le colis lui-même avec l'adresse finale du destinataire.
La trame c'est le camion de livraison qui transporte le colis d'un
entrepôt au suivant. À chaque entrepôt (routeur), le colis change de
camion mais reste le même colis. L'adresse finale ne change pas.
Le camion lui change à chaque étape.
 
---
 
## Partie 2 : Anatomie d'un paquet IP
 
Un paquet IP contient deux parties : l'en-tête (header) et les données
(payload). L'en-tête contient toutes les informations de routage et de
contrôle. Les données contiennent ce qu'on veut réellement transmettre.
 
### Les champs de l'en-tête IPv4
 
| Champ | Rôle |
|-------|------|
| Version | Indique IPv4 ou IPv6 |
| Longueur de l'en-tête | Taille de l'en-tête en octets |
| TTL (Time To Live) | Nombre maximum de routeurs que le paquet peut traverser avant d'être détruit |
| Protocole | Indique le protocole de la couche supérieure (TCP = 6, UDP = 17) |
| Adresse IP source | D'où vient le paquet |
| Adresse IP destination | Où va le paquet |
| Checksum | Valeur de contrôle pour détecter les erreurs dans l'en-tête |
| Données (Payload) | Le contenu réel à transporter |
 
### Le TTL en détail
 
Le TTL (Time To Live) est un compteur initialisé à la création du paquet
(souvent 64 ou 128 selon le système d'exploitation). À chaque routeur
traversé, le TTL diminue de 1. Quand il atteint 0, le routeur détruit
le paquet et envoie un message ICMP "Time Exceeded" à l'expéditeur.
 
**Pourquoi c'est utile**
Sans TTL, un paquet mal routé pourrait tourner en boucle indéfiniment
entre des routeurs et saturer le réseau. Le TTL est une sécurité contre
les boucles infinies.
 
**Utilisation en forensics**
Le TTL initial dépend du système d'exploitation de l'expéditeur.
En observant le TTL restant et le nombre de sauts effectués, on peut
parfois deviner le système d'exploitation source d'un paquet. C'est
utilisé en reconnaissance réseau.
 
| OS | TTL initial typique |
|----|---------------------|
| Linux | 64 |
| Windows | 128 |
| Cisco / réseau | 255 |
 
---
 
## Partie 3 : Anatomie d'une trame Ethernet
 
Une trame Ethernet encapsule le paquet IP pour la transmission sur le
réseau local. Elle ajoute les informations nécessaires à la couche 2.
 
### Structure d'une trame Ethernet
 
```
| Préambule | MAC Dest | MAC Source | Type | Données (Paquet IP) | FCS |
```
 
| Champ | Taille | Rôle |
|-------|--------|------|
| Préambule | 8 octets | Synchronise l'horloge du récepteur |
| MAC Destination | 6 octets | Adresse MAC du destinataire |
| MAC Source | 6 octets | Adresse MAC de l'expéditeur |
| EtherType | 2 octets | Indique le protocole encapsulé (IPv4, IPv6, ARP) |
| Données | 46 à 1500 octets | Le paquet IP transporté |
| FCS | 4 octets | Frame Check Sequence : détection d'erreurs |
 
### Le FCS (Frame Check Sequence)
 
C'est une valeur de contrôle calculée sur l'ensemble de la trame.
Le récepteur recalcule cette valeur à la réception. Si les deux valeurs
ne correspondent pas, la trame est corrompue et rejetée.
C'est le mécanisme de détection d'erreurs de la couche 2.
 
---
 
## Partie 4 : Le TCP Three-Way Handshake en détail
 
On a introduit TCP dans la room OSI. Ici on rentre dans les détails
de comment une connexion TCP s'établit, se maintient et se ferme.
 
### Établissement de la connexion (3-Way Handshake)
 
```
CLIENT                          SERVEUR
 
   ──── SYN ────────────────────>
        "Je veux me connecter,
         mon numéro de séquence
         initial est X"
 
   <─── SYN-ACK ─────────────────
                                  "OK, j'accepte.
                                   Mon numéro est Y,
                                   j'accuse réception de X+1"
 
   ──── ACK ────────────────────>
        "Parfait, j'accuse
         réception de Y+1.
         On peut commencer."
```
 
**Pourquoi trois étapes et pas deux ?**
Deux étapes permettraient au client de confirmer qu'il entend le serveur.
La troisième étape permet au serveur de confirmer qu'il entend bien le
client en retour. Les deux côtés confirment leur capacité à envoyer ET
recevoir avant que le vrai transfert commence.
 
### Les numéros de séquence
 
Chaque octet de données TCP a un numéro de séquence. Ça permet de :
* Réassembler les segments dans le bon ordre même s'ils arrivent dans
le désordre
* Identifier exactement quel segment a été perdu et doit être retransmis
* Détecter les doublons et les ignorer
 
### Fermeture de la connexion (4-Way Handshake)
 
La fermeture TCP est plus complexe que l'ouverture parce que les deux
côtés doivent fermer indépendamment.
 
```
CLIENT                          SERVEUR
 
   ──── FIN ────────────────────>
        "J'ai fini d'envoyer"
 
   <─── ACK ─────────────────────
                                  "Reçu, mais j'ai
                                   peut-être encore
                                   des données à envoyer"
 
   <─── FIN ─────────────────────
                                  "Moi aussi j'ai fini"
 
   ──── ACK ────────────────────>
        "Reçu, connexion fermée"
```
 
---
 
## Partie 5 : UDP et les Datagrammes
 
Contrairement à TCP, UDP n'a pas de handshake, pas de numéros de
séquence, pas d'accusé de réception. Un datagramme UDP est autonome :
il contient tout ce qu'il faut pour être acheminé mais aucun mécanisme
pour garantir sa livraison.
 
### Structure d'un datagramme UDP
 
| Champ | Taille | Rôle |
|-------|--------|------|
| Port source | 2 octets | Port de l'application émettrice |
| Port destination | 2 octets | Port de l'application destinataire |
| Longueur | 2 octets | Taille totale du datagramme |
| Checksum | 2 octets | Détection d'erreurs (optionnel en IPv4) |
| Données | Variable | Le contenu à transmettre |
 
L'en-tête UDP est volontairement minimal : 8 octets contre 20 octets
minimum pour TCP. C'est ce qui rend UDP plus rapide.
 
---
 
## Partie 6 : Fragmentation des paquets
 
Chaque réseau a une taille maximale de trame qu'il peut transporter.
Cette limite s'appelle le MTU (Maximum Transmission Unit).
 
**MTU Ethernet standard : 1500 octets**
 
Si un paquet IP est plus grand que le MTU du réseau, il doit être
fragmenté : découpé en plusieurs petits paquets qui seront réassemblés
à destination.
 
### Comment ça fonctionne
 
Le routeur qui doit transmettre un paquet trop grand le découpe en
fragments. Chaque fragment contient :
* L'en-tête IP original (modifié pour indiquer que c'est un fragment)
* Un Fragment Offset : sa position dans le paquet original
* Un flag More Fragments : indique s'il y a d'autres fragments qui suivent
 
Le destinataire final réassemble tous les fragments dans le bon ordre
grâce aux Fragment Offsets.
 
### Fragmentation et sécurité
 
La fragmentation est une surface d'attaque connue.
 
**Fragmentation attacks** : un attaquant envoie des paquets fragmentés
conçus de manière à ce que les fragments semblent inoffensifs
individuellement mais forment une payload malveillante une fois
réassemblés. Certains firewalls qui n'inspectent pas les fragments
laissent passer ces attaques.
 
**Tiny Fragment Attack** : créer un fragment si petit que l'en-tête TCP
est réparti sur deux fragments. Le premier fragment passe les règles
du firewall, le second contient les informations réelles de l'attaque.
 
---
 
## Partie 7 : Analyse de trafic avec Wireshark
 
Wireshark est l'outil de référence pour capturer et analyser des trames
et des paquets en temps réel sur un réseau. C'est une compétence
fondamentale en cybersécurité.
 
### Ce que Wireshark permet de voir
 
* Chaque trame capturée sur l'interface réseau
* Le contenu complet de chaque couche OSI pour chaque paquet
* Les conversations TCP et leurs handshakes
* Les requêtes et réponses DNS, HTTP, ARP
* Les anomalies de trafic : scans de ports, trafic inhabituel, exfiltration
 
### Les filtres essentiels
 
```
ip.addr == 192.168.1.100       Filtrer par adresse IP
tcp.port == 443                 Filtrer par port TCP
udp                             Afficher uniquement UDP
http                            Afficher uniquement HTTP
arp                             Afficher uniquement ARP
tcp.flags.syn == 1              Afficher les SYN (début de handshake)
tcp.flags.reset == 1            Afficher les RST (connexions rejetées)
ip.src == 10.0.0.1              Filtrer par IP source uniquement
ip.dst == 10.0.0.2              Filtrer par IP destination uniquement
```
 
### Ce qu'un analyste cherche dans une capture
 
* Des SYN sans SYN-ACK en réponse : scan de ports potentiel
* Un grand nombre de connexions vers des ports inhabituels
* Du trafic vers des IP inconnues ou des pays inattendus
* Des requêtes DNS vers des domaines suspects
* Du trafic en clair sur des protocoles qui devraient être chiffrés
* Des fragments anormaux ou des paquets malformés
 
---
 
## Synthèse : le voyage complet d'un paquet
 
Quand tu tapes `https://google.com` dans ton navigateur, voilà ce qui
se passe au niveau des paquets et des trames.
 
**1. DNS**
Ton PC envoie un datagramme UDP vers le serveur DNS (port 53)
pour résoudre google.com en adresse IP.
Le serveur DNS répond avec l'IP de Google.
 
**2. Connexion TCP**
Ton PC initie un 3-way handshake TCP avec l'IP de Google sur le port 443.
SYN, SYN-ACK, ACK : la connexion est établie.
 
**3. Encapsulation et transmission**
Chaque paquet TCP est encapsulé dans une trame Ethernet avec la MAC
de ta passerelle par défaut (ton routeur).
Le routeur désencapsule la trame, lit l'IP destination, crée une
nouvelle trame pour le prochain saut, et ainsi de suite jusqu'à Google.
 
**4. Réassemblage**
Les segments TCP arrivent potentiellement dans le désordre.
La couche Transport les réordonne grâce aux numéros de séquence.
La page s'affiche.
 
Chaque étape de ce processus est visible dans Wireshark.
 
---
 
## Takeaway GRC
 
| Concept | Risque | Contrôle |
|---------|--------|----------|
| TTL manipulé | Reconnaissance système d'exploitation | Filtrage ICMP, normalisation TTL |
| Fragmentation abusive | Contournement de firewall | Deep Packet Inspection (DPI) |
| Capture de trames | Interception de données en clair | Chiffrement TLS obligatoire (A.8.24) |
| SYN Flood | DDoS sur la couche Transport | SYN cookies, rate limiting (A.8.20) |
| Port scanning | Reconnaissance de l'infrastructure | Firewall stateful, IDS/IPS (A.8.20) |
| ARP dans les trames | ARP Spoofing, MITM | Dynamic ARP Inspection (A.8.22) |
 
En GRC, comprendre les paquets et les trames te permet de lire un rapport
d'incident ou une analyse forensic sans être perdu, d'évaluer si les
contrôles réseau d'une organisation couvrent réellement les vecteurs
d'attaque à chaque couche, et de poser les bonnes questions lors d'un
audit sans avoir à faire l'analyse technique toi-même.
 