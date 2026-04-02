<html><head></head><body><h1>🖥️ Computer Types — Wiki</h1>
<p><strong>Plateforme</strong> : TryHackMe | <strong>Module</strong> : Computer Fundamentals<br>
<strong>Difficulté</strong> : Débutant | <strong>Statut</strong> : 🔄 En cours</p>
<hr>
<h2>🗺️ Vue d'ensemble</h2>
<p>Les ordinateurs ne se limitent pas aux machines sur lesquelles on tape. Ils se cachent dans nos poches, nos portes automatiques, nos machines à café. Cette room explore la diversité des types d'ordinateurs, leurs usages, leurs différences fondamentales, et les enjeux de sécurité propres à chaque catégorie.</p>
<hr>
<h2>🖥️ Les ordinateurs traditionnels</h2>
<h3>Laptop (Ordinateur portable)</h3>
<p>Conçu pour la mobilité. Fonctionne sur batterie et doit rester performant dans un boîtier compact. Cette contrainte implique un compromis : les tâches lourdes et prolongées génèrent de la chaleur que le système a du mal à dissiper, entraînant une réduction automatique des performances (thermal throttling).</p>
<p><strong>Usage typique</strong> : emails, documents, navigation, travail nomade.</p>
<hr>
<h3>Desktop (Ordinateur de bureau)</h3>
<p>Fixe, alimenté sur secteur, meilleure ventilation. Conçu pour la consistance plutôt que la mobilité. Les mêmes tâches lourdes s'exécutent de façon plus stable et durable que sur un laptop.</p>
<p><strong>Usage typique</strong> : usage quotidien à poste fixe, jeux, bureautique intensive.</p>
<hr>
<h3>Workstation (Station de travail)</h3>
<p>Ressemble physiquement à un desktop mais construit selon des standards différents. Priorité donnée à la précision et la fiabilité pour les calculs longs et complexes. Utilise des composants spécialisés (CPU Xeon, RAM ECC, GPU professionnel) pour minimiser les erreurs.</p>
<p><strong>Usage typique</strong> : simulations scientifiques, modélisation 3D, ingénierie, analyse de données.</p>
<blockquote>
<p><strong>Point GRC</strong> : les workstations traitent souvent des données sensibles à haute valeur (propriété intellectuelle, données de recherche, modèles financiers). Elles sont des cibles privilégiées et nécessitent des contrôles d'accès stricts et un chiffrement des données locales.</p>
</blockquote>
<hr>
<h3>Serveur (Server)</h3>
<p>Pas d'écran, pas de clavier. Fonctionne en continu et répond simultanément aux requêtes de nombreux utilisateurs. Les utilisateurs n'interagissent jamais directement avec eux — les serveurs alimentent les outils et services utilisés au quotidien.</p>
<p><strong>Usage typique</strong> : hébergement web, bases de données, messagerie, authentification, stockage partagé.</p>
<blockquote>
<p><strong>Point GRC</strong> : les serveurs sont la cible principale des attaques. Ils concentrent données, services et accès. Le hardening (durcissement), le patching régulier, la gestion des accès privilégiés (PAM) et la supervision sont des contrôles essentiels. ISO 27001 A.8.8 — gestion des vulnérabilités techniques.</p>
</blockquote>
<hr>
<h3>Tableau comparatif</h3>

Type | Portable | Écran | Alimentation | Usage principal
-- | -- | -- | -- | --
Laptop | ✅ | ✅ | Batterie | Mobilité, usage quotidien
Desktop | ❌ | ✅ | Secteur | Poste fixe, performance durable
Workstation | ❌ | ✅ | Secteur | Calcul professionnel, précision
Serveur | ❌ | ❌ | Secteur (redondant) | Services multi-utilisateurs


