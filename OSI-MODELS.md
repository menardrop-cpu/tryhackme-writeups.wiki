# 🧱 Cours Complet : Le Modèle OSI
 
> Synthèse complète pour la formation cybersécurité
> Open Systems Interconnection Model
 
---
 
## Introduction : pourquoi le modèle OSI existe
 
Imagine que tu veux envoyer un email depuis ton PC à quelqu'un en Australie. Entre le moment où tu cliques sur "envoyer" et le moment où il reçoit le message, des dizaines d'opérations techniques se produisent. Des données sont découpées, encapsulées, transportées, routées, réassemblées.
 
Le modèle OSI est un cadre conceptuel qui découpe ce processus complexe en 7 couches indépendantes, chacune avec un rôle précis. L'objectif est double : standardiser la communication entre appareils de fabricants différents, et permettre de diagnostiquer précisément où un problème se produit.
 
C'est le modèle de référence universel en réseau. Tout professionnel cyber doit le connaître par coeur.
 
---
 
## Vue d'ensemble des 7 couches
 
```
ÉMETTEUR                          RÉCEPTEUR
                                  
7. Application  ←── données ───→  7. Application
6. Présentation                   6. Présentation
5. Session                        5. Session
4. Transport                      4. Transport
3. Réseau                         3. Réseau
2. Liaison                        2. Liaison
1. Physique     ←── signal  ───→  1. Physique
```

 
---
 
## Couche 7 : Application
 
**Rôle**
C'est la couche avec laquelle l'utilisateur interagit directement. Elle fournit les protocoles et interfaces que les applications utilisent pour communiquer sur le réseau.
 
**Ce qu'elle fait concrètement**
Elle permet aux logiciels d'accéder aux services réseau : naviguer sur le web, envoyer un email, transférer un fichier.
 
**Protocoles associés**
* HTTP / HTTPS : navigation web
* FTP : transfert de fichiers
* SMTP / IMAP / POP3 : messagerie email
* DNS : résolution de noms de domaine
* SSH : accès distant sécurisé
 
**Exemple concret**
Quand tu tapes une URL dans ton navigateur, c'est la couche Application qui prend en charge la requête HTTP/HTTPS.
 
**Risques de sécurité**
* Injections SQL, XSS (Cross-Site Scripting)
* Phishing via protocoles email
* DNS Spoofing
* Attaques sur les API
 
---
 
## Couche 6 : Présentation
 
**Rôle**
Elle s'occupe du format des données. Elle traduit, compresse et chiffre les données pour que les deux systèmes se comprennent, même s'ils utilisent des formats différents.
 
**Ce qu'elle fait concrètement**
* Chiffrement et déchiffrement (SSL/TLS)
* Compression des données
* Traduction de formats (ASCII, Unicode, JPEG, MP4)
 
**Exemple concret**
Quand tu accèdes à un site en HTTPS, c'est la couche Présentation qui gère le chiffrement TLS de tes données avant qu'elles soient transmises.
 
**Risques de sécurité**
* Attaques sur les protocoles de chiffrement (SSL stripping)
* Exploitation de failles dans les formats de fichiers
* Downgrade attacks : forcer un système à utiliser une version plus ancienne et moins sécurisée d'un protocole
 
---
 
## Couche 5 : Session
 
**Rôle**
Elle gère l'ouverture, le maintien et la fermeture des sessions de communication entre deux appareils. Une session c'est une connexion établie et maintenue le temps d'un échange.
 
**Ce qu'elle fait concrètement**
* Ouvre une session entre deux appareils
* Maintient la session active pendant l'échange
* Synchronise les données en cas d'interruption
* Ferme proprement la session à la fin
 
**Exemple concret**
Quand tu te connectes à un site web et que tu navigues pendant 30 minutes, c'est la couche Session qui maintient ta connexion active et cohérente tout au long de ta navigation.
 
**Risques de sécurité**
* Session hijacking : vol d'un identifiant de session pour usurper une connexion authentifiée
* Session fixation : forcer un utilisateur à utiliser un identifiant de session connu de l'attaquant
 
---
 
## Couche 4 : Transport
 
**Rôle**
Elle gère la transmission de bout en bout entre les deux appareils. Elle découpe les données en segments, gère le flux, assure la fiabilité de la livraison et contrôle les erreurs.
 
**Les deux protocoles principaux**
 
**TCP (Transmission Control Protocol)**
Protocole orienté connexion. Il établit une connexion avant d'envoyer des données, vérifie que chaque paquet est bien reçu et retransmet ceux qui sont perdus. Fiable mais plus lent.
 
