<html><head></head><body><h1>🪟 Windows CLI Basics — Wiki</h1>
<p><strong>Plateforme</strong> : TryHackMe | <strong>Module</strong> : Operating Systems Basics<br>
<hr>
<h2>🗺️ Vue d'ensemble</h2>
<p>Le Command Prompt (CMD) est l'interface en ligne de commande native de Windows. Moins connue que l'interface graphique, elle est indispensable en cybersécurité : plus rapide, plus précise, scriptable, et accessible même quand la GUI est inaccessible ou compromise. Cette room couvre la navigation, la recherche de fichiers et la collecte d'informations système sur Windows.</p>
<hr>
<h2>🖥️ Qu'est-ce que le Command Prompt ?</h2>
<p>CMD est une interface texte pour interagir avec le système Windows. On tape des commandes au lieu de cliquer sur des menus. C'est l'équivalent Windows du terminal Linux.</p>
<p><strong>Pourquoi les professionnels cyber utilisent CMD :</strong></p>
<ul>
<li>Tout n'est pas visible dans l'interface graphique</li>
<li>Les fichiers peuvent être cachés ou enfouis profondément dans l'arborescence</li>
<li>Les analystes ont besoin de réponses rapides sans naviguer dans des menus</li>
<li>Les outils CLI sont plus rapides, plus précis, et automatisables via scripts</li>
</ul>
<hr>
<h2>📁 Navigation dans le système de fichiers</h2>
<h3><code>cd</code> — Répertoire courant / changer de répertoire</h3>
<pre><code class="language-cmd">C:\Users\Administrator&gt; cd
C:\Users\Administrator
</code></pre>
<p>Utilisé seul, <code>cd</code> affiche le répertoire courant (équivalent de <code>pwd</code> sous Linux).</p>
<pre><code class="language-cmd">cd Documents          # entrer dans Documents
cd ..                 # remonter d'un niveau
cd C:\Windows\System32  # aller à un chemin absolu
</code></pre>
<hr>
<h3><code>dir</code> — Lister le contenu d'un répertoire</h3>
<pre><code class="language-cmd">C:\Users\Administrator&gt; dir
</code></pre>
<p>Affiche les fichiers et dossiers visibles par défaut.</p>
<p><strong>Avec les fichiers cachés :</strong></p>
<pre><code class="language-cmd">C:\Users\Administrator&gt; dir /a
</code></pre>
<p><code>/a</code> affiche tous les éléments y compris ceux marqués comme cachés par Windows. Caché ne signifie pas secret — Windows les masque simplement par défaut.</p>
<blockquote>
<p><strong>Point GRC / Forensics</strong> : les malwares et les mécanismes de persistance se cachent souvent dans des dossiers ou fichiers marqués comme "hidden". <code>dir /a</code> est systématiquement utilisé lors d'une investigation pour les révéler. Équivalent de <code>ls -al</code> sous Linux.</p>
</blockquote>
<hr>
<h3><code>dir /s &lt;fichier&gt;</code> — Rechercher un fichier récursivement</h3>
<pre><code class="language-cmd">C:\Users\Administrator&gt; dir /s task_brief.txt
</code></pre>
<p><code>/s</code> recherche dans tous les sous-répertoires à partir du répertoire courant. Retourne le chemin complet si le fichier existe. C'est l'équivalent Windows de <code>find ~ -name fichier.txt</code>.</p>
<hr>
<h3><code>type &lt;fichier&gt;</code> — Lire le contenu d'un fichier</h3>
<pre><code class="language-cmd">C:\Users\Administrator&gt; type task_brief.txt
</code></pre>
<p>Affiche le contenu du fichier directement dans le terminal. Équivalent de <code>cat</code> sous Linux.</p>
<hr>
<h3>Flux de travail type pour trouver un fichier inconnu</h3>
<pre><code>1. cd                            → confirmer l'emplacement courant
2. dir                           → voir le contenu visible
3. dir /a                        → révéler les éléments cachés
4. dir /s nom_du_fichier.txt     → localiser le fichier
5. cd &lt;chemin trouvé&gt;            → naviguer jusqu'au fichier
6. dir                           → confirmer la présence du fichier
7. type nom_du_fichier.txt       → lire le contenu
</code></pre>
<hr>
<h2>🔍 Collecte d'informations système</h2>
<h3><code>whoami</code> — Utilisateur connecté</h3>
<pre><code class="language-cmd">C:\Users\Administrator&gt; whoami
desktop-xyz\administrator
</code></pre>
<p>Retourne <code>hostname\username</code>. Format important : on voit à la fois la machine et l'utilisateur. Différents utilisateurs ont différentes permissions — savoir avec quel compte on opère est fondamental.</p>
<blockquote>
<p><strong>Point cyber</strong> : <code>whoami</code> est la première commande qu'un attaquant tape après avoir obtenu un accès. En réponse à incident, c'est aussi la première chose à vérifier sur un processus suspect ou une session ouverte. Un <code>whoami</code> retournant <code>nt authority\system</code> indique des droits maximaux sur le système.</p>
</blockquote>
<hr>
<h3><code>hostname</code> — Nom de la machine</h3>
<pre><code class="language-cmd">C:\Users\Administrator&gt; hostname
DESKTOP-ABC123
</code></pre>
<p>Dans une organisation, le nom de la machine permet de l'identifier sur le réseau et dans les logs. Utile pour corréler des événements lors d'une investigation.</p>
<hr>
<h3><code>systeminfo</code> — Informations système complètes</h3>
<pre><code class="language-cmd">C:\Users\Administrator&gt; systeminfo
</code></pre>
<p>Champs clés à analyser :</p>