<hr>
<h2>⚠️ Focus IoT — Une surface d'attaque négligée</h2>
<p>Les appareils IoT représentent l'un des angles morts les plus fréquents en sécurité des organisations :</p>
<ul>
<li><strong>Credentials par défaut</strong> : beaucoup d'appareils sont déployés sans changement du mot de passe d'usine</li>
<li><strong>Firmware rarement mis à jour</strong> : les cycles de correctifs sont inexistants sur beaucoup d'appareils grand public</li>
<li><strong>Segmentation absente</strong> : les appareils IoT partagent souvent le même réseau que les postes de travail</li>
<li><strong>Inventaire incomplet</strong> : les équipes sécurité ignorent souvent combien d'appareils IoT sont connectés</li>
</ul>
<p>Le botnet Mirai (2016) a compromis des centaines de milliers de caméras et routeurs IoT via leurs credentials par défaut pour lancer l'une des plus grandes attaques DDoS de l'histoire.</p>
<blockquote>
<p><strong>Point GRC</strong> : toute organisation doit inclure les appareils IoT dans son inventaire des actifs (ISO 27001 A.8.1) et les segmenter sur un VLAN dédié, isolé du réseau principal.</p>
</blockquote>
<hr>
<h2>📋 Questions d'audit</h2>
<ul>
<li>L'inventaire des actifs inclut-il les appareils IoT et les systèmes embarqués présents dans les locaux ?</li>
<li>Les appareils IoT sont-ils segmentés sur un réseau dédié, isolé du réseau bureautique ?</li>
<li>Les credentials par défaut de tous les appareils connectés ont-ils été modifiés ?</li>
<li>Une politique de gestion des appareils mobiles (MDM) est-elle en place et appliquée ?</li>
<li>Le chiffrement des disques est-il activé sur l'ensemble des laptops et workstations ?</li>
<li>Les serveurs font-ils l'objet d'un processus de hardening documenté avant mise en production ?</li>
</ul>
<hr>
<h2>🔗 Liens utiles</h2>
<ul>
<li><a href="https://www.ssi.gouv.fr/guide/recommandations-relatives-a-la-securite-des-systemes-dinformation-en-sante/">ANSSI — Sécurité des objets connectés</a></li>
<li><a href="https://owasp.org/www-project-internet-of-things/">OWASP IoT Top 10</a></li>
<li><a href="https://www.nist.gov/programs-projects/nist-cybersecurity-iot-program">NIST — IoT Cybersecurity</a></li>
<li><a href="https://www.iso.org/standard/27001">ISO 27001:2022 — A.8.1 Inventaire des actifs</a></li>
<li><a href="https://www.cisa.gov/news-events/alerts/2016/10/21/mirai-botnet-attacks">Mirai Botnet — Analyse CISA</a></li>
</ul></body></html># 🖥️ Computer Types — Wiki

**Plateforme** : TryHackMe | **Module** : Computer Fundamentals  
**Difficulté** : Débutant | **Statut** : 🔄 En cours

---

## 🗺️ Vue d'ensemble

Les ordinateurs ne se limitent pas aux machines sur lesquelles on tape. Ils se cachent dans nos poches, nos portes automatiques, nos machines à café. Cette room explore la diversité des types d'ordinateurs, leurs usages, leurs différences fondamentales, et les enjeux de sécurité propres à chaque catégorie.

---

## 🖥️ Les ordinateurs traditionnels

### Laptop (Ordinateur portable)

Conçu pour la mobilité. Fonctionne sur batterie et doit rester performant dans un boîtier compact. Cette contrainte implique un compromis : les tâches lourdes et prolongées génèrent de la chaleur que le système a du mal à dissiper, entraînant une réduction automatique des performances (thermal throttling).

**Usage typique** : emails, documents, navigation, travail nomade.

---

### Desktop (Ordinateur de bureau)

Fixe, alimenté sur secteur, meilleure ventilation. Conçu pour la consistance plutôt que la mobilité. Les mêmes tâches lourdes s'exécutent de façon plus stable et durable que sur un laptop.

**Usage typique** : usage quotidien à poste fixe, jeux, bureautique intensive.

---

### Workstation (Station de travail)