Le handshake TCP en 3 étapes :
1. SYN : "Je veux me connecter"
2. SYN-ACK : "OK, je t'entends, je confirme"
3. ACK : "Parfait, on peut commencer"
 
Utilisé pour : HTTP, HTTPS, FTP, SSH, email
 
**UDP (User Datagram Protocol)**
Protocole sans connexion. Il envoie les données sans vérifier la réception. Plus rapide mais moins fiable.
Utilisé pour : streaming vidéo, jeux en ligne, DNS, VoIP
 
| Critère | TCP | UDP |
|---------|-----|-----|
| Connexion | Oui | Non |
| Fiabilité | Haute | Faible |
| Vitesse | Plus lent | Plus rapide |
| Usage | Web, email, SSH | Streaming, jeux, DNS |
 
**Notion de port**
La couche Transport utilise des numéros de port pour identifier quel service est concerné.
 
| Port | Service |
|------|---------|
| 80 | HTTP |
| 443 | HTTPS |
| 22 | SSH |
| 21 | FTP |
| 25 | SMTP |
| 53 | DNS |
| 3389 | RDP |
 
**Risques de sécurité**
* SYN Flood : attaque DDoS qui envoie des milliers de SYN sans jamais compléter le handshake, épuisant les ressources du serveur
* Port scanning : un attaquant scanne les ports ouverts pour identifier les services exposés
* Man-in-the-Middle au niveau transport
 
---
 
## Couche 3 : Réseau
 
**Rôle**
Elle gère l'adressage logique (IP) et le routage des paquets entre des réseaux différents. C'est elle qui décide du chemin que vont emprunter les données à travers Internet.
 
**Ce qu'elle fait concrètement**
* Attribue et gère les adresses IP
* Découpe les données en paquets
* Choisit le meilleur chemin de routage
* Gère la communication entre réseaux différents
 
**Protocoles associés**
* IP (IPv4, IPv6) : adressage et routage
* ICMP : diagnostic réseau (utilisé par la commande ping)
* IPSec : sécurisation des communications IP
 
**Équipements de cette couche**
Le routeur opère à la couche 3. C'est lui qui lit les adresses IP et route les paquets.
 
**Exemple concret**
Quand tu envoies une requête vers un serveur en Californie, la couche Réseau détermine le chemin optimal à travers des dizaines de routeurs intermédiaires.
 
**Risques de sécurité**
* IP Spoofing : falsification de l'adresse IP source
* Attaques de routage : manipulation des tables de routage
* ICMP Flood (Ping Flood) : saturation par des requêtes ICMP massives
* Fragmentation attacks : envoi de paquets IP fragmentés malformés
 
---
 
## Couche 2 : Liaison de données (Data Link)
 
**Rôle**
Elle gère la communication entre deux appareils directement connectés sur le même réseau local. Elle s'occupe de l'adressage physique (MAC) et détecte les erreurs de transmission.
 
**Ce qu'elle fait concrètement**
* Encapsule les paquets IP dans des trames (frames)
* Utilise les adresses MAC pour identifier les appareils sur le réseau local
* Détecte et corrige les erreurs de transmission
* Gère l'accès au medium (qui peut envoyer quand)
 
**Deux sous-couches**
* LLC (Logical Link Control) : contrôle de flux et détection d'erreurs
* MAC (Media Access Control) : adressage physique et accès au medium
 
**Équipements de cette couche**
Le switch opère à la couche 2. Il lit les adresses MAC pour diriger les trames.
 
**Protocoles associés**
* Ethernet
* WiFi (802.11)
* ARP (fait le lien entre couche 2 et couche 3)
 
**Risques de sécurité**
* ARP Spoofing : empoisonnement du cache ARP pour intercepter le trafic
* MAC Flooding : saturation de la table MAC d'un switch pour le forcer à broadcaster
* VLAN Hopping : technique pour accéder à un VLAN auquel on ne devrait pas avoir accès
 
---
 
## Couche 1 : Physique
 
**Rôle**
C'est la couche la plus basse. Elle gère la transmission physique des données brutes sous forme de signaux électriques, lumineux ou radio à travers le medium physique.
 
**Ce qu'elle fait concrètement**
* Convertit les bits en signaux physiques pour la transmission
* Gère les caractéristiques physiques du medium (voltage, fréquence, débit)
* Ne s'occupe pas du sens des données, juste du signal
 
**Médiums physiques**
* Câble Ethernet (RJ45) : signal électrique
* Fibre optique : signal lumineux
* WiFi : ondes radio
 
