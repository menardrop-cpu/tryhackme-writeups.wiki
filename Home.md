Welcome to the tryhackme-writeups wiki!

<html><head></head><body><h1>🌐 Intro to LAN</h1>
<h2>📌 Objectif de la room</h2>
<p>Comprendre comment sont conçus les réseaux locaux (LAN), quels équipements les composent, et comment les données circulent à l'intérieur.</p>
<hr>
<h2>1. Les topologies réseau</h2>
<p>Une <strong>topologie</strong> c'est simplement la forme physique ou logique d'un réseau. Comment les appareils sont reliés entre eux.</p>
<h3>⭐ Topologie en étoile (Star)</h3>
<p>Tous les appareils sont connectés à un point central (switch ou hub).</p>
<p><strong>Avantages</strong></p>
<ul>
<li>Très fiable : si un appareil tombe, les autres continuent</li>
<li>Facile à agrandir (scalable)</li>
<li>Simple à dépanner</li>
</ul>
<p><strong>Inconvénients</strong></p>
<ul>
<li>Coûteuse à installer (beaucoup de câbles + équipement central)</li>
<li>Si le switch central tombe, tout le réseau tombe</li>
<li>Plus le réseau grandit, plus la maintenance est lourde</li>
</ul>
<blockquote>
<p>C'est la topologie la plus utilisée aujourd'hui dans les entreprises.</p>
</blockquote>
<hr>
<h3>🚌 Topologie en bus (Bus)</h3>
<p>Tous les appareils sont branchés sur un seul câble principal appelé <strong>backbone cable</strong>.</p>
<p><strong>Avantages</strong></p>
<ul>
<li>Moins chère à mettre en place</li>
<li>Simple à installer</li>
</ul>
<p><strong>Inconvénients</strong></p>
<ul>
<li>Un seul câble = un seul point de défaillance. Si le câble se coupe, tout tombe</li>
<li>Si tout le monde envoie des données en même temps, ça embouteille</li>
<li>Difficile à dépanner (tout passe par le même câble)</li>
</ul>
<hr>
<h3>💍 Topologie en anneau (Ring / Token)</h3>
<p>Les appareils sont connectés en cercle. Les données voyagent dans un seul sens autour de l'anneau jusqu'à destination.</p>
<p><strong>Avantages</strong></p>
<ul>
<li>Peu de câbles nécessaires</li>
<li>Facile à dépanner (une seule direction de circulation)</li>
<li>Moins de congestion que le bus</li>
</ul>
<p><strong>Inconvénients</strong></p>
<ul>
<li>Lent : les données passent par tous les appareils avant d'arriver à destination</li>
<li>Si un appareil ou un câble casse, tout l'anneau tombe</li>
</ul>
<hr>
<h2>2. Les équipements réseau</h2>
<h3>🔀 Le Switch</h3>
<p>Un switch est un équipement qui connecte plusieurs appareils sur un réseau local.</p>
<p><strong>Ce qui le rend intelligent</strong>
Il connaît l'adresse MAC de chaque appareil connecté à chacun de ses ports. Quand il reçoit un paquet, il l'envoie uniquement au bon destinataire, pas à tout le monde.</p>
<p>A comparer avec un <strong>hub</strong> qui lui envoie chaque paquet à tous les appareils sans distinction. Le switch est donc bien plus efficace et génère moins de trafic inutile.</p>
<ul>
<li>Existe en 4, 8, 16, 24, 32 ou 64 ports</li>
<li>Utilisé dans les entreprises, écoles, grands réseaux</li>
</ul>
<hr>
<h3>🔁 Le Routeur (Router)</h3>
<p>Le routeur connecte des réseaux différents entre eux et fait transiter les données de l'un à l'autre.</p>
<p><strong>Exemple concret</strong>
Ton réseau domestique est un LAN. Internet est un autre réseau. C'est le routeur qui fait le lien entre les deux.</p>
<p><strong>Routing</strong>
Le processus par lequel le routeur choisit le meilleur chemin pour acheminer les données entre les réseaux.</p>
<blockquote>
<p>Switch = à l'intérieur d'un réseau | Routeur = entre des réseaux</p>
</blockquote>
<hr>
<h2>3. Subnetting (introduction)</h2>
<p>Un <strong>subnet</strong> (sous-réseau) est une subdivision d'un réseau IP plus grand.</p>
<p><strong>Pourquoi subdiviser un réseau ?</strong></p>
<ul>
<li>Améliorer les performances en réduisant le trafic inutile</li>
<li>Renforcer la sécurité en isolant des segments du réseau</li>
<li>Mieux organiser et gérer les adresses IP</li>
</ul>
<p><strong>Exemple</strong>
Une entreprise avec 200 employés peut créer un subnet pour la comptabilité, un autre pour les développeurs, un autre pour les RH. Chaque segment est isolé des autres.</p>
<hr>
<h2>4. ARP (Address Resolution Protocol)</h2>
<p>Le protocole ARP fait le lien entre une adresse IP et une adresse MAC.</p>
<p><strong>Le problème qu'il résout</strong>
Sur un réseau local, les appareils communiquent via leurs adresses MAC. Mais quand tu veux envoyer des données à une IP, ton appareil ne connaît pas forcément la MAC correspondante.</p>
<p><strong>Comment ça fonctionne</strong></p>
<ol>
<li>Ton appareil envoie une requête ARP en broadcast : "Qui possède l'IP 192.168.1.10 ?"</li>
<li>L'appareil qui possède cette IP répond avec sa MAC</li>
<li>Ton appareil stocke cette correspondance dans son <strong>cache ARP</strong> pour ne pas redemander</li>
</ol>
<p><strong>ARP Spoofing</strong>
Un attaquant peut envoyer de fausses réponses ARP pour faire croire qu'une IP correspond à sa propre MAC. Il peut ainsi intercepter du trafic qui ne lui est pas destiné. C'est une attaque de type Man-in-the-Middle.</p>
<hr>
<h2>5. DHCP (Dynamic Host Configuration Protocol)</h2>
<p>Le DHCP attribue automatiquement une adresse IP à chaque appareil qui rejoint le réseau.</p>
<p><strong>Sans DHCP</strong>
Il faudrait configurer manuellement une IP sur chaque appareil. Impraticable à grande échelle.</p>
<p><strong>Le processus DHCP en 4 étapes (DORA)</strong></p>

