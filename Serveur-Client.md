<html><head></head><body><h1>🔌 Client-Server Basics — Wiki</h1>
<p><strong>Plateforme</strong> : TryHackMe | <strong>Module</strong> : Computer Fundamentals<br>
<hr>
<h2>🗺️ Vue d'ensemble</h2>
<p>Avant les réseaux, les ordinateurs fonctionnaient en silo. L'interconnexion des systèmes a fait émerger une spécialisation naturelle : certaines machines fournissent des services, d'autres les consomment. C'est l'origine du modèle client-serveur, qui structure l'intégralité des communications sur internet aujourd'hui.</p>
<hr>
<h2>🍕 Le modèle client-serveur — L'analogie pizza</h2>
<p>La meilleure façon de comprendre le modèle client-serveur est l'analogie de la pizzeria.</p>
<blockquote>
<p>Alice et Bob veulent commander une pizza chez Luigi's. Alice choisit sur le menu, Bob prend la voiture, entre l'adresse dans son GPS, se rend chez Luigi's, passe la commande, et rapporte la pizza.</p>
</blockquote>
<p>Chaque élément de cette histoire correspond à un concept réseau :</p>

Concept réseau | Élément de l'analogie | Explication
-- | -- | --
Client | Alice + Bob | Initie la demande de service
Serveur | Luigi's Pizza | Fournit le service demandé
Requête | La commande passée | Ce que le client demande
Réponse | La pizza livrée | Ce que le serveur renvoie
Protocole | La langue et les règles de commande | Comment client et serveur se comprennent
Port | La porte spécifique (A=emporter, B=sur place, C=livraison) | Identifie quel service sur le serveur
DNS | Le GPS | Convertit un nom en adresse IP
IP Address | L'adresse physique de Luigi's | Localisation réseau du serveur


<hr>
<h2>📋 Questions d'audit</h2>
<ul>
<li>HTTPS est-il enforced sur toutes les applications web exposées (redirection automatique HTTP → HTTPS) ?</li>
<li>Les cookies de session sont-ils configurés avec les flags HttpOnly, Secure et SameSite ?</li>
<li>La durée de vie des sessions est-elle limitée et les sessions inactives expirées automatiquement ?</li>
<li>Les pages d'erreur exposent-elles des informations techniques (chemins, versions, stack traces) ?</li>
<li>Seuls les ports nécessaires sont-ils ouverts et accessibles depuis l'extérieur ?</li>
<li>Le DNS est-il protégé contre le spoofing (DNSSEC activé) ?</li>
</ul>
<hr>
<h2>🔗 Liens utiles</h2>
<ul>
<li><a href="https://developer.mozilla.org/fr/docs/Web/HTTP">MDN — HTTP</a></li>
<li><a href="https://developer.mozilla.org/fr/docs/Web/HTTP/Methods">MDN — Méthodes HTTP</a></li>
<li><a href="https://owasp.org/www-community/attacks/Session_hijacking_attack">OWASP — Session Management</a></li>
<li><a href="https://www.rfc-editor.org/rfc/rfc9110">RFC 9110 — HTTP Semantics</a></li>
<li><a href="https://www.iso.org/standard/27001">ISO 27001:2022 — A.8.20 Sécurité des réseaux</a></li>
</ul></body></html># 🔌 Client-Server Basics — Wiki

**Plateforme** : TryHackMe | **Module** : Computer Fundamentals  
**Difficulté** : Débutant | **Statut** : 🔄 En cours

---

## 🗺️ Vue d'ensemble

Avant les réseaux, les ordinateurs fonctionnaient en silo. L'interconnexion des systèmes a fait émerger une spécialisation naturelle : certaines machines fournissent des services, d'autres les consomment. C'est l'origine du modèle client-serveur, qui structure l'intégralité des communications sur internet aujourd'hui.

---

## 🍕 Le modèle client-serveur — L'analogie pizza

La meilleure façon de comprendre le modèle client-serveur est l'analogie de la pizzeria.

> Alice et Bob veulent commander une pizza chez Luigi's. Alice choisit sur le menu, Bob prend la voiture, entre l'adresse dans son GPS, se rend chez Luigi's, passe la commande, et rapporte la pizza.

Chaque élément de cette histoire correspond à un concept réseau :

| Concept réseau | Élément de l'analogie | Explication |
|---|---|---|
| Client | Alice + Bob | Initie la demande de service |
| Serveur | Luigi's Pizza | Fournit le service demandé |
| Requête | La commande passée | Ce que le client demande |
| Réponse | La pizza livrée | Ce que le serveur renvoie |
| Protocole | La langue et les règles de commande | Comment client et serveur se comprennent |
| Port | La porte spécifique (A=emporter, B=sur place, C=livraison) | Identifie quel service sur le serveur |
| DNS | Le GPS | Convertit un nom en adresse IP |
| IP Address | L'adresse physique de Luigi's | Localisation réseau du serveur |

