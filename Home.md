<html><head></head><body><h1>🌐 Cours Complet : Les Réseaux Locaux (LAN)</h1>
<blockquote>
<p>Synthèse complète pour la formation cybersécurité
Couvre : topologies, équipements, subnetting, ARP, DHCP</p>
</blockquote>
<hr>
<h2>Introduction : c'est quoi un LAN ?</h2>
<p>Un <strong>LAN</strong> (Local Area Network) est un réseau local qui relie des appareils entre eux dans un espace géographique limité : un bureau, un bâtiment, un campus.</p>
<p>C'est l'opposé d'Internet (WAN, Wide Area Network) qui lui relie des réseaux entre eux à l'échelle mondiale.</p>
<p><strong>Exemples de LAN</strong></p>
<ul>
<li>Le réseau de ton appartement avec ta box, ton PC et ton téléphone</li>
<li>Le réseau d'une entreprise avec ses PC, imprimantes, serveurs et caméras</li>
<li>Le réseau d'une école avec ses salles informatiques</li>
</ul>
<hr>
<h2>Partie 1 : Les Topologies Réseau</h2>
<p>Une topologie c'est la forme physique ou logique d'un réseau. Comment les appareils sont reliés entre eux.</p>
<h3>Topologie en étoile (Star Topology)</h3>
<p>C'est la plus utilisée aujourd'hui. Chaque appareil est connecté individuellement à un point central (switch ou hub).</p>
<pre><code>PC1 ──┐
PC2 ──┤
PC3 ──┼── SWITCH CENTRAL
PC4 ──┤
PC5 ──┘
</code></pre>
<p><strong>Avantages</strong></p>
<ul>
<li>Si un appareil tombe, les autres continuent de fonctionner</li>
<li>Facile à agrandir : tu branches juste un câble de plus sur le switch</li>
<li>Simple à dépanner : tu isoles facilement l'appareil problématique</li>
</ul>
<p><strong>Inconvénients</strong></p>
<ul>
<li>Coûteuse : beaucoup de câbles et un équipement central dédié</li>
<li>Si le switch central tombe, tout le réseau tombe</li>
<li>Plus le réseau grandit, plus la maintenance est lourde</li>
</ul>
<hr>
<h3>Topologie en bus (Bus Topology)</h3>
<p>Tous les appareils sont branchés sur un seul câble principal appelé backbone cable. Les données voyagent sur ce câble et chaque appareil écoute pour voir si le message lui est destiné.</p>
<pre><code>PC1 ── PC2 ── PC3 ── PC4 ── PC5
|_________________________________|
           BACKBONE CABLE
</code></pre>
<p><strong>Avantages</strong></p>
<ul>
<li>Peu chère à installer</li>
<li>Simple à mettre en place sur un petit réseau</li>
</ul>
<p><strong>Inconvénients</strong></p>
<ul>
<li>Un seul point de défaillance : si le câble principal se coupe, tout tombe</li>
<li>Si plusieurs appareils envoient des données en même temps, il y a collision et embouteillage</li>
<li>Difficile à dépanner car tout passe par le même câble</li>
</ul>
<hr>
<h3>Topologie en anneau (Ring Topology)</h3>
<p>Les appareils sont connectés en cercle. Les données voyagent dans un seul sens autour de l'anneau en passant par chaque appareil jusqu'à destination.</p>
<pre><code>PC1 → PC2 → PC3
↑              ↓
PC5 ← PC4 ←──┘
</code></pre>
<p><strong>Avantages</strong></p>
<ul>
<li>Peu de câbles nécessaires</li>
<li>Facile à dépanner car les données vont dans un seul sens</li>
<li>Moins de congestion que le bus</li>
</ul>
<p><strong>Inconvénients</strong></p>
<ul>
<li>Lent : les données passent par tous les appareils intermédiaires avant d'arriver</li>
<li>Si un appareil ou un câble casse, tout l'anneau est mort</li>
<li>Peu utilisée aujourd'hui</li>
</ul>
<hr>
<h3>Tableau comparatif</h3>

Critère | Étoile | Bus | Anneau
-- | -- | -- | --
Coût | Élevé | Faible | Moyen
Fiabilité | Haute | Faible | Moyenne
Scalabilité | Excellente | Faible | Moyenne
Usage aujourd'hui | Très courant | Obsolète | Rare


<p>Un audit réseau en GRC c'est vérifier systématiquement chacun de ces points. Pas besoin d'être ingénieur réseau pour ça, il faut juste savoir ce qu'on cherche et pourquoi ça compte.</p></body></html>