Champ | Information
-- | --
OS Name | Version de Windows (ex : Windows Server 2019)
OS Version | Numéro de build
System Type | Architecture (x64-based PC)
Total Physical Memory | RAM installée
Network Card(s) | Interfaces réseau
Hotfix(s) | Correctifs installés


<hr>
<h2>⚠️ Focus : triage initial sur une machine Windows suspecte</h2>
<p>Lors d'un incident ou d'une investigation, les premières commandes CMD à lancer dans l'ordre :</p>
<pre><code class="language-cmd">whoami              → qui suis-je et avec quels droits ?
hostname            → quelle machine est-ce ?
systeminfo          → quelle version Windows, quels patches ?
ipconfig            → comment est-elle connectée au réseau ?
dir /a C:\Users\    → y a-t-il des fichiers cachés dans les profils ?
</code></pre>
<p>Cette séquence donne une photographie rapide de l'environnement avant d'approfondir l'investigation.</p>
<hr>
<h2>📋 Questions d'audit</h2>
<ul>
<li>Les comptes administrateurs locaux sont-ils inventoriés et leurs usages justifiés ?</li>
<li><code>systeminfo</code> révèle-t-il des hotfixes manquants sur des CVE critiques ?</li>
<li>Les fichiers cachés dans les répertoires utilisateurs font-ils l'objet d'un scan de sécurité ?</li>
<li>L'accès CMD est-il restreint sur les postes utilisateurs standards ?</li>
<li>Les commandes CLI exécutées sur les systèmes sensibles sont-elles journalisées (audit PowerShell/CMD) ?</li>
</ul>
<hr>
<h2>🔗 Liens utiles</h2>
<ul>
<li><a href="https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands">Microsoft — Command Prompt reference</a></li>
<li><a href="https://lolbas-project.github.io/">LOLBAS — Windows binaries exploitables</a></li>
<li><a href="https://www.cisecurity.org/benchmark/microsoft_windows_server">CIS Benchmark Windows</a></li>
<li><a href="https://www.ssi.gouv.fr/">ANSSI — Sécurité Windows</a></li>
</ul></body></html># 🪟 Windows CLI Basics — Wiki

**Plateforme** : TryHackMe | **Module** : Operating Systems Basics  
**Difficulté** : Débutant | **Statut** : ✅ Complété

---

## 🗺️ Vue d'ensemble

Le Command Prompt (CMD) est l'interface en ligne de commande native de Windows. Moins connue que l'interface graphique, elle est indispensable en cybersécurité : plus rapide, plus précise, scriptable, et accessible même quand la GUI est inaccessible ou compromise. Cette room couvre la navigation, la recherche de fichiers et la collecte d'informations système sur Windows.

---

## 🖥️ Qu'est-ce que le Command Prompt ?

CMD est une interface texte pour interagir avec le système Windows. On tape des commandes au lieu de cliquer sur des menus. C'est l'équivalent Windows du terminal Linux.

**Pourquoi les professionnels cyber utilisent CMD :**