**Règle fondamentale : c'est toujours le client qui initie la requête.** Le serveur attend et répond, il ne contacte jamais le client en premier.

---

## 🧱 Les concepts fondamentaux

### Client

Le client est le système qui initie une requête pour consommer un service. Dans le contexte web, le client est typiquement un navigateur.

Exemples de clients : navigateur web, application mobile, script Python qui appelle une API, terminal curl.

---

### Serveur

Le serveur est le système qui écoute les connexions entrantes et répond aux requêtes des clients. Il peut servir plusieurs clients simultanément.

Exemples de serveurs : serveur web (Apache, Nginx), serveur de base de données (MySQL), serveur de messagerie (Postfix).

---

### Protocole

Un protocole définit les règles de communication entre un client et un serveur. Il spécifie :

* Les commandes que les deux parties comprennent
* La structure d'une requête valide
* La syntaxe utilisée
* Les réponses attendues pour chaque type de requête
* Les réponses à renvoyer en cas d'erreur

Sans protocole commun, client et serveur ne peuvent pas se comprendre — comme commander une pizza en japonais dans une pizzeria italienne.

---

### Port

Un port identifie un service spécifique sur un serveur. Un même serveur peut faire tourner plusieurs services simultanément, chacun écoutant sur un port différent.

Ports standards courants :

| Port | Protocole | Service |
|---|---|---|
| 80 | HTTP | Web non chiffré |
| 443 | HTTPS | Web chiffré |
| 22 | SSH | Accès distant sécurisé |
| 21 | FTP | Transfert de fichiers |
| 25 | SMTP | Envoi d'emails |
| 53 | DNS | Résolution de noms |
| 3306 | MySQL | Base de données |

> **Point GRC** : chaque port ouvert est une surface d'attaque potentielle. Le principe du moindre privilège s'applique aux ports : seuls les ports nécessaires au fonctionnement du service doivent être exposés. ISO 27001 A.8.20 — sécurité des réseaux.

---

### DNS (Domain Name System)

Le DNS traduit un nom de domaine lisible par un humain en adresse IP utilisable par les machines. Comme un GPS qui convertit un nom de lieu en coordonnées géographiques.

```
tryhackme.com  →  DNS  →  104.21.51.118
```

Sans DNS, il faudrait mémoriser les adresses IP de chaque site web. Le DNS est souvent appelé l'annuaire d'internet.

---

### Adresse IP

L'adresse réseau d'un serveur. Équivalent d'une adresse postale pour les systèmes informatiques. Permet d'identifier et de localiser un système sur un réseau.

---

## 🌐 HTTP(S) — Le protocole du web

### Définition

HTTP (Hypertext Transfer Protocol) est le protocole de communication utilisé sur le web. HTTPS est sa version sécurisée, chiffrée via TLS.

Caractéristique fondamentale : **stateless** (sans état). Chaque requête est traitée indépendamment. Le serveur ne conserve aucune mémoire des requêtes précédentes.

---

### Statefulness en pratique

Les sites modernes contournent la nature stateless de HTTP via des mécanismes de session :

```
1. L'utilisateur soumet ses identifiants (requête POST)
        ↓
2. Le serveur authentifie l'utilisateur
        ↓
3. Le serveur crée un identifiant de session unique
        ↓
4. L'identifiant est stocké dans un cookie ou un token
        ↓
5. Le navigateur joint cet identifiant à chaque requête suivante
        ↓
6. Le serveur reconnaît la session → l'utilisateur reste connecté
```

Sans ce mécanisme, l'utilisateur devrait se reconnecter à chaque clic.

> **Point GRC** : les cookies de session et les tokens d'authentification sont des cibles à haute valeur. Leur vol permet une usurpation de compte sans connaître le mot de passe. C'est le principe du **session hijacking**. Les contrôles associés : HttpOnly et Secure sur les cookies, durée de vie limitée des sessions, HTTPS obligatoire.

---

### Les 9 méthodes HTTP

| Méthode | Rôle | Usage courant |
|---|---|---|
| **GET** | Récupérer une ressource | Charger une page web |
| **POST** | Envoyer des données au serveur | Formulaire de login, soumission de données |
| **PUT** | Créer ou remplacer une ressource | Mise à jour complète via API |
| **DELETE** | Supprimer une ressource | Suppression via API |
| **PATCH** | Modifier partiellement une ressource | Mise à jour partielle via API |
| HEAD | Récupérer les headers uniquement (sans body) | Vérifier si une ressource existe |
| OPTIONS | Lister les méthodes supportées | Préflight CORS |
| CONNECT | Établir un tunnel | Proxies HTTPS |
| TRACE | Diagnostic — renvoie la requête telle quelle | Debug (désactivé en production) |

---

### Anatomie d'une requête GET

Quand un utilisateur tape une URL, le navigateur construit automatiquement une requête GET :

