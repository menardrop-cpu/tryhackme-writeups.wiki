# 🌐 Cours Complet : DNS in Detail

> Synthèse complète pour la formation cybersécurité
> Parcours : Pre Security > How the Web Works

---

## Introduction

Quand tu tapes `google.com` dans ton navigateur, ton ordinateur ne sait
pas où se trouve Google. Il connaît des adresses IP, pas des noms.
Le DNS est le système qui fait la traduction.

Sans DNS, tu devrais retenir l'adresse IP de chaque site que tu veux
visiter. Avec DNS, tu retiens des noms humainement lisibles et le
système se charge de tout le reste.

C'est l'annuaire téléphonique d'Internet. Et comme tout système critique
d'infrastructure, c'est aussi une surface d'attaque majeure.

---

## Partie 1 : C'est quoi le DNS

DNS signifie **Domain Name System**.

C'est un protocole distribué qui traduit les noms de domaine
(comme `tryhackme.com`) en adresses IP (comme `104.26.10.229`)
que les machines utilisent pour se connecter.

### Pourquoi distribué

Il n'existe pas un seul serveur DNS central qui connaît tous les noms
du monde. Ce serait un point de défaillance unique catastrophique.
À la place, la résolution DNS est répartie sur une hiérarchie de serveurs
qui se délèguent les requêtes.

---

## Partie 2 : La hiérarchie des domaines

Un nom de domaine est structuré de droite à gauche, du plus général
au plus spécifique.

```
           sous-domaine . domaine . TLD
               www     . google  . com
```

### TLD (Top Level Domain)

C'est la partie la plus à droite du domaine. Il en existe deux types.

**gTLD (generic Top Level Domain)**
Indique l'usage ou la nature de l'organisation.
* `.com` : commercial
* `.org` : organisation
* `.edu` : éducation
* `.gov` : gouvernement
* `.net` : réseau

**ccTLD (country code Top Level Domain)**
Indique le pays.
* `.fr` : France
* `.uk` : Royaume-Uni
* `.de` : Allemagne
* `.io` : Territoire britannique de l'Océan Indien, très utilisé par les startups tech

### Second Level Domain

C'est le nom principal du domaine, juste à gauche du TLD.
Dans `tryhackme.com`, le second level domain est `tryhackme`.
Limité à 63 caractères, uniquement lettres, chiffres et tirets.

### Sous-domaine (Subdomain)

Tout ce qui est à gauche du second level domain.
Dans `admin.tryhackme.com`, `admin` est le sous-domaine.
On peut avoir plusieurs niveaux : `blog.admin.tryhackme.com`.
Chaque partie est limitée à 63 caractères.
La longueur totale du nom de domaine ne peut pas dépasser 253 caractères.

---

## Partie 3 : Les types d'enregistrements DNS

Un serveur DNS stocke des enregistrements (records) pour chaque domaine.
Chaque type d'enregistrement a un rôle précis.

### A Record

Traduit un nom de domaine en adresse **IPv4**.

```
tryhackme.com  →  A  →  104.26.10.229
```

### AAAA Record

Traduit un nom de domaine en adresse **IPv6**.

```
tryhackme.com  →  AAAA  →  2606:4700:20::681a:be5
```

### CNAME Record (Canonical Name)

Alias : pointe un nom de domaine vers un autre nom de domaine
plutôt que vers une IP directement.

```
shop.tryhackme.com  →  CNAME  →  shops.myshopify.com
shops.myshopify.com →  A      →  154.45.32.10
```

Utile quand plusieurs sous-domaines doivent pointer vers le même
service sans avoir à mettre à jour plusieurs enregistrements A
si l'IP change.

### MX Record (Mail Exchange)

Indique quel serveur gère les emails pour le domaine.
Contient une priorité : le serveur avec la valeur la plus basse
est contacté en premier.

```
tryhackme.com  →  MX (priority 10)  →  alt1.aspmx.l.google.com
tryhackme.com  →  MX (priority 20)  →  alt2.aspmx.l.google.com
```

