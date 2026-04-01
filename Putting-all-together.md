<html><head></head><body><h1>🔗 Putting It All Together — Wiki</h1>
<p><strong>Plateforme</strong> : TryHackMe | <strong>Module</strong> : How The Web Works<br>
<hr>
<h2>🗺️ Vue d'ensemble</h2>
<p>Cette room synthétise tous les mécanismes vus dans le module : DNS, HTTP, HTML, JavaScript. Elle introduit en plus les composants d'infrastructure qui s'intercalent entre l'utilisateur et le serveur web, et détaille le fonctionnement interne d'un serveur web. L'objectif est de comprendre l'intégralité du flux d'une requête web, de la frappe dans la barre d'adresse jusqu'à l'affichage de la page.</p>
<hr>
<h2>🔄 Flux complet d'une requête web</h2>
<p>Quand un utilisateur tape <code>tryhackme.com</code> dans son navigateur, voici exactement ce qui se passe :</p>

Étape | Action | Composant
-- | -- | --
1 | L'utilisateur saisit l'URL | Navigateur
2 | Vérification du cache DNS local | Cache local
3 | Interrogation du serveur DNS récursif | FAI / résolveur configuré
4 | Interrogation du serveur racine pour trouver le serveur autoritaire | Serveurs racine DNS
5 | Le serveur autoritaire renvoie l'adresse IP | DNS autoritaire
6 | Connexion au serveur web sur le port 80 ou 443 | TCP / handshake TLS
7 | La requête passe par le WAF | Web Application Firewall
8 | La requête passe par le load balancer | Load Balancer
9 | Le serveur web reçoit la requête GET | Serveur web
10 | L'application web interroge la base de données | Base de données
11 | Le navigateur affiche le HTML | Navigateur


<hr>
<h2>📋 Questions d'audit</h2>
<ul>
<li>L'architecture réseau documente-t-elle l'ensemble des composants entre l'utilisateur et les données (WAF, LB, serveur, BDD) ?</li>
<li>Les health checks du load balancer sont-ils supervisés et alertés en cas d'échec ?</li>
<li>Le CDN est-il configuré pour ne servir que des fichiers statiques, sans exposer de données sensibles ?</li>
<li>Les règles du WAF sont-elles maintenues à jour et testées régulièrement ?</li>
<li>Les virtual hosts sont-ils correctement isolés les uns des autres ?</li>
<li>Le principe du moindre privilège est-il appliqué sur les comptes de connexion à la base de données ?</li>
</ul>
<hr>
<h2>🔗 Liens utiles</h2>
<ul>
<li><a href="https://owasp.org/www-project-top-ten/">OWASP Top 10</a></li>
<li><a href="https://owasp.org/www-community/Web_Application_Firewall">OWASP — Web Application Firewall</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/How_the_Web_works">MDN — How the Web Works</a></li>
<li><a href="https://www.iso.org/standard/27001">ISO 27001:2022 — A.8.22 Filtrage des réseaux</a></li>
<li><a href="https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-05-en">DNSSEC — ICANN</a></li>
</ul></body></html># 🔗 Putting It All Together — Wiki

**Plateforme** : TryHackMe | **Module** : How The Web Works  
**Difficulté** : Débutant | **Statut** : 🔄 En cours

---

## 🗺️ Vue d'ensemble

Cette room synthétise tous les mécanismes vus dans le module : DNS, HTTP, HTML, JavaScript. Elle introduit en plus les composants d'infrastructure qui s'intercalent entre l'utilisateur et le serveur web, et détaille le fonctionnement interne d'un serveur web. L'objectif est de comprendre l'intégralité du flux d'une requête web, de la frappe dans la barre d'adresse jusqu'à l'affichage de la page.

---

## 🔄 Flux complet d'une requête web

Quand un utilisateur tape `tryhackme.com` dans son navigateur, voici exactement ce qui se passe :