```
GET / HTTP/1.1
Host: httpdemo.local:8080
User-Agent: Mozilla/5.0
Accept: text/html
```

Champs clés visibles dans les outils développeur (F12 → onglet Réseau) :

| Champ | Description | Exemple |
|---|---|---|
| Scheme | Protocole utilisé | HTTP / HTTPS |
| Host | Nom du serveur cible | httpdemo.local |
| Filename | Ressource demandée | `/` → index.html |
| Address | Adresse IP du serveur | 127.0.0.1 |
| Status | Résultat de la requête | 200 OK |

---

### Structure d'une réponse HTTP

La réponse du serveur est divisée en deux parties :

**En-tête de réponse (Response Header)**
Métadonnées sur la réponse :
* Code de statut
* Type de contenu (Content-Type)
* Date
* Cookies
* Directives de cache

**Corps de réponse (Response Body)**
Le contenu réel demandé :
* HTML pour une page web
* JSON pour une réponse API
* Données binaires pour un téléchargement

---

### Codes de statut HTTP

| Code | Signification | Contexte |
|---|---|---|
| 200 OK | Succès | La ressource est renvoyée |
| 201 Created | Ressource créée | Réponse à un POST/PUT réussi |
| 301 / 302 | Redirection permanente / temporaire | Changement d'URL |
| 400 Bad Request | Requête malformée | Syntaxe incorrecte |
| 401 Unauthorized | Authentification requise | Non connecté |
| 403 Forbidden | Accès refusé | Connecté mais sans permission |
| 404 Not Found | Ressource inexistante | Mauvaise URL |
| 500 Internal Server Error | Erreur côté serveur | Bug applicatif |

> **Point GRC** : les codes 403 et 404 sont exploités lors de la phase de reconnaissance d'une attaque. Un attaquant peut cartographier la structure d'une application en analysant les réponses. Les pages d'erreur ne doivent jamais exposer d'informations techniques (stack traces, chemins de fichiers, versions de frameworks).

---

## 🔄 Flux complet d'une requête web

```
L'utilisateur tape une URL dans le navigateur
        ↓
DNS résout le nom de domaine → adresse IP
        ↓
Le navigateur se connecte au serveur sur le bon port (80 ou 443)
        ↓
Le navigateur envoie une requête GET
        ↓
Le serveur traite la requête
        ↓
Le serveur renvoie la réponse (header + body)
        ↓
Le navigateur affiche la page
```

---

## 🛡️ Enjeux de sécurité

| Concept | Risque | Contrôle | Référentiel |
|---|---|---|---|
| HTTP vs HTTPS | Interception des données en transit (MITM) | Forcer HTTPS, HSTS | ISO 27001 A.8.24 |
| Session / Cookies | Session hijacking, vol de token | HttpOnly, Secure, SameSite, durée limitée | ISO 27001 A.8.5 |
| Méthode GET | Données sensibles exposées dans l'URL et les logs | Ne jamais passer de données sensibles en GET | ISO 27001 A.8.28 |
| Ports exposés | Surface d'attaque inutile | Fermer les ports non nécessaires, firewall | ISO 27001 A.8.20 |
| Codes d'erreur | Reconnaissance et cartographie applicative | Pages d'erreur génériques, pas de stack traces | ISO 27001 A.8.28 |
| DNS | DNS spoofing, cache poisoning | DNSSEC, résolveurs de confiance | ISO 27001 A.8.20 |

---

## 📋 Questions d'audit

* HTTPS est-il enforced sur toutes les applications web exposées (redirection automatique HTTP → HTTPS) ?
* Les cookies de session sont-ils configurés avec les flags HttpOnly, Secure et SameSite ?
* La durée de vie des sessions est-elle limitée et les sessions inactives expirées automatiquement ?
* Les pages d'erreur exposent-elles des informations techniques (chemins, versions, stack traces) ?
* Seuls les ports nécessaires sont-ils ouverts et accessibles depuis l'extérieur ?
* Le DNS est-il protégé contre le spoofing (DNSSEC activé) ?

---

## 🔗 Liens utiles

* [[MDN — HTTP](https://developer.mozilla.org/fr/docs/Web/HTTP)](https://developer.mozilla.org/fr/docs/Web/HTTP)
* [[MDN — Méthodes HTTP](https://developer.mozilla.org/fr/docs/Web/HTTP/Methods)](https://developer.mozilla.org/fr/docs/Web/HTTP/Methods)
* [[OWASP — Session Management](https://owasp.org/www-community/attacks/Session_hijacking_attack)](https://owasp.org/www-community/attacks/Session_hijacking_attack)
* [[RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)](https://www.rfc-editor.org/rfc/rfc9110)
* [[ISO 27001:2022 — A.8.20 Sécurité des réseaux](https://www.iso.org/standard/27001)](https://www.iso.org/standard/27001)