Si le serveur prioritaire est indisponible, le suivant prend le relais.

### TXT Record

Stocke du texte libre dans le DNS. Utilisé pour plusieurs purposes.

* Vérification de propriété du domaine (Google, GitHub, etc.)
* SPF (Sender Policy Framework) : liste les serveurs autorisés à envoyer
  des emails au nom du domaine. Lutte contre le spoofing email.
* DKIM : signature cryptographique des emails sortants.
* DMARC : politique de traitement des emails qui échouent SPF/DKIM.

```
tryhackme.com  →  TXT  →  "v=spf1 include:mailgun.org ~all"
```

### TTL (Time To Live)

Chaque enregistrement DNS a un TTL, exprimé en secondes. C'est la durée
pendant laquelle le résultat peut être mis en cache par les résolveurs.

* TTL court (300s) : les changements propagent rapidement mais génèrent
  plus de requêtes vers les serveurs autoritaires.
* TTL long (86400s = 24h) : moins de requêtes mais les changements
  mettent plus de temps à se propager dans le monde.

---

## Partie 4 : Le processus de résolution DNS

Quand tu tapes une URL dans ton navigateur, voilà ce qui se passe
exactement, étape par étape.

### Les acteurs

**Client (ton navigateur)**
Il initie la requête DNS.

**Résolveur récursif (Recursive DNS Server)**
Généralement fourni par ton FAI ou configuré manuellement (8.8.8.8 = Google,
1.1.1.1 = Cloudflare). C'est lui qui fait le travail de recherche à ta place.
Il interroge les autres serveurs et te renvoie la réponse finale.
Il met les réponses en cache pour éviter de refaire la même requête.

**Serveur racine (Root DNS Server)**
Il y en a 13 ensembles dans le monde (identifiés de A à M).
Il ne connaît pas l'IP de `google.com` mais il sait vers quel serveur
TLD se tourner pour `.com`.

**Serveur TLD**
Gère tous les domaines d'un TLD donné.
Le serveur TLD `.com` ne connaît pas l'IP de `google.com` mais il
sait quel serveur est autoritaire pour `google.com`.

**Serveur autoritaire (Authoritative Name Server)**
C'est le serveur final qui détient réellement les enregistrements DNS
du domaine. C'est lui qui répond avec l'IP finale.

### Le processus complet

```
1. Tu tapes tryhackme.com dans ton navigateur

2. Ton ordinateur vérifie d'abord son cache local DNS
   Si l'IP est en cache et le TTL pas expiré → réponse immédiate

3. Sinon, requête vers le Résolveur Récursif (ton FAI ou 8.8.8.8)
   Le résolveur vérifie son propre cache
   Si en cache → réponse immédiate

4. Sinon, le résolveur interroge un Serveur Racine
   "Qui gère .com ?"
   Réponse : "Le serveur TLD .com est à l'adresse X"

5. Le résolveur interroge le Serveur TLD .com
   "Qui est autoritaire pour tryhackme.com ?"
   Réponse : "Le serveur kip.ns.cloudflare.com"

6. Le résolveur interroge le Serveur Autoritaire
   "Quelle est l'IP de tryhackme.com ?"
   Réponse : "104.26.10.229, TTL 300"

7. Le résolveur renvoie l'IP à ton navigateur
   et la met en cache pour 300 secondes

8. Ton navigateur se connecte à 104.26.10.229
```

### Visualisation

```
NAVIGATEUR
    |
    | 1. tryhackme.com ?
    v
RÉSOLVEUR RÉCURSIF (8.8.8.8)
    |                    ^
    | 2. .com ?          | 7. IP finale
    v                    |
SERVEUR RACINE ──> TLD .com ──> SERVEUR AUTORITAIRE
                                "104.26.10.229"
```

---

## Partie 5 : Les outils de diagnostic DNS

### nslookup

Outil en ligne de commande pour interroger des serveurs DNS.

