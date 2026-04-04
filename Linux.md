<html><head></head><body><h1>🐧 Linux CLI Basics — Wiki</h1>
<p><strong>Plateforme</strong> : TryHackMe | <strong>Module</strong> : Operating Systems Basics<br>
<strong>Difficulté</strong> : Débutant | <strong>Statut</strong> : ✅ Complété</p>
<hr>
<h2>🗺️ Vue d'ensemble</h2>
<p>Linux est omniprésent en cybersécurité : serveurs, outils offensifs et défensifs, cloud, IoT. Maîtriser le CLI Linux est une compétence non négociable pour tout professionnel de la sécurité, qu'il soit en GRC, SOC, pentest ou analyse forensique. Cette room couvre les commandes fondamentales de navigation, de recherche de fichiers et d'inspection système.</p>
<hr>
<h2>🖥️ Le terminal Linux</h2>
<h3>Définition</h3>
<p>Le terminal est l'interface texte permettant de contrôler un système Linux. Au lieu d'interagir avec des icônes et des fenêtres, on tape des commandes qui disent exactement à la machine ce qu'elle doit faire.</p>
<h3>Pourquoi les professionnels cyber utilisent le CLI</h3>
<ul>
<li><strong>Vitesse</strong> : bien plus rapide que naviguer dans une GUI pour des tâches répétitives</li>
<li><strong>Contrôle</strong> : accès à des fonctionnalités inaccessibles via GUI</li>
<li><strong>Outils</strong> : la majorité des outils de cybersécurité (nmap, grep, tcpdump, etc.) fonctionnent uniquement en CLI</li>
<li><strong>Automatisation</strong> : les commandes peuvent être combinées et scriptées</li>
</ul>
<hr>
<h2>📁 Navigation dans le système de fichiers</h2>
<h3><code>pwd</code> — Afficher le répertoire courant</h3>
<pre><code class="language-bash">ubuntu@tryhackme:~$ pwd
/home/ubuntu
</code></pre>
<p>"Print Working Directory" — répond à la question "où suis-je ?"</p>
<hr>
<h3><code>ls</code> — Lister le contenu d'un répertoire</h3>
<pre><code class="language-bash">ubuntu@tryhackme:~$ ls
Desktop  Documents  Downloads  Music  Pictures  Public  Videos  logs  projects
</code></pre>
<p>Avec les détails (permissions, propriétaire, taille, date) :</p>
<pre><code class="language-bash">ubuntu@tryhackme:~$ ls -l
drwxr-xr-x 2 ubuntu ubuntu 4096 Feb 27  2022 Desktop
</code></pre>
<p>Avec les fichiers cachés :</p>
<pre><code class="language-bash">ubuntu@tryhackme:~$ ls -al
-rw-------  1 ubuntu ubuntu  439 Feb 10 06:47 .Xauthority
</code></pre>
<p><strong>Fichiers cachés Linux</strong> : tout fichier ou répertoire dont le nom commence par <code>.</code> est caché par défaut. Ils ne s'affichent qu'avec <code>-a</code>.</p>
<blockquote>
<p><strong>Point GRC / Forensics</strong> : les malwares et les attaquants utilisent souvent des fichiers cachés (<code>.malware</code>, <code>.backdoor</code>) pour dissimuler leurs outils. <code>ls -al</code> est systématiquement utilisé lors d'une investigation pour les révéler.</p>
</blockquote>
<hr>
<h3><code>cd</code> — Se déplacer dans l'arborescence</h3>
<pre><code class="language-bash">ubuntu@tryhackme:~$ cd Documents/
ubuntu@tryhackme:~/Documents$ pwd
/home/ubuntu/Documents

ubuntu@tryhackme:~/Documents$ cd ..     # remonter d'un niveau
ubuntu@tryhackme:~$
</code></pre>

Raccourci | Destination
-- | --
cd ~ | Répertoire home de l'utilisateur
cd .. | Répertoire parent (un niveau au-dessus)
cd / | Racine du système de fichiers
cd - | Répertoire précédent


<hr>
<h2>📋 Questions d'audit</h2>
<ul>
<li>Les utilisateurs non-root disposent-ils des seuls droits nécessaires à leurs fonctions sur les systèmes Linux ?</li>
<li>La version du noyau Linux est-elle incluse dans le processus de gestion des vulnérabilités ?</li>
<li>Les fichiers cachés dans les répertoires home des utilisateurs sont-ils inclus dans les scans de sécurité ?</li>
<li>Les logs système (<code>/var/log/</code>) sont-ils collectés et centralisés dans un SIEM ?</li>
<li>L'accès physique ou SSH aux serveurs Linux est-il limité et tracé ?</li>
</ul>
<hr>
<h2>🔗 Liens utiles</h2>
<ul>
<li><a href="https://man7.org/linux/man-pages/">Linux Man Pages</a></li>
<li><a href="https://explainshell.com/">ExplainShell — Décortiquer une commande</a></li>
<li><a href="https://gtfobins.github.io/">GTFOBins — Binaires Linux exploitables</a></li>
<li><a href="https://www.ssi.gouv.fr/">ANSSI — Recommandations GNU/Linux</a></li>
<li><a href="https://www.cisecurity.org/benchmark/ubuntu_linux">CIS Benchmark Ubuntu</a></li>
</ul></body></html># 🐧 Linux CLI Basics — Wiki

