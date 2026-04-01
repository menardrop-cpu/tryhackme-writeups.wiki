# 🌐 How Websites Work — Wiki

**Plateforme** : TryHackMe | **Module** : How The Web Works  
**Difficulté** : Débutant | **Statut** : ✅ Complété

---

## 🗺️ Vue d'ensemble

Cette room introduit les fondamentaux de la construction d'un site web et présente deux vulnérabilités client-side parmi les plus répandues en pratique : l'exposition de données sensibles et l'injection HTML. Ces deux vecteurs sont directement exploitables sans outil spécial, ce qui les rend particulièrement dangereux dans un contexte de production.

---

## 🏗️ Comment fonctionne un site web

Un site web repose sur deux composants distincts :

**Frontend (côté client)**
Le navigateur télécharge et affiche les fichiers envoyés par le serveur. Ces fichiers sont visibles par n'importe quel utilisateur. Trois technologies constituent le frontend :

* **HTML** : structure et contenu de la page
* **CSS** : mise en forme et apparence
* **JavaScript** : comportement dynamique et interactivité

**Backend (côté serveur)**
Le serveur traite les requêtes, interroge les bases de données et génère les réponses. Son code n'est pas directement accessible au navigateur.

> **Point GRC** : la distinction frontend / backend est fondamentale pour évaluer la surface d'attaque d'une application. Tout ce qui est côté client doit être considéré comme public et potentiellement modifiable par l'utilisateur.

---

## 🧱 HTML — Structure de base

HTML (HyperText Markup Language) définit la structure d'une page via des balises imbriquées.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Titre de la page</title>
    </head>
    <body>
        <h1>Titre principal</h1>
        <p>Un paragraphe de texte</p>
        <button onclick="maFonction()">Cliquer ici</button>
    </body>
</html>
```

Les attributs clés à connaître :

| Attribut | Rôle |
|---|---|
| `id` | Identifiant unique d'un élément |
| `class` | Groupe d'éléments pour le CSS |
| `href` | URL cible d'un lien `<a>` |
| `src` | Source d'une image ou d'un script |
| `onclick` | Fonction JavaScript déclenchée au clic |

---

## ⚡ JavaScript — Dynamisme et manipulation du DOM

JavaScript permet de modifier le contenu d'une page en temps réel sans rechargement. Il agit sur le DOM (Document Object Model), la représentation en arbre de la page HTML.

### Manipulation de contenu

```javascript
// Modifier le texte d'un élément
document.getElementById("demo").innerHTML = "Nouveau contenu";

// Version sécurisée — traite l'input comme du texte brut
document.getElementById("demo").innerText = "Nouveau contenu";
```

### Erreur de syntaxe courante

```html
<!-- ❌ INCORRECT : le code est dans l'attribut type -->
<script type=document.getElementById("demo").innerHTML = "Hack the Planet"</script>

<!-- ✅ CORRECT : le code est dans le corps de la balise -->
<script>
    document.getElementById("demo").innerHTML = "Hack the Planet";