| Étape | Action | Composant |
|---|---|---|
| 1 | L'utilisateur saisit l'URL | Navigateur |
| 2 | Vérification du cache DNS local | Cache local |
| 3 | Interrogation du serveur DNS récursif | FAI / résolveur configuré |
| 4 | Interrogation du serveur racine pour trouver le serveur autoritaire | Serveurs racine DNS |
| 5 | Le serveur autoritaire renvoie l'adresse IP | DNS autoritaire |
| 6 | Connexion au serveur web sur le port 80 ou 443 | TCP / handshake TLS |
| 7 | La requête passe par le WAF | Web Application Firewall |
| 8 | La requête passe par le load balancer | Load Balancer |
| 9 | Le serveur web reçoit la requête GET | Serveur web |
| 10 | L'application web interroge la base de données | Base de données |
| 11 | Le navigateur affiche le HTML | Navigateur |

### Trois phases distinctes

**Phase 1 — Résolution DNS (étapes 2 à 5)**
Trouver l'adresse IP correspondant au nom de domaine. Le navigateur ne peut pas envoyer de paquets sans savoir où les envoyer.

**Phase 2 — Sécurité et routage (étapes 6 à 8)**
Établir la connexion réseau, filtrer les requêtes malveillantes, distribuer la charge entre les serveurs.

**Phase 3 — Traitement et affichage (étapes 9 à 11)**
Le serveur génère la réponse, interroge la base de données si nécessaire, et renvoie le HTML que le navigateur va rendre.

> **Point GRC** : chaque composant de ce flux représente une surface d'attaque distincte. Une cartographie complète de l'architecture est indispensable pour toute analyse de risque ou audit de sécurité applicative.

---

## ⚙️ Composants d'infrastructure

### Load Balancer

Un load balancer se place devant plusieurs serveurs backend identiques et distribue le trafic entrant. Deux objectifs principaux :

* **Scalabilité** : absorber de forts volumes de trafic sans surcharger un seul serveur
* **Haute disponibilité** : si un serveur tombe, le trafic est redirigé vers les autres automatiquement

#### Algorithmes de distribution

| Algorithme | Fonctionnement |
|---|---|
| Round-robin | Envoie les requêtes à chaque serveur à tour de rôle |
| Weighted (pondéré) | Envoie vers le serveur le moins chargé en temps réel |

#### Health checks

Le load balancer envoie périodiquement des requêtes à chaque serveur pour vérifier qu'il répond correctement. Si un serveur ne répond pas ou répond avec une erreur, il est retiré du pool jusqu'à ce qu'il se rétablisse.

### CDN (Content Delivery Network)

Un CDN héberge les fichiers statiques d'un site (JavaScript, CSS, images, vidéos) sur des milliers de serveurs répartis mondialement. Quand un utilisateur demande un fichier statique, le CDN l'oriente vers le serveur géographiquement le plus proche, réduisant la latence et le trafic vers le serveur d'origine.

**Fichiers concernés** : tout ce qui ne change pas en fonction de l'utilisateur.

### Base de données

Les serveurs web communiquent avec des bases de données pour stocker et récupérer des données dynamiques. Bases de données courantes :

| Base de données | Type | Usage typique |
|---|---|---|
| MySQL / MariaDB | Relationnel (SQL) | Applications web généralistes |
| MSSQL | Relationnel (SQL) | Environnements Microsoft |
| PostgreSQL | Relationnel (SQL) | Applications complexes, données géographiques |
| MongoDB | Non-relationnel (NoSQL) | Données non structurées, APIs |

### WAF (Web Application Firewall)

Le WAF s'intercale entre la requête de l'utilisateur et le serveur web. Il analyse chaque requête avant qu'elle n'atteigne l'infrastructure backend.

Fonctions principales :

* Détection des signatures d'attaques connues (SQLi, XSS, traversée de répertoire...)
* Distinction navigateur réel / bot automatisé
* **Rate limiting** : limitation du nombre de requêtes par IP par seconde pour contrer les attaques DDoS et le brute force
* Blocage et journalisation des requêtes suspectes

> **Point GRC** : un WAF est un contrôle préventif de détection. Il ne remplace pas le développement sécurisé, mais constitue une couche de défense en profondeur. ISO 27001 A.8.22 (filtrage des réseaux) et A.8.23 (filtrage web) sont les contrôles directement associés.

---

## 🖥️ Fonctionnement d'un serveur web

### Définition

Un serveur web est un logiciel qui écoute les connexions entrantes et répond via le protocole HTTP. Serveurs les plus courants :