Étape | Nom | Description
-- | -- | --
1 | Discover | L'appareil cherche un serveur DHCP sur le réseau
2 | Offer | Le serveur propose une adresse IP disponible
3 | Request | L'appareil accepte l'offre
4 | Acknowledge | Le serveur confirme et attribue l'IP

</body></html>

<html><head></head><body><h1>🔪 Le Subnetting</h1>
<blockquote>
<p><strong>Plateforme</strong> : TryHackMe | <strong>Parcours</strong> : Pre Security &gt; Network Fundamentals &gt; Intro to LAN
<strong>Topic</strong> : A Primer on Subnetting</p>
</blockquote>
<hr>
<h2>📌 C'est quoi le subnetting ?</h2>
<p>Le subnetting c'est le fait de <strong>découper un réseau en sous-réseaux plus petits</strong> à l'intérieur de lui-même.</p>
<p><strong>L'analogie du gâteau</strong>
Tu as un gâteau à partager entre plusieurs personnes. Le gâteau c'est ton réseau IP, les parts c'est tes sous-réseaux. Le subnetting c'est toi qui décides qui reçoit quelle part, et de quelle taille.</p>
<p><strong>Exemple concret en entreprise</strong>
Une boîte a trois départements : Comptabilité, Finance, RH. Plutôt que de mettre tout le monde sur le même réseau, l'administrateur crée un sous-réseau par département. Chaque département est isolé des autres, comme si chacun avait son propre couloir dans le bâtiment.</p>
<hr>
<h2>2. Le masque de sous-réseau (Subnet Mask)</h2>
<p>Le subnetting fonctionne grâce à un <strong>masque de sous-réseau</strong>. C'est un nombre de 4 octets (32 bits), exactement comme une adresse IP, avec des valeurs entre 0 et 255.</p>
<p><strong>Exemples courants</strong></p>

Masque | Notation CIDR | Nombre d'hôtes possibles
-- | -- | --
255.255.255.0 | /24 | 254
255.255.0.0 | /16 | 65 534
255.0.0.0 | /8 | 16 777 214