```bash
nslookup tryhackme.com
nslookup -type=MX tryhackme.com
nslookup -type=TXT tryhackme.com
nslookup tryhackme.com 8.8.8.8
```

### dig

Plus puissant que nslookup. Affiche tous les détails de la réponse DNS.

```bash
dig tryhackme.com
dig tryhackme.com MX
dig tryhackme.com TXT
dig @8.8.8.8 tryhackme.com A
```

La sortie de dig montre :
* La question posée
* La réponse (ANSWER SECTION)
* Le TTL restant
* Le serveur interrogé

---

## Partie 6 : DNS et sécurité

Le DNS est un protocole ancien conçu sans sécurité intégrée.
Les requêtes DNS traditionnelles voyagent en clair sur UDP port 53.
Plusieurs attaques exploitent ces faiblesses.

### DNS Spoofing / Cache Poisoning

Un attaquant injecte de faux enregistrements DNS dans le cache d'un
résolveur. Les utilisateurs qui interrogent ce résolveur reçoivent
une fausse IP et sont redirigés vers un serveur malveillant, même
en tapant la bonne URL.

Exemple : tu tapes `bank.com`, le résolveur empoisonné répond avec
l'IP d'un faux site de phishing qui ressemble à ta banque.

Protection : DNSSEC (signataires cryptographiques des réponses DNS).

### DNS Hijacking

L'attaquant compromet le serveur DNS autoritaire ou le résolveur lui-même
et modifie directement les enregistrements. Plus difficile à détecter
car les réponses proviennent de sources légitimes.

### DNS Tunneling

Technique qui encode des données dans des requêtes et réponses DNS
pour exfiltrer des données ou établir un canal de communication discret
qui contourne les firewalls. Le trafic DNS est souvent autorisé
partout car considéré comme inoffensif.

Un malware peut envoyer des données volées encodées dans des noms de
domaine très longs vers un serveur contrôlé par l'attaquant.

```
Requête DNS : 4d616c77617265446174610a.attacker.com
```

Protection : surveillance des requêtes DNS anormalement longues ou
fréquentes, filtrage DNS (Cisco Umbrella, Cloudflare Gateway).

### DNS sur HTTPS (DoH) et DNS sur TLS (DoT)

Protocoles modernes qui chiffrent les requêtes DNS pour éviter
l'interception et la surveillance par des tiers sur le réseau.
DoH envoie les requêtes DNS encapsulées dans du HTTPS (port 443).
DoT utilise TLS sur le port 853.

---

## Takeaway GRC

Le DNS est une infrastructure critique. Une compromission DNS peut
rediriger silencieusement tous les utilisateurs d'une organisation
vers des sites malveillants sans qu'ils s'en rendent compte.

| Risque | Attaque | Contrôle ISO 27001 |
|--------|---------|-------------------|
| Résolveur DNS non sécurisé | Cache poisoning, redirection | A.8.20 Sécurité réseau |
| Enregistrements SPF/DKIM absents | Spoofing email depuis le domaine | A.8.20 Sécurité réseau |
| DNS en clair sur le réseau | Interception et surveillance du trafic | A.8.24 Cryptographie |
| DNS Tunneling non détecté | Exfiltration de données discrète | A.8.16 Surveillance |
| TTL trop long sur les enregistrements | Propagation lente des corrections d'urgence | A.5.30 Continuité SI |
| Serveurs DNS autoritaires non redondants | Indisponibilité totale du domaine | A.8.14 Redondance |

Questions à poser lors d'un audit :
* Les enregistrements SPF, DKIM et DMARC sont-ils configurés ?
* DNSSEC est-il activé sur les domaines critiques ?
* Le trafic DNS est-il surveillé pour détecter le tunneling ?
* Les résolveurs DNS internes sont-ils séparés des résolveurs publics ?
* Y a-t-il des serveurs DNS autoritaires redondants ?
* Les TTL sont-ils adaptés pour permettre une réponse rapide aux incidents ?