</script>
```

La balise `<script>` n'a pas besoin d'attribut `type`. Le JavaScript va directement entre les balises ouvrante et fermante.

---

## 🔓 Sensitive Data Exposure — Exposition de données sensibles

### Définition

L'exposition de données sensibles survient quand un développeur laisse des informations confidentielles accessibles côté client, dans le code source HTML ou JavaScript visible par le navigateur.

### Comment y accéder

Aucun outil spécial n'est nécessaire :

* `Ctrl+U` : afficher le code source de la page
* `F12` > onglet Sources : naviguer dans les fichiers
* `Ctrl+F` dans la source : rechercher des mots-clés

### Mots-clés à rechercher

```
password    passwd    secret    token
api_key     admin     credentials    auth
<!--        config    debug
```

### Exemples de données exposées

```html
<!-- username: admin password: p@ssw0rd123 -->
```

```javascript
var adminPanelUrl = "/admin/dashboard";
var apiKey = "sk-prod-a8f3...";
var dbPassword = "mysql_secret";
```

### Impact

* Compromission de comptes administrateurs
* Accès non autorisé à des panels d'administration
* Exfiltration de clés API et tokens d'authentification
* Accès direct à des fonctionnalités backend protégées

### Cadre réglementaire et normatif

| Référentiel | Contrôle / Exigence |
|---|---|
| OWASP Top 10 | **A02 — Cryptographic Failures** |
| CWE | **CWE-312** — Cleartext Storage of Sensitive Information |
| ISO 27001:2022 | **A.8.10** — Suppression de l'information |
| ISO 27001:2022 | **A.8.28** — Secure coding |
| DORA | Art. 9 — Protection des systèmes d'information |

### Questions d'audit associées

* Les secrets (mots de passe, tokens, clés API) sont-ils exclus du code source versionné ?
* Un processus de revue de code vérifie-t-il l'absence de données sensibles avant déploiement ?
* Les outils SAST (Static Application Security Testing) sont-ils intégrés dans la pipeline CI/CD ?

---

## 💉 HTML Injection

### Définition

L'injection HTML survient quand une application web affiche directement l'input utilisateur dans la page sans le filtrer. Le navigateur interprète alors le contenu injecté comme du HTML légitime.

### Mécanisme

```
Utilisateur saisit → Application insère dans la page → Navigateur interprète
```

Si un champ affiche le prénom de l'utilisateur :

```javascript
// Code vulnérable
document.getElementById("output").innerHTML = "Bonjour, " + userInput + " !";
```

Un utilisateur malveillant peut saisir :

```html
<a href="http://hacker.com">Cliquez ici pour gagner un iPhone</a>
```

La page affichera alors un vrai lien cliquable au lieu du texte.

### Payload utilisé dans la room

```html
<a href="http://hacker.com">click here</a>
```

### Différence `innerHTML` vs `innerText`

```javascript
// ❌ Vulnérable — interprète les balises HTML
element.innerHTML = userInput;

// ✅ Sécurisé — traite tout comme du texte brut
element.innerText = userInput;
```

### Escalade vers XSS

Si l'application n'est pas non plus protégée contre JavaScript :

```html
<script>alert('XSS')</script>
<img src=x onerror="window.location='http://hacker.com'">
<svg onload="document.cookie">
```

L'injection HTML non contrôlée est une porte d'entrée directe vers le Cross-Site Scripting (XSS), qui permet le vol de cookies de session, l'impersonation d'utilisateurs et la compromission complète de la session.

### Impact

* Phishing ciblé via redirection invisible
* Défacement de pages accessibles aux autres utilisateurs
* Vol de session par injection de JavaScript (escalade XSS)
* Perte de confiance et atteinte à la réputation

### Cadre réglementaire et normatif

| Référentiel | Contrôle / Exigence |
|---|---|
| OWASP Top 10 | **A03 — Injection** |
| CWE | **CWE-79** — Cross-site Scripting |
| CWE | **CWE-80** — Improper Neutralization of HTML |
| ISO 27001:2022 | **A.8.28** — Secure coding |
| NIS2 | Art. 21 — Mesures de gestion des risques |
| DORA | Art. 9 — Protection des actifs informationnels |

### Questions d'audit associées

* L'application encode-t-elle systématiquement les sorties avant de les afficher dans le navigateur ?
* Les tests de sécurité applicative (pentest, DAST) couvrent-ils les vecteurs d'injection côté client ?
* Des Content Security Policy (CSP) sont-elles mises en place pour limiter l'exécution de scripts non autorisés ?

---

## 📊 Tableau récapitulatif des vulnérabilités

| Vulnérabilité | Cause racine | Vecteur | Impact maximal | Remédiation principale |
|---|---|---|---|---|
| Sensitive Data Exposure | Secrets en clair dans le code source client | `Ctrl+U` sur n'importe quelle page | Compromission de comptes / accès admin | Ne jamais inclure de secrets côté client |
| HTML Injection | Absence de sanitisation de l'input utilisateur | Champ de formulaire | Phishing, XSS, vol de session | Encoder les sorties, utiliser `innerText` |

---

## 🔗 Liens utiles

* [OWASP Top 10](https://owasp.org/www-project-top-ten/)
* [CWE-312 — Cleartext Storage](https://cwe.mitre.org/data/definitions/312.html)
* [CWE-79 — Cross-site Scripting](https://cwe.mitre.org/data/definitions/79.html)
* [OWASP — HTML Injection](https://owasp.org/www-community/attacks/HTML_Injection)
* [ISO 27001:2022 — A.8.28 Secure coding](https://www.iso.org/standard/27001)