<p>En entreprise, mélanger tous ces appareils sur un seul réseau serait à la fois inefficace et dangereux. Un capteur IoT compromis ne devrait jamais pouvoir atteindre un serveur de paie.</p>
<hr>
<h2>🎯 Takeaway GRC</h2>
<p>Le subnetting est un contrôle de sécurité réseau fondamental. Dans une mission GRC ou un audit ISO 27001, voilà ce que tu regardes.</p>
<p><strong>Questions à poser lors d'un audit</strong></p>
<ul>
<li>Est-ce que le réseau est segmenté ? Ou tout le monde est sur le même subnet ?</li>
<li>Les systèmes critiques (serveurs, bases de données) sont-ils isolés des postes utilisateurs ?</li>
<li>Le réseau WiFi invité est-il séparé du réseau interne ?</li>
<li>La passerelle par défaut est-elle correctement sécurisée et filtrée ?</li>
</ul>
<p><strong>Liens avec les référentiels</strong></p>
<ul>
<li>ISO 27001 : contrôle A.8.20 (sécurité des réseaux) et A.8.22 (cloisonnement des réseaux)</li>
<li>NIS2 : mesures de gestion des risques incluant la segmentation réseau comme bonne pratique obligatoire</li>
<li>DORA : exigences sur l'isolation des systèmes critiques dans le secteur financier</li>
</ul>
<p>Un réseau non segmenté dans une organisation soumise à NIS2 ou DORA, c'est une non-conformité directe et un risque opérationnel majeur.</p></body></html><html><head></head><body><h1>🔪 Le Subnetting</h1>
<blockquote>
<p><strong>Plateforme</strong> : TryHackMe | <strong>Parcours</strong> : Pre Security &gt; Network Fundamentals &gt; Intro to LAN
<strong>Topic</strong> : A Primer on Subnetting</p>
</blockquote>
<hr>
<h2>📌 C'est quoi le subnetting ?</h2>
<p>Le subnetting c'est le fait de <strong>découper un réseau en sous-réseaux plus petits</strong> à l'intérieur de lui-même.</p>
<p><strong>L'analogie du gâteau</strong>
Tu as un gâteau à partager entre plusieurs personnes. Le gâteau c'est ton réseau IP, les parts c'est tes sous-réseaux. Le subnetting c'est toi qui décides qui reçoit quelle part, et de quelle taille.</p>
<p><strong>Exemple concret en entreprise</strong>
Une boîte a trois départements : Comptabilité, Finance, RH. Plutôt que de mettre tout le monde sur le même réseau, l'administrateur crée un sous-réseau par département. Chaque département est isolé des autres, comme si chacun avait son propre couloir dans le bâtiment.</p>
<hr>
<h2>2. Le masque de sous-réseau (Subnet Mask)</h2>
<p>Le subnetting fonctionne grâce à un <strong>masque de sous-réseau</strong>. C'est un nombre de 4 octets (32 bits), exactement comme une adresse IP, avec des valeurs entre 0 et 255.</p>
<p><strong>Exemples courants</strong></p>

Masque | Notation CIDR | Nombre d'hôtes possibles
-- | -- | --
255.255.255.0 | /24 | 254
255.255.0.0 | /16 | 65 534
255.0.0.0 | /8 | 16 777 214


<p>En entreprise, mélanger tous ces appareils sur un seul réseau serait à la fois inefficace et dangereux. Un capteur IoT compromis ne devrait jamais pouvoir atteindre un serveur de paie.</p>
<hr>
<h2>🎯 Takeaway GRC</h2>
<p>Le subnetting est un contrôle de sécurité réseau fondamental. Dans une mission GRC ou un audit ISO 27001, voilà ce que tu regardes.</p>
<p><strong>Questions à poser lors d'un audit</strong></p>
<ul>
<li>Est-ce que le réseau est segmenté ? Ou tout le monde est sur le même subnet ?</li>
<li>Les systèmes critiques (serveurs, bases de données) sont-ils isolés des postes utilisateurs ?</li>
<li>Le réseau WiFi invité est-il séparé du réseau interne ?</li>
<li>La passerelle par défaut est-elle correctement sécurisée et filtrée ?</li>
</ul>
<p><strong>Liens avec les référentiels</strong></p>
<ul>
<li>ISO 27001 : contrôle A.8.20 (sécurité des réseaux) et A.8.22 (cloisonnement des réseaux)</li>
<li>NIS2 : mesures de gestion des risques incluant la segmentation réseau comme bonne pratique obligatoire</li>
<li>DORA : exigences sur l'isolation des systèmes critiques dans le secteur financier</li>
</ul>
<p>Un réseau non segmenté dans une organisation soumise à NIS2 ou DORA, c'est une non-conformité directe et un risque opérationnel majeur.</p></body></html>