**Plateforme** : TryHackMe | **Module** : Operating Systems Basics  
**Difficulté** : Débutant | **Statut** : ✅ Complété

---

## 🗺️ Vue d'ensemble

Linux est omniprésent en cybersécurité : serveurs, outils offensifs et défensifs, cloud, IoT. Maîtriser le CLI Linux est une compétence non négociable pour tout professionnel de la sécurité, qu'il soit en GRC, SOC, pentest ou analyse forensique. Cette room couvre les commandes fondamentales de navigation, de recherche de fichiers et d'inspection système.

---

## 🖥️ Le terminal Linux

### Définition

Le terminal est l'interface texte permettant de contrôler un système Linux. Au lieu d'interagir avec des icônes et des fenêtres, on tape des commandes qui disent exactement à la machine ce qu'elle doit faire.

### Pourquoi les professionnels cyber utilisent le CLI

* **Vitesse** : bien plus rapide que naviguer dans une GUI pour des tâches répétitives
* **Contrôle** : accès à des fonctionnalités inaccessibles via GUI
* **Outils** : la majorité des outils de cybersécurité (nmap, grep, tcpdump, etc.) fonctionnent uniquement en CLI
* **Automatisation** : les commandes peuvent être combinées et scriptées

---

## 📁 Navigation dans le système de fichiers

### `pwd` — Afficher le répertoire courant

```bash
ubuntu@tryhackme:~$ pwd
/home/ubuntu
```

"Print Working Directory" — répond à la question "où suis-je ?"

---

### `ls` — Lister le contenu d'un répertoire

```bash
ubuntu@tryhackme:~$ ls
Desktop  Documents  Downloads  Music  Pictures  Public  Videos  logs  projects
```

Avec les détails (permissions, propriétaire, taille, date) :

```bash
ubuntu@tryhackme:~$ ls -l
drwxr-xr-x 2 ubuntu ubuntu 4096 Feb 27  2022 Desktop
```

Avec les fichiers cachés :

```bash
ubuntu@tryhackme:~$ ls -al
-rw-------  1 ubuntu ubuntu  439 Feb 10 06:47 .Xauthority
```

**Fichiers cachés Linux** : tout fichier ou répertoire dont le nom commence par `.` est caché par défaut. Ils ne s'affichent qu'avec `-a`.

> **Point GRC / Forensics** : les malwares et les attaquants utilisent souvent des fichiers cachés (`.malware`, `.backdoor`) pour dissimuler leurs outils. `ls -al` est systématiquement utilisé lors d'une investigation pour les révéler.

---

### `cd` — Se déplacer dans l'arborescence

```bash
ubuntu@tryhackme:~$ cd Documents/
ubuntu@tryhackme:~/Documents$ pwd
/home/ubuntu/Documents

ubuntu@tryhackme:~/Documents$ cd ..     # remonter d'un niveau
ubuntu@tryhackme:~$
```

| Raccourci | Destination |
|---|---|
| `cd ~` | Répertoire home de l'utilisateur |
| `cd ..` | Répertoire parent (un niveau au-dessus) |
| `cd /` | Racine du système de fichiers |
| `cd -` | Répertoire précédent |

---

### `find` — Rechercher des fichiers

```bash
ubuntu@tryhackme:~$ find ~ -name mission_brief.txt
/home/ubuntu/.hidden/mission_brief.txt
```

Syntaxe : `find <point_de_départ> -name <nom_du_fichier>`

| Option | Description |
|---|---|
| `find ~ -name fichier.txt` | Cherche depuis le home |
| `find / -name fichier.txt` | Cherche depuis la racine (tout le système) |
| `find / -mtime -1` | Fichiers modifiés dans les dernières 24h |
| `find / -perm /4000` | Fichiers avec le bit SUID (utilisé en pentesting) |

> **Point GRC / Forensics** : `find` est l'un des outils d'investigation les plus utilisés. `find / -mtime -1` permet de voir tous les fichiers modifiés récemment — utile pour identifier des modifications suspectes après un incident. `find / -perm /4000` révèle les binaires SUID qui peuvent être exploités pour l'escalade de privilèges.

---

### `cat` — Lire le contenu d'un fichier

```bash
ubuntu@tryhackme:~$ cat mission_brief.txt
Great job finding your way around the terminal.
Your next assignment is to collect a small system report...
FLAG:<REDACTED>
```

---

## 🔍 Inspection du système

### `whoami` — Utilisateur courant

```bash
ubuntu@tryhackme:~$ whoami
ubuntu
```

Commande simple mais critique : en cybersécurité, connaître son contexte d'exécution (quel utilisateur, quels privilèges) est fondamental avant toute action.

> **Point cyber** : après une exploitation, la première commande qu'un attaquant tape est souvent `whoami` pour savoir avec quels droits il opère. En réponse à incident, c'est aussi la première chose à vérifier sur un processus suspect.