**Équipements de cette couche**
* Hubs, répéteurs, câbles, points d'accès WiFi
 
**Risques de sécurité**
* Écoute physique du câble (wiretapping)
* Brouillage des signaux WiFi (jamming)
* Destruction physique de l'infrastructure
 
---
 
## L'encapsulation : comment les données traversent les couches
 
C'est le concept le plus important du modèle OSI. Quand tu envoies des données, elles descendent les 7 couches. À chaque couche, un en-tête (header) est ajouté avec les informations nécessaires à ce niveau. C'est l'encapsulation.
 
```
ÉMETTEUR : descend les couches (encapsulation)
 
Couche 7 : [DONNÉES]
Couche 6 : [EN-TÊTE 6][DONNÉES]
Couche 5 : [EN-TÊTE 5][EN-TÊTE 6][DONNÉES]
Couche 4 : [EN-TÊTE 4 (TCP/UDP)][EN-TÊTE 5][EN-TÊTE 6][DONNÉES]  → SEGMENT
Couche 3 : [EN-TÊTE 3 (IP)][SEGMENT]                              → PAQUET
Couche 2 : [EN-TÊTE 2 (MAC)][PAQUET][FCS]                        → TRAME
Couche 1 : 0101010110100101010...                                  → BITS
 
RÉCEPTEUR : remonte les couches (désencapsulation)
Chaque couche lit et retire son en-tête jusqu'aux données originales
```
 
**Les noms des unités de données par couche**
 
| Couche | Unité de données |
|--------|-----------------|
| 4 (Transport) | Segment (TCP) / Datagramme (UDP) |
| 3 (Réseau) | Paquet |
| 2 (Liaison) | Trame (Frame) |
| 1 (Physique) | Bits |
 
---
 
## OSI vs TCP/IP
 
En pratique, le modèle utilisé sur Internet est le modèle TCP/IP qui simplifie les 7 couches OSI en 4 couches. Mais OSI reste la référence pour comprendre, diagnostiquer et communiquer sur les problèmes réseau.
 
| Modèle OSI | Modèle TCP/IP |
|------------|---------------|
| 7. Application | Application |
| 6. Présentation | Application |
| 5. Session | Application |
| 4. Transport | Transport |
| 3. Réseau | Internet |
| 2. Liaison | Accès réseau |
| 1. Physique | Accès réseau |
 
---
 
## Diagnostiquer avec le modèle OSI
 
L'un des usages les plus pratiques du modèle OSI c'est le diagnostic. Quand un réseau ne fonctionne pas, tu descends les couches de 7 vers 1 pour isoler le problème.
 
| Symptôme | Couche suspectée |
|----------|-----------------|
| L'application ne répond pas | Couche 7 |
| Problème de chiffrement SSL | Couche 6 |
| Session qui expire | Couche 5 |
| Paquets perdus, timeouts | Couche 4 |
| Pas de connectivité entre réseaux | Couche 3 |
| Pas de connectivité sur le LAN | Couche 2 |
| Pas de signal du tout | Couche 1 |
 
---
 
## Takeaway GRC
 
Le modèle OSI est un outil d'audit autant qu'un outil technique.
 
**Pourquoi c'est utile en GRC**
Chaque couche a ses propres vulnérabilités et ses propres contrôles. Un audit de sécurité réseau rigoureux passe en revue les risques à chaque niveau.
 
| Couche | Attaque type | Contrôle ISO 27001 |
|--------|-------------|---------------------|
| 7 Application | Injection, phishing, DDoS applicatif | A.8.19, A.8.23 |
| 6 Présentation | SSL stripping, downgrade | A.8.24 Cryptographie |
| 5 Session | Session hijacking | A.8.23 Filtrage web |
| 4 Transport | SYN Flood, port scanning | A.8.20 Sécurité réseau |
| 3 Réseau | IP Spoofing, routage malveillant | A.8.20 Sécurité réseau |
| 2 Liaison | ARP Spoofing, MAC Flooding | A.8.22 Cloisonnement |
| 1 Physique | Wiretapping, destruction | A.7.8 Bureaux et salles |
 
Quand tu évalues la posture de sécurité d'une organisation, le modèle OSI te donne une grille de lecture systématique. Tu ne regardes pas juste "est-ce qu'il y a un firewall" mais "à quelle couche les contrôles s'appliquent, et quelles couches sont exposées."
 
C'est exactement ce qui différencie un consultant GRC qui comprend la technique de quelqu'un qui coche des cases.