* Tout n'est pas visible dans l'interface graphique
* Les fichiers peuvent être cachés ou enfouis profondément dans l'arborescence
* Les analystes ont besoin de réponses rapides sans naviguer dans des menus
* Les outils CLI sont plus rapides, plus précis, et automatisables via scripts

---

## 📁 Navigation dans le système de fichiers

### `cd` — Répertoire courant / changer de répertoire

```cmd
C:\Users\Administrator> cd
C:\Users\Administrator
```

Utilisé seul, `cd` affiche le répertoire courant (équivalent de `pwd` sous Linux).

```cmd
cd Documents          # entrer dans Documents
cd ..                 # remonter d'un niveau
cd C:\Windows\System32  # aller à un chemin absolu
```

---

### `dir` — Lister le contenu d'un répertoire

```cmd
C:\Users\Administrator> dir
```

Affiche les fichiers et dossiers visibles par défaut.

**Avec les fichiers cachés :**

```cmd
C:\Users\Administrator> dir /a
```

`/a` affiche tous les éléments y compris ceux marqués comme cachés par Windows. Caché ne signifie pas secret — Windows les masque simplement par défaut.

> **Point GRC / Forensics** : les malwares et les mécanismes de persistance se cachent souvent dans des dossiers ou fichiers marqués comme "hidden". `dir /a` est systématiquement utilisé lors d'une investigation pour les révéler. Équivalent de `ls -al` sous Linux.

---

### `dir /s <fichier>` — Rechercher un fichier récursivement

```cmd
C:\Users\Administrator> dir /s task_brief.txt
```

`/s` recherche dans tous les sous-répertoires à partir du répertoire courant. Retourne le chemin complet si le fichier existe. C'est l'équivalent Windows de `find ~ -name fichier.txt`.

---

### `type <fichier>` — Lire le contenu d'un fichier

```cmd
C:\Users\Administrator> type task_brief.txt
```

Affiche le contenu du fichier directement dans le terminal. Équivalent de `cat` sous Linux.

---

### Flux de travail type pour trouver un fichier inconnu

```
1. cd                            → confirmer l'emplacement courant
2. dir                           → voir le contenu visible
3. dir /a                        → révéler les éléments cachés
4. dir /s nom_du_fichier.txt     → localiser le fichier
5. cd <chemin trouvé>            → naviguer jusqu'au fichier
6. dir                           → confirmer la présence du fichier
7. type nom_du_fichier.txt       → lire le contenu
```

---

## 🔍 Collecte d'informations système

### `whoami` — Utilisateur connecté

```cmd
C:\Users\Administrator> whoami
desktop-xyz\administrator
```

Retourne `hostname\username`. Format important : on voit à la fois la machine et l'utilisateur. Différents utilisateurs ont différentes permissions — savoir avec quel compte on opère est fondamental.

> **Point cyber** : `whoami` est la première commande qu'un attaquant tape après avoir obtenu un accès. En réponse à incident, c'est aussi la première chose à vérifier sur un processus suspect ou une session ouverte. Un `whoami` retournant `nt authority\system` indique des droits maximaux sur le système.

---

### `hostname` — Nom de la machine

```cmd
C:\Users\Administrator> hostname
DESKTOP-ABC123
```

Dans une organisation, le nom de la machine permet de l'identifier sur le réseau et dans les logs. Utile pour corréler des événements lors d'une investigation.

---

### `systeminfo` — Informations système complètes

```cmd
C:\Users\Administrator> systeminfo
```

Champs clés à analyser :

| Champ | Information |
|---|---|
| OS Name | Version de Windows (ex : Windows Server 2019) |
| OS Version | Numéro de build |
| System Type | Architecture (x64-based PC) |
| Total Physical Memory | RAM installée |
| Network Card(s) | Interfaces réseau |
| Hotfix(s) | Correctifs installés |

> **Point GRC** : `systeminfo` est une commande de baseline. La version de Windows et les hotfixes installés permettent d'identifier immédiatement les vulnérabilités connues non patchées. En audit, comparer la liste des hotfixes avec les CVE critiques récents est une vérification standard. Équivalent de `uname -a` + `cat /etc/os-release` sous Linux.

---

### `ipconfig` — Configuration réseau

```cmd
C:\Users\Administrator> ipconfig
```

Champs clés :