---

### `uname -a` — Informations système complètes

```bash
ubuntu@tryhackme:~$ uname -a
Linux tryhackme 6.8.0-1021-aws #23-Ubuntu SMP x86_64 GNU/Linux
```

Décomposition de la sortie :

| Champ | Signification |
|---|---|
| `Linux` | Type de noyau |
| `tryhackme` | Nom d'hôte (hostname) |
| `6.8.0-1021-aws` | Version du noyau installé |
| `x86_64` | Architecture matérielle (64 bits) |
| `GNU/Linux` | Type d'OS |

> **Point GRC** : la version du noyau est une donnée critique pour l'évaluation des vulnérabilités. Chaque version de kernel a ses CVE associés. Un noyau non patché est une surface d'attaque ouverte. `uname -a` est systématiquement collecté lors d'un inventaire de sécurité ou d'un audit.

---

### `df -h` — Utilisation des disques

```bash
ubuntu@tryhackme:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        20G   12G    7G  17% /
tmpfs           1.9G     0  1.9G   0% /dev/shm
```

* `-h` = human readable (Go, Mo plutôt qu'octets)
* `/dev/root` = disque principal du système
* `tmpfs` = systèmes de fichiers temporaires en RAM (pas sur disque physique)
* `/dev/shm` = mémoire partagée

---

### `cat /etc/os-release` — Distribution Linux

```bash
ubuntu@tryhackme:/etc$ cat os-release
PRETTY_NAME="Ubuntu 24.04.1 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
VERSION="24.04.1 LTS (Noble Numbat)"
```

Le répertoire `/etc` contient les fichiers de configuration système. `os-release` identifie précisément la distribution et sa version.

---

## 🗂️ Structure du système de fichiers Linux

```
/                       Racine (root) du système
├── home/               Répertoires personnels des utilisateurs
│   └── ubuntu/         Home de l'utilisateur ubuntu (~)
├── etc/                Fichiers de configuration système
├── var/                Données variables (logs, bases de données)
│   └── log/            Journaux système
├── tmp/                Fichiers temporaires (vidés au redémarrage)
├── dev/                Fichiers de périphériques
├── proc/               Informations noyau et processus (pseudo-filesystem)
├── usr/                Programmes et bibliothèques utilisateur
└── bin/                Binaires système essentiels
```

---

## 📋 Tableau de référence des commandes

| Commande | Fonction | Exemple |
|---|---|---|
| `pwd` | Afficher le répertoire courant | `pwd` → `/home/ubuntu` |
| `ls` | Lister le contenu | `ls -al` pour tout voir avec détails |
| `cd <dir>` | Changer de répertoire | `cd Documents` |
| `cd ..` | Remonter d'un niveau | `cd ..` |
| `find ~ -name <fichier>` | Chercher un fichier | `find ~ -name mission_brief.txt` |
| `cat <fichier>` | Lire un fichier | `cat /etc/os-release` |
| `whoami` | Afficher l'utilisateur courant | `whoami` → `ubuntu` |
| `uname -a` | Infos système complètes | Noyau, hostname, architecture |
| `df -h` | Utilisation des disques | Tailles en Go/Mo |

---

## 🛡️ Usages sécurité des commandes de base

| Commande | Cas d'usage cybersécurité |
|---|---|
| `find` | Localiser des fichiers suspects, fichiers récemment modifiés, binaires SUID |
| `ls -al` | Révéler les fichiers cachés, vérifier les permissions |
| `cat` | Lire les logs, fichiers de config, payloads déposés |
| `whoami` | Vérifier le contexte d'exécution après exploitation |
| `uname -a` | Identifier la version du noyau pour rechercher les CVE |
| `df -h` | Vérifier l'espace disponible avant de lancer des outils |
| `cat /etc/os-release` | Identifier la distribution pour la recherche de vulnérabilités |

---

## 📋 Questions d'audit

* Les utilisateurs non-root disposent-ils des seuls droits nécessaires à leurs fonctions sur les systèmes Linux ?
* La version du noyau Linux est-elle incluse dans le processus de gestion des vulnérabilités ?
* Les fichiers cachés dans les répertoires home des utilisateurs sont-ils inclus dans les scans de sécurité ?
* Les logs système (`/var/log/`) sont-ils collectés et centralisés dans un SIEM ?
* L'accès physique ou SSH aux serveurs Linux est-il limité et tracé ?

---

## 🔗 Liens utiles

* [[Linux Man Pages](https://man7.org/linux/man-pages/)](https://man7.org/linux/man-pages/)
* [[ExplainShell — Décortiquer une commande](https://explainshell.com/)](https://explainshell.com)
* [[GTFOBins — Binaires Linux exploitables](https://gtfobins.github.io/)](https://gtfobins.github.io)
* [[ANSSI — Recommandations GNU/Linux](https://www.ssi.gouv.fr/)](https://www.ssi.gouv.fr)
* [[CIS Benchmark Ubuntu](https://www.cisecurity.org/benchmark/ubuntu_linux)](https://www.cisecurity.org/benchmark/ubuntu_linux)