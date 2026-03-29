# 🌍 Cours Complet : Extending Your Network

> Synthèse complète pour la formation cybersécurité
> Parcours : Pre Security > Network Fundamentals

---

## Introduction

Jusqu'ici on a étudié comment les appareils communiquent à l'intérieur
d'un réseau local. Maintenant on sort du LAN : comment un réseau privé
se connecte à Internet, comment on contrôle ce qui entre et ce qui sort,
et quelles technologies permettent d'étendre un réseau de manière sécurisée.

C'est là que la sécurité périmétrique entre en jeu.

---

## Partie 1 : La Translation d'Adresses Réseau (NAT)

### Le problème de départ

On a vu qu'IPv4 offre environ 4,29 milliards d'adresses.
Le problème : il y a beaucoup plus de 4 milliards d'appareils connectés
sur Terre. Les adresses publiques sont épuisées depuis 2011.

La solution temporaire en attendant IPv6 : le NAT.

### Comment fonctionne le NAT

Le NAT (Network Address Translation) permet à tous les appareils d'un
réseau privé de partager une seule adresse IP publique pour accéder
à Internet.

```
RÉSEAU LOCAL (IPs privées)          INTERNET (IP publique)

PC        192.168.1.10  ──┐
Téléphone 192.168.1.11  ──┼──> ROUTEUR/NAT ──> 86.157.52.21
Tablette  192.168.1.12  ──┘
Imprimante 192.168.1.13
```

Quand ton PC envoie une requête vers Google :
1. Le routeur remplace l'IP source privée (192.168.1.10) par son IP publique
2. Il note dans sa table NAT : "la requête vers Google vient du port X de 192.168.1.10"
3. Quand Google répond, le routeur consulte sa table et redirige la réponse vers 192.168.1.10

Du point de vue de Google, toutes les requêtes viennent de la même IP publique.

### Les plages d'adresses privées

Ces plages sont réservées aux réseaux locaux et ne routent jamais sur Internet.

| Plage | Notation CIDR | Usage |
|-------|---------------|-------|
| 10.0.0.0 à 10.255.255.255 | 10.0.0.0/8 | Grands réseaux entreprise |
| 172.16.0.0 à 172.31.255.255 | 172.16.0.0/12 | Réseaux moyens |
| 192.168.0.0 à 192.168.255.255 | 192.168.0.0/16 | Réseaux domestiques |

### NAT et sécurité

Le NAT offre un effet de bord sécuritaire : les appareils du réseau local
ne sont pas directement accessibles depuis Internet. Un attaquant externe
voit uniquement l'IP publique du routeur, pas les IPs privées derrière.

Ce n'est pas une vraie sécurité (ce n'est pas son rôle), mais c'est une
couche d'obscurité supplémentaire. Le vrai contrôle de ce qui entre et
sort, c'est le firewall.

---

## Partie 2 : Le Port Forwarding

### Le problème

Avec le NAT, les appareils du réseau local sont invisibles depuis Internet.
C'est bien pour la sécurité mais problématique si tu veux héberger un
service accessible depuis l'extérieur : un serveur web, un serveur de jeu,
une caméra de surveillance.

### Comment ça fonctionne

Le port forwarding (ou redirection de port) configure le routeur pour
qu'il redirige automatiquement les connexions entrantes sur un port précis
vers un appareil spécifique du réseau local.

```
INTERNET                    ROUTEUR                    RÉSEAU LOCAL

Quelqu'un se connecte  ──>  Port 80 entrant        ──>  192.168.1.50:80
à 86.157.52.21:80           redirigé vers               (serveur web interne)
                            192.168.1.50:80
```

La règle de port forwarding dit : "tout ce qui arrive sur mon port 80
depuis Internet, envoie-le à l'IP 192.168.1.50 sur le port 80."

### Port forwarding et sécurité

Chaque règle de port forwarding ouvre un trou dans le périmètre.
Un service exposé sur Internet est une cible potentielle.

Questions à se poser en audit :
* Quels ports sont forwardés vers l'intérieur ?
* Les services exposés sont-ils à jour et correctement configurés ?
* Y a-t-il des règles de port forwarding oubliées qui exposent des services
non maintenus ?

Les routeurs de particuliers mal configurés avec des ports forwardés
oubliés sont une surface d'attaque classique.

---

## Partie 3 : Les Firewalls

### C'est quoi un firewall

Un firewall est un système qui contrôle le trafic réseau entrant et sortant
en appliquant des règles prédéfinies. C'est le gardien du périmètre réseau.

Il décide pour chaque paquet : est-ce qu'il passe ou est-ce qu'il est bloqué ?

### Les types de firewalls

**Firewall stateless (sans état)**
Il examine chaque paquet individuellement sans tenir compte du contexte.
Il applique des règles simples : si l'IP source est X et le port destination
est Y alors accepter ou rejeter.

