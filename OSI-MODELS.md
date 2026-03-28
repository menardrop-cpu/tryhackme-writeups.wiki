<h1>🧱 Cours Complet : Le Modèle OSI</h1>
<blockquote>
<p>Synthèse complète pour la formation cybersécurité
Open Systems Interconnection Model</p>
</blockquote>
<hr>
<h2>Introduction : pourquoi le modèle OSI existe</h2>
<p>Imagine que tu veux envoyer un email depuis ton PC à quelqu'un en Australie. Entre le moment où tu cliques sur &quot;envoyer&quot; et le moment où il reçoit le message, des dizaines d'opérations techniques se produisent. Des données sont découpées, encapsulées, transportées, routées, réassemblées.</p>
<p>Le modèle OSI est un cadre conceptuel qui découpe ce processus complexe en 7 couches indépendantes, chacune avec un rôle précis. L'objectif est double : standardiser la communication entre appareils de fabricants différents, et permettre de diagnostiquer précisément où un problème se produit.</p>
<p>C'est le modèle de référence universel en réseau. Tout professionnel cyber doit le connaître par coeur.</p>
<hr>
<h2>Vue d'ensemble des 7 couches</h2>
<pre><code>ÉMETTEUR                          RÉCEPTEUR

7. Application  ←── données ───→  7. Application
6. Présentation                   6. Présentation
5. Session                        5. Session
4. Transport                      4. Transport
3. Réseau                         3. Réseau
2. Liaison                        2. Liaison
1. Physique     ←── signal  ───→  1. Physique
</code></pre>
<p><strong>Le mnémotechnique anglais</strong>
Please Do Not Throw Sausage Pizza Away
Physical, Data link, Network, Transport, Session, Presentation, Application</p>
<p><strong>Le mnémotechnique français</strong>
Pour Dire Ne Rien Tu Peux Arrêter
Physique, Liaison, Réseau, Transport, Session, Présentation, Application</p>
<hr>
<h2>Couche 7 : Application</h2>
<p><strong>Rôle</strong>
C'est la couche avec laquelle l'utilisateur interagit directement. Elle fournit les protocoles et interfaces que les applications utilisent pour communiquer sur le réseau.</p>
<p><strong>Ce qu'elle fait concrètement</strong>
Elle permet aux logiciels d'accéder aux services réseau : naviguer sur le web, envoyer un email, transférer un fichier.</p>
<p><strong>Protocoles associés</strong></p>
<ul>
<li>HTTP / HTTPS : navigation web</li>
<li>FTP : transfert de fichiers</li>
<li>SMTP / IMAP / POP3 : messagerie email</li>
<li>DNS : résolution de noms de domaine</li>
<li>SSH : accès distant sécurisé</li>
</ul>
<p><strong>Exemple concret</strong>
Quand tu tapes une URL dans ton navigateur, c'est la couche Application qui prend en charge la requête HTTP/HTTPS.</p>
<p><strong>Risques de sécurité</strong></p>
<ul>
<li>Injections SQL, XSS (Cross-Site Scripting)</li>
<li>Phishing via protocoles email</li>
<li>DNS Spoofing</li>
<li>Attaques sur les API</li>
</ul>
<hr>
<h2>Couche 6 : Présentation</h2>
<p><strong>Rôle</strong>
Elle s'occupe du format des données. Elle traduit, compresse et chiffre les données pour que les deux systèmes se comprennent, même s'ils utilisent des formats différents.</p>
<p><strong>Ce qu'elle fait concrètement</strong></p>
<ul>
<li>Chiffrement et déchiffrement (SSL/TLS)</li>
<li>Compression des données</li>
<li>Traduction de formats (ASCII, Unicode, JPEG, MP4)</li>
</ul>
<p><strong>Exemple concret</strong>
Quand tu accèdes à un site en HTTPS, c'est la couche Présentation qui gère le chiffrement TLS de tes données avant qu'elles soient transmises.</p>
<p><strong>Risques de sécurité</strong></p>
<ul>
<li>Attaques sur les protocoles de chiffrement (SSL stripping)</li>
<li>Exploitation de failles dans les formats de fichiers</li>
<li>Downgrade attacks : forcer un système à utiliser une version plus ancienne et moins sécurisée d'un protocole</li>
</ul>
<hr>
<h2>Couche 5 : Session</h2>
<p><strong>Rôle</strong>
Elle gère l'ouverture, le maintien et la fermeture des sessions de communication entre deux appareils. Une session c'est une connexion établie et maintenue le temps d'un échange.</p>
<p><strong>Ce qu'elle fait concrètement</strong></p>
<ul>
<li>Ouvre une session entre deux appareils</li>
<li>Maintient la session active pendant l'échange</li>
<li>Synchronise les données en cas d'interruption</li>
<li>Ferme proprement la session à la fin</li>
</ul>
<p><strong>Exemple concret</strong>
Quand tu te connectes à un site web et que tu navigues pendant 30 minutes, c'est la couche Session qui maintient ta connexion active et cohérente tout au long de ta navigation.</p>
<p><strong>Risques de sécurité</strong></p>
<ul>
<li>Session hijacking : vol d'un identifiant de session pour usurper une connexion authentifiée</li>
<li>Session fixation : forcer un utilisateur à utiliser un identifiant de session connu de l'attaquant</li>
</ul>
<hr>
<h2>Couche 4 : Transport</h2>
<p><strong>Rôle</strong>
Elle gère la transmission de bout en bout entre les deux appareils. Elle découpe les données en segments, gère le flux, assure la fiabilité de la livraison et contrôle les erreurs.</p>
<p><strong>Les deux protocoles principaux</strong></p>
<p><strong>TCP (Transmission Control Protocol)</strong>
Protocole orienté connexion. Il établit une connexion avant d'envoyer des données, vérifie que chaque paquet est bien reçu et retransmet ceux qui sont perdus. Fiable mais plus lent.</p>
<p>Le handshake TCP en 3 étapes :</p>
<ol>
<li>SYN : &quot;Je veux me connecter&quot;</li>
<li>SYN-ACK : &quot;OK, je t'entends, je confirme&quot;</li>
<li>ACK : &quot;Parfait, on peut commencer&quot;</li>
</ol>
<p>Utilisé pour : HTTP, HTTPS, FTP, SSH, email</p>
<p><strong>UDP (User Datagram Protocol)</strong>
Protocole sans connexion. Il envoie les données sans vérifier la réception. Plus rapide mais moins fiable.
Utilisé pour : streaming vidéo, jeux en ligne, DNS, VoIP</p>

Critère | TCP | UDP
-- | -- | --
Connexion | Oui | Non
Fiabilité | Haute | Faible
Vitesse | Plus lent | Plus rapide
Usage | Web, email, SSH | Streaming, jeux, DNS


<p>Quand tu évalues la posture de sécurité d'une organisation, le modèle OSI te donne une grille de lecture systématique. Tu ne regardes pas juste &quot;est-ce qu'il y a un firewall&quot; mais &quot;à quelle couche les contrôles s'appliquent, et quelles couches sont exposées.&quot;</p>
<p>C'est exactement ce qui différencie un consultant GRC qui comprend la technique de quelqu'un qui coche des cases.</p>
<!-- notionvc: 029519c2-8dd9-4cf4-8c4e-5b21d6bb9bdd -->