| Champ | Information |
|---|---|
| IPv4 Address | Adresse IP de la machine sur le réseau local |
| Default Gateway | IP du routeur — point d'entrée/sortie du trafic réseau |
| Subnet Mask | Définit la plage réseau |

> **Point GRC** : `ipconfig` permet de comprendre le positionnement réseau d'une machine. En investigation, connaître l'IP et la passerelle permet de corréler avec les logs réseau et d'identifier les connexions anormales.

---

## 📊 Comparatif CMD vs Linux CLI

| Action | Linux | Windows CMD |
|---|---|---|
| Afficher le répertoire courant | `pwd` | `cd` |
| Lister le contenu | `ls` | `dir` |
| Lister avec fichiers cachés | `ls -al` | `dir /a` |
| Changer de répertoire | `cd <dir>` | `cd <dir>` |
| Remonter d'un niveau | `cd ..` | `cd ..` |
| Rechercher un fichier | `find ~ -name fichier` | `dir /s fichier` |
| Lire un fichier | `cat fichier` | `type fichier` |
| Utilisateur courant | `whoami` | `whoami` |
| Infos système | `uname -a` | `systeminfo` |
| Infos réseau | `ip a` / `ifconfig` | `ipconfig` |
| Nom de la machine | `hostname` | `hostname` |

---

## 📋 Tableau de référence des commandes

| Commande | Fonction | Équivalent Linux |
|---|---|---|
| `cd` | Afficher ou changer le répertoire courant | `pwd` / `cd` |
| `dir` | Lister le contenu du répertoire | `ls` |
| `dir /a` | Lister avec les fichiers cachés | `ls -al` |
| `dir /s <fichier>` | Rechercher un fichier récursivement | `find ~ -name` |
| `type <fichier>` | Lire le contenu d'un fichier | `cat` |
| `whoami` | Utilisateur connecté | `whoami` |
| `hostname` | Nom de la machine | `hostname` |
| `systeminfo` | Informations système complètes | `uname -a` + `os-release` |
| `ipconfig` | Configuration réseau | `ip a` / `ifconfig` |

---

## 🛡️ Usages sécurité des commandes de base

| Commande | Cas d'usage cybersécurité |
|---|---|
| `dir /a` | Révéler les fichiers et dossiers cachés (malwares, persistence) |
| `dir /s` | Localiser des payloads ou fichiers suspects par nom |
| `type` | Lire des scripts suspects, fichiers de config, notes déposées |
| `whoami` | Vérifier le niveau de privilèges — administrator vs utilisateur standard |
| `systeminfo` | Identifier la version OS → rechercher les CVE non patchés |
| `ipconfig` | Cartographier le positionnement réseau, identifier les interfaces |
| `hostname` | Corréler le nom de machine avec les logs lors d'une investigation |

---

## ⚠️ Focus : triage initial sur une machine Windows suspecte

Lors d'un incident ou d'une investigation, les premières commandes CMD à lancer dans l'ordre :

```cmd
whoami              → qui suis-je et avec quels droits ?
hostname            → quelle machine est-ce ?
systeminfo          → quelle version Windows, quels patches ?
ipconfig            → comment est-elle connectée au réseau ?
dir /a C:\Users\    → y a-t-il des fichiers cachés dans les profils ?
```

Cette séquence donne une photographie rapide de l'environnement avant d'approfondir l'investigation.

---

## 📋 Questions d'audit

* Les comptes administrateurs locaux sont-ils inventoriés et leurs usages justifiés ?
* `systeminfo` révèle-t-il des hotfixes manquants sur des CVE critiques ?
* Les fichiers cachés dans les répertoires utilisateurs font-ils l'objet d'un scan de sécurité ?
* L'accès CMD est-il restreint sur les postes utilisateurs standards ?
* Les commandes CLI exécutées sur les systèmes sensibles sont-elles journalisées (audit PowerShell/CMD) ?

---

## 🔗 Liens utiles

* [[Microsoft — Command Prompt reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
* [[LOLBAS — Windows binaries exploitables](https://lolbas-project.github.io/)](https://lolbas-project.github.io)
* [[CIS Benchmark Windows](https://www.cisecurity.org/benchmark/microsoft_windows_server)](https://www.cisecurity.org/benchmark/microsoft_windows_server)
* [[ANSSI — Sécurité Windows](https://www.ssi.gouv.fr/)](https://www.ssi.gouv.fr)