Rapide mais limité. Il ne sait pas si un paquet fait partie d'une connexion
légitime établie ou d'une attaque. Un attaquant peut parfois contourner
un firewall stateless en forgeant des paquets qui respectent les règles
mais ne font pas partie d'une vraie connexion.

**Firewall stateful (avec état)**
Il suit l'état de chaque connexion TCP. Il sait si un paquet entrant
fait partie d'une connexion déjà établie et légitime ou s'il arrive
de nulle part.

Beaucoup plus sécurisé. C'est le standard aujourd'hui dans les entreprises.
Un paquet ACK qui arrive sans SYN préalable correspondant sera bloqué
parce que le firewall sait qu'aucune connexion n'a été établie.

**Next Generation Firewall (NGFW)**
Va au-delà du simple filtrage par IP et port. Il inspecte le contenu
des paquets (Deep Packet Inspection), identifie les applications,
détecte les signatures de malware, et peut bloquer du trafic même
sur des ports standards. Un NGFW peut bloquer du trafic HTTP malveillant
sur le port 80 là où un firewall classique laisserait tout passer
puisque le port 80 est autorisé.

### Les règles de firewall

Une règle de firewall définit une action sur un trafic correspondant
à des critères précis.

| Champ | Description |
|-------|-------------|
| Source IP | D'où vient la connexion |
| Destination IP | Vers où va la connexion |
| Port source | Port de l'expéditeur |
| Port destination | Port du service ciblé |
| Protocole | TCP, UDP, ICMP |
| Action | Accepter, rejeter (drop) ou refuser (reject) |

**Drop vs Reject**
Drop : le paquet est silencieusement jeté. L'expéditeur ne reçoit
aucune réponse et ne sait pas si c'est un firewall ou si l'hôte
n'existe pas. Préférable en sécurité car il ne donne pas d'information.

Reject : le paquet est bloqué mais l'expéditeur reçoit un message
d'erreur ICMP "destination unreachable". Confirme à l'attaquant
qu'il y a quelque chose derrière.

### Zones de sécurité

Les firewalls d'entreprise organisent le réseau en zones avec des
niveaux de confiance différents.

**Zone Internet (non trusted)**
Tout le trafic entrant d'Internet. Niveau de confiance zéro.

**Zone DMZ (DeMilitarized Zone)**
Zone intermédiaire qui héberge les serveurs accessibles depuis Internet
(serveur web, serveur mail, DNS). Isolée du réseau interne. Si un
serveur en DMZ est compromis, l'attaquant ne peut pas rebondir
directement vers le réseau interne.

**Zone LAN interne (trusted)**
Le réseau des postes utilisateurs et des serveurs internes. Niveau
de confiance élevé. N'est jamais directement accessible depuis Internet.

```
INTERNET ──> [FIREWALL] ──> DMZ (serveurs exposés)
                        ──> [FIREWALL INTERNE] ──> LAN (réseau interne)
```

---

## Partie 4 : Les VPN

### C'est quoi un VPN

Un VPN (Virtual Private Network) crée un tunnel chiffré entre deux
points à travers Internet. Il permet à des appareils distants de
communiquer comme s'ils étaient sur le même réseau local.

### Les cas d'usage

**Accès distant sécurisé**
Un employé en télétravail se connecte au VPN de l'entreprise. Son
ordinateur rejoint virtuellement le réseau interne. Il peut accéder
aux serveurs internes, aux partages de fichiers, comme s'il était
physiquement au bureau. Tout le trafic est chiffré entre lui et
le serveur VPN.

**Interconnexion de sites**
Une entreprise avec plusieurs bureaux géographiques peut les relier
via des VPN site-à-site. Les deux réseaux locaux communiquent de
manière sécurisée à travers Internet comme s'ils étaient un seul réseau.

**Confidentialité du trafic**
Chiffrer le trafic pour éviter l'interception sur des réseaux non
fiables comme le WiFi public.

### Comment ça fonctionne

Le VPN encapsule les paquets dans un nouveau paquet chiffré.

```
PAQUET ORIGINAL
[IP source: 192.168.1.10][IP dest: 10.10.10.50][DATA]

PAQUET VPN ENCAPSULÉ
[IP source: 86.x.x.x][IP dest: VPN_SERVER][CHIFFRÉ[IP: 192.168.1.10][IP: 10.10.10.50][DATA]]
```

Un observateur sur Internet voit uniquement le paquet extérieur
chiffré entre ton IP publique et le serveur VPN. Le contenu réel
et la destination finale sont invisibles.

### Les protocoles VPN courants