Ressemble physiquement à un desktop mais construit selon des standards différents. Priorité donnée à la précision et la fiabilité pour les calculs longs et complexes. Utilise des composants spécialisés (CPU Xeon, RAM ECC, GPU professionnel) pour minimiser les erreurs.

**Usage typique** : simulations scientifiques, modélisation 3D, ingénierie, analyse de données.

> **Point GRC** : les workstations traitent souvent des données sensibles à haute valeur (propriété intellectuelle, données de recherche, modèles financiers). Elles sont des cibles privilégiées et nécessitent des contrôles d'accès stricts et un chiffrement des données locales.

---

### Serveur (Server)

Pas d'écran, pas de clavier. Fonctionne en continu et répond simultanément aux requêtes de nombreux utilisateurs. Les utilisateurs n'interagissent jamais directement avec eux — les serveurs alimentent les outils et services utilisés au quotidien.

**Usage typique** : hébergement web, bases de données, messagerie, authentification, stockage partagé.

> **Point GRC** : les serveurs sont la cible principale des attaques. Ils concentrent données, services et accès. Le hardening (durcissement), le patching régulier, la gestion des accès privilégiés (PAM) et la supervision sont des contrôles essentiels. ISO 27001 A.8.8 — gestion des vulnérabilités techniques.

---

### Tableau comparatif

| Type | Portable | Écran | Alimentation | Usage principal |
|---|---|---|---|---|
| Laptop | ✅ | ✅ | Batterie | Mobilité, usage quotidien |
| Desktop | ❌ | ✅ | Secteur | Poste fixe, performance durable |
| Workstation | ❌ | ✅ | Secteur | Calcul professionnel, précision |
| Serveur | ❌ | ❌ | Secteur (redondant) | Services multi-utilisateurs |

---

## 📱 Les ordinateurs cachés

### Smartphone

Ordinateur de poche optimisé pour l'autonomie et la connectivité. Le smartphone le plus puissant que possède la majorité des gens, avec un processeur, de la RAM, du stockage, un réseau et des capteurs intégrés.

> **Point GRC** : les smartphones accèdent aux mails professionnels, aux applications métier et aux données d'entreprise. La gestion des appareils mobiles (MDM) est une exigence de sécurité dans tout environnement professionnel. ISO 27001 A.6.7 — travail à distance.

---

### Tablette

Ordinateur tactile avec un écran plus grand que le smartphone. Interface conçue pour le tactile en priorité. Moins de puissance qu'un laptop, plus de portabilité.

**Usage typique** : consommation de contenu, dessins numériques, présentations.

---

### Appareil IoT (Internet of Things)

Appareil connecté à un réseau, conçu pour une fonction unique et précise. Collecte des données ou reçoit des commandes via le réseau.

**Exemples** : thermostat connecté, sonnette intelligente, tracker de fitness, ampoule connectée.

---

### Ordinateur embarqué (Embedded Computer)

Ordinateur intégré physiquement dans un autre appareil. Peut ne pas être connecté à un réseau. Exécute sa fonction de façon autonome, souvent pendant des années sans qu'on sache qu'il existe.

**Exemples** : contrôleur de machine à café, capteur de porte automatique, puce de gradateur de lampe.

---

### IoT vs Embarqué — La distinction clé

Les deux peuvent être petits et mono-fonction. La différence est la **connectivité réseau**.

| Critère | IoT | Embarqué |
|---|---|---|
| Connexion réseau | ✅ Oui — envoie / reçoit des données | Pas nécessairement |
| Interface utilisateur | Souvent via app ou dashboard | Généralement aucune |
| Mise à jour | Possible à distance | Rarement, voire jamais |
| Visibilité | Géré activement | Invisible, autonome |
| Exemples | Thermostat Nest, Ring doorbell | Capteur de porte, minuterie micro-ondes |
| Durée sans interaction | Régulièrement maintenu | Peut fonctionner des années sans intervention |

**Exemple concret** : les portes automatiques de Nova Labs. Un minuscule ordinateur embarqué dans le cadre de porte détecte le mouvement et commande le moteur d'ouverture. Invisible, fiable, sans réseau, sans interface. C'est l'essence de l'informatique embarquée.