* **Apache** — open source, très répandu sur Linux
* **Nginx** — performant, souvent utilisé comme reverse proxy
* **IIS** — intégré à Windows Server
* **Node.js** — JavaScript côté serveur

### Répertoire racine

Chaque serveur web sert les fichiers depuis un répertoire racine défini dans sa configuration :

| Serveur | Répertoire racine par défaut |
|---|---|
| Apache | `/var/www/html` |
| Nginx | `/var/www/html` |
| IIS | `C:\inetpub\wwwroot` |

Une requête vers `http://example.com/photo.jpg` cherchera le fichier à `/var/www/html/photo.jpg` sur le serveur.

### Virtual Hosts

Un seul serveur physique peut héberger plusieurs sites distincts grâce aux virtual hosts. Le serveur lit l'en-tête `Host` de la requête HTTP et route vers le bon répertoire.

```
Requête avec Host: one.com  →  /var/www/one.com/
Requête avec Host: two.com  →  /var/www/two.com/
```

Il n'y a pas de limite au nombre de virtual hosts sur un même serveur.

### Contenu statique vs dynamique

| Type | Description | Exemples |
|---|---|---|
| Statique | Fichier servi tel quel depuis le disque | HTML, CSS, images, vidéos |
| Dynamique | Contenu généré en temps réel par du code backend | Profil utilisateur, résultats de recherche, dashboard |

### Langages backend

Le contenu dynamique est produit par du code qui s'exécute sur le serveur, invisible au navigateur. Le navigateur ne reçoit jamais le code source, uniquement le résultat rendu.

Langages courants : PHP, Python, Ruby, Node.js, Perl.

Exemple PHP :

```php
<?php
    echo "Bonjour " . $_GET["name"] . " !";
?>
```

Une requête vers `http://example.com/hello.php?name=Pierre` renvoie :

```
Bonjour Pierre !
```

> **Point GRC** : le code backend est une surface d'attaque critique. Les injections (SQL, commande, LDAP) ciblent précisément la couche qui traite les inputs utilisateur avant de les passer à la base de données ou au système. ISO 27001 A.8.28 (secure coding) et OWASP ASVS Level 2 couvrent ces exigences.

---

## 🛡️ Surface d'attaque par composant

| Composant | Vecteurs d'attaque principaux | Contrôles associés |
|---|---|---|
| DNS | DNS spoofing, cache poisoning | DNSSEC, surveillance DNS |
| WAF | Bypass WAF, évasion de signatures | Mise à jour des règles, tuning régulier |
| Load Balancer | Fuite d'IP backend, fixation de session | Masquage des IPs internes, config des sessions |
| Serveur web | Traversée de répertoire, misconfiguration | Hardening, patching, désactivation des modules inutiles |
| Base de données | Injection SQL | Requêtes préparées, principe du moindre privilège |
| Frontend | XSS, injection HTML | Encodage des sorties, Content Security Policy |

---

## 📋 Questions d'audit

* L'architecture réseau documente-t-elle l'ensemble des composants entre l'utilisateur et les données (WAF, LB, serveur, BDD) ?
* Les health checks du load balancer sont-ils supervisés et alertés en cas d'échec ?
* Le CDN est-il configuré pour ne servir que des fichiers statiques, sans exposer de données sensibles ?
* Les règles du WAF sont-elles maintenues à jour et testées régulièrement ?
* Les virtual hosts sont-ils correctement isolés les uns des autres ?
* Le principe du moindre privilège est-il appliqué sur les comptes de connexion à la base de données ?

---

## 🔗 Liens utiles

* [[OWASP Top 10](https://owasp.org/www-project-top-ten/)](https://owasp.org/www-project-top-ten/)
* [[OWASP — Web Application Firewall](https://owasp.org/www-community/Web_Application_Firewall)](https://owasp.org/www-community/Web_Application_Firewall)
* [[MDN — How the Web Works](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/How_the_Web_works)](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/How_the_Web_works)
* [[ISO 27001:2022 — A.8.22 Filtrage des réseaux](https://www.iso.org/standard/27001)](https://www.iso.org/standard/27001)
* [[DNSSEC — ICANN](https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-05-en)](https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-05-en)