| Protocole | Caractéristiques |
|-----------|-----------------|
| OpenVPN | Open source, très sécurisé, flexible. Standard en entreprise |
| WireGuard | Moderne, très rapide, code minimal donc moins de surface d'attaque |
| IPSec | Robuste, souvent utilisé pour les VPN site-à-site |
| L2TP/IPSec | Combinaison couche 2 et IPSec. Moins performant que les modernes |
| PPTP | Ancien, vulnérabilités connues. A éviter |

### VPN et Zero Trust

Le VPN traditionnel part d'une hypothèse dangereuse : une fois connecté
au réseau interne via VPN, l'utilisateur est de confiance et peut accéder
à tout. Si ses credentials VPN sont compromis, l'attaquant accède à tout.

Le modèle Zero Trust remet en question cette logique : même sur le réseau
interne, chaque accès à chaque ressource doit être authentifié et autorisé
individuellement. C'est la direction que prennent les architectures modernes.

---

## Partie 5 : Les technologies d'extension réseau

### Proxy

Un proxy est un intermédiaire entre les clients et Internet. Les requêtes
des clients passent par le proxy qui les transmet en leur nom.

**Forward Proxy**
Placé côté client. Le client envoie ses requêtes au proxy qui les
transmet à Internet. Permet de filtrer le trafic sortant, de cacher
l'IP des clients, et de mettre en cache les ressources fréquemment
accédées.

**Reverse Proxy**
Placé côté serveur. Les requêtes entrantes arrivent sur le reverse
proxy qui les distribue aux serveurs internes. Protège les serveurs
internes, répartit la charge, et peut inspecter le trafic entrant.

### DNS

Le DNS (Domain Name System) traduit les noms de domaine en adresses IP.
C'est l'annuaire d'Internet. Sans DNS, tu devrais retenir l'IP de chaque
site que tu veux visiter.

```
Tu tapes : google.com
DNS répond : 142.250.185.46
Ton navigateur se connecte à : 142.250.185.46
```

Le DNS est critique pour la sécurité. Des attaques comme le DNS Spoofing
ou le DNS Hijacking peuvent rediriger les utilisateurs vers de faux sites
même s'ils tapent la bonne URL. DNSSEC est le protocole qui sécurise
les réponses DNS avec des signatures cryptographiques.

---

## Synthèse : architecture réseau complète

```
INTERNET
    |
[FIREWALL PÉRIMÉTRIQUE]
    |
    ├── [DMZ]
    │    ├── Serveur Web (port 80/443 ouvert depuis Internet)
    │    ├── Serveur Mail (port 25/465 ouvert)
    │    └── Serveur DNS public
    |
[FIREWALL INTERNE]
    |
[LAN INTERNE]
    ├── Sous-réseau utilisateurs (192.168.1.0/24)
    ├── Sous-réseau serveurs (10.10.10.0/24)
    └── Sous-réseau administration (10.10.20.0/24)
    |
[SERVEUR VPN]
    |
[EMPLOYÉS EN TÉLÉTRAVAIL]
```

Chaque couche de cette architecture correspond à un niveau de contrôle
et de confiance différent. C'est la défense en profondeur appliquée
à l'architecture réseau.

---

## Takeaway GRC

| Technologie | Risque si absent ou mal configuré | Contrôle ISO 27001 |
|-------------|----------------------------------|--------------------|
| Firewall stateful | Trafic non contrôlé, connexions anormales non détectées | A.8.20 Sécurité réseau |
| DMZ | Serveurs exposés directement connectés au LAN interne | A.8.22 Cloisonnement |
| Port forwarding non documenté | Services non maintenus exposés sur Internet | A.8.8 Gestion des vulnérabilités |
| VPN sans MFA | Credential compromise = accès total au réseau interne | A.8.5 Authentification |
| DNS non sécurisé | DNS Hijacking, redirection vers sites malveillants | A.8.20 Sécurité réseau |
| Proxy absent | Trafic sortant non filtré, exfiltration non détectée | A.8.23 Filtrage web |

**Les questions à poser lors d'un audit**
* Y a-t-il une DMZ entre Internet et le réseau interne ?
* Les règles de firewall sont-elles documentées et revues régulièrement ?
* Le VPN utilise-t-il une authentification multifacteur ?
* Les règles de port forwarding sont-elles toutes justifiées et documentées ?
* Le trafic DNS est-il surveillé pour détecter des exfiltrations via DNS tunneling ?
* Les zones réseau sont-elles cloisonnées avec le principe du moindre privilège ?

Un réseau sans DMZ, sans VPN sécurisé, et avec des règles de firewall
jamais révisées c'est une non-conformité directe aux exigences NIS2
sur la gestion des risques liés aux réseaux, et un risque opérationnel
majeur pour toute organisation soumise à DORA ou aux obligations
sectorielles de l'ANSSI.