---

## 🛡️ Enjeux de sécurité par type

| Type | Vecteur d'attaque principal | Contrôle recommandé | Référentiel |
|---|---|---|---|
| Laptop | Vol physique, accès non autorisé | Chiffrement disque, remote wipe, verrouillage écran | ISO 27001 A.8.24 / A.7.9 |
| Desktop | Accès physique local, malware | Contrôle d'accès physique, EDR, patching | ISO 27001 A.7.1 / A.8.8 |
| Workstation | Vol de données sensibles, accès privilégié | Chiffrement, accès à moindre privilège, DLP | ISO 27001 A.8.24 / A.5.15 |
| Serveur | Exploitation réseau, credential stuffing | Hardening, PAM, supervision, patching | ISO 27001 A.8.8 / A.8.20 |
| Smartphone | Perte/vol, applications malveillantes | MDM, chiffrement, MFA | ISO 27001 A.6.7 / A.8.1 |
| IoT | Credentials par défaut, firmware obsolète | Segmentation réseau, changement de credentials, inventaire | ISO 27001 A.8.8 / A.8.20 |
| Embarqué | Accès physique, absence de mises à jour | Contrôle d'accès physique, inventaire des assets | ISO 27001 A.7.1 / A.8.8 |

---

## ⚠️ Focus IoT — Une surface d'attaque négligée

Les appareils IoT représentent l'un des angles morts les plus fréquents en sécurité des organisations :

* **Credentials par défaut** : beaucoup d'appareils sont déployés sans changement du mot de passe d'usine
* **Firmware rarement mis à jour** : les cycles de correctifs sont inexistants sur beaucoup d'appareils grand public
* **Segmentation absente** : les appareils IoT partagent souvent le même réseau que les postes de travail
* **Inventaire incomplet** : les équipes sécurité ignorent souvent combien d'appareils IoT sont connectés

Le botnet Mirai (2016) a compromis des centaines de milliers de caméras et routeurs IoT via leurs credentials par défaut pour lancer l'une des plus grandes attaques DDoS de l'histoire.

> **Point GRC** : toute organisation doit inclure les appareils IoT dans son inventaire des actifs (ISO 27001 A.8.1) et les segmenter sur un VLAN dédié, isolé du réseau principal.

---

## 📋 Questions d'audit

* L'inventaire des actifs inclut-il les appareils IoT et les systèmes embarqués présents dans les locaux ?
* Les appareils IoT sont-ils segmentés sur un réseau dédié, isolé du réseau bureautique ?
* Les credentials par défaut de tous les appareils connectés ont-ils été modifiés ?
* Une politique de gestion des appareils mobiles (MDM) est-elle en place et appliquée ?
* Le chiffrement des disques est-il activé sur l'ensemble des laptops et workstations ?
* Les serveurs font-ils l'objet d'un processus de hardening documenté avant mise en production ?

---

## 🔗 Liens utiles

* [[ANSSI — Sécurité des objets connectés](https://www.ssi.gouv.fr/guide/recommandations-relatives-a-la-securite-des-systemes-dinformation-en-sante/)](https://www.ssi.gouv.fr/guide/recommandations-relatives-a-la-securite-des-systemes-dinformation-en-sante/)
* [[OWASP IoT Top 10](https://owasp.org/www-project-internet-of-things/)](https://owasp.org/www-project-internet-of-things/)
* [[NIST — IoT Cybersecurity](https://www.nist.gov/programs-projects/nist-cybersecurity-iot-program)](https://www.nist.gov/programs-projects/nist-cybersecurity-iot-program)
* [[ISO 27001:2022 — A.8.1 Inventaire des actifs](https://www.iso.org/standard/27001)](https://www.iso.org/standard/27001)
* [[Mirai Botnet — Analyse CISA](https://www.cisa.gov/news-events/alerts/2016/10/21/mirai-botnet-attacks)](https://www.cisa.gov/news-events/alerts/2016/10/21/mirai-botnet-attacks)