<html><head></head><body><h1>🐧 Linux CLI Basics — Wiki</h1>
<p><strong>Plateforme</strong> : TryHackMe | <strong>Module</strong> : Operating Systems Basics<br>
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

