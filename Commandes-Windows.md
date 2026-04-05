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