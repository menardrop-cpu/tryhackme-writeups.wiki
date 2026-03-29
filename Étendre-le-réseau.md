<h1 class="text-text-100 mt-3 -mb-1 text-[1.375rem] font-bold">🌍 Cours Complet : Extending Your Network</h1>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-pre-wrap leading-[1.7]">Synthèse complète pour la formation cybersécurité
Parcours : Pre Security &gt; Network Fundamentals</p>
</blockquote>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Introduction</h2>
<p class="font-claude-response-body break-words whitespace-pre-wrap leading-[1.7]">Jusqu'ici on a étudié comment les appareils communiquent à l'intérieur
d'un réseau local. Maintenant on sort du LAN : comment un réseau privé
se connecte à Internet, comment on contrôle ce qui entre et ce qui sort,
et quelles technologies permettent d'étendre un réseau de manière sécurisée.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">C'est là que la sécurité périmétrique entre en jeu.</p>
<hr class="border-border-200 border-t-0.5 my-3 mx-1.5">
<h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Partie 1 : La Translation d'Adresses Réseau (NAT)</h2>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Le problème de départ</h3>
<p class="font-claude-response-body break-words whitespace-pre-wrap leading-[1.7]">On a vu qu'IPv4 offre environ 4,29 milliards d'adresses.
Le problème : il y a beaucoup plus de 4 milliards d'appareils connectés
sur Terre. Les adresses publiques sont épuisées depuis 2011.</p>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">La solution temporaire en attendant IPv6 : le NAT.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Comment fonctionne le NAT</h3>
<p class="font-claude-response-body break-words whitespace-pre-wrap leading-[1.7]">Le NAT (Network Address Translation) permet à tous les appareils d'un
réseau privé de partager une seule adresse IP publique pour accéder
à Internet.</p>
<div role="group" aria-label="Code" tabindex="0" class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg focus:outline-none focus-visible:ring-2 focus-visible:ring-accent-100"><div class="sticky opacity-0 group-hover/copy:opacity-100 group-focus-within/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  isolate
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md backdrop-blur-md _fill_56vq7_9 _ghost_56vq7_96" type="button" aria-label="Copier dans le presse-papiers" data-state="closed"><div class="relative"><div class="transition-all opacity-100 scale-100" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-100 scale-100" aria-hidden="true" style="flex-shrink: 0;"><path d="M12.5 3A1.5 1.5 0 0 1 14 4.5V6h1.5A1.5 1.5 0 0 1 17 7.5v8a1.5 1.5 0 0 1-1.5 1.5h-8A1.5 1.5 0 0 1 6 15.5V14H4.5A1.5 1.5 0 0 1 3 12.5v-8A1.5 1.5 0 0 1 4.5 3zm1.5 9.5a1.5 1.5 0 0 1-1.5 1.5H7v1.5a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5H14zM4.5 4a.5.5 0 0 0-.5.5v8a.5.5 0 0 0 .5.5h8a.5.5 0 0 0 .5-.5v-8a.5.5 0 0 0-.5-.5z"></path></svg></div><div class="absolute inset-0 flex items-center justify-center"><div class="transition-all opacity-0 scale-50" style="width: 20px; height: 20px; display: flex; align-items: center; justify-content: center;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="transition-all opacity-0 scale-50" aria-hidden="true" style="flex-shrink: 0;"><path d="M15.188 5.11a.5.5 0 0 1 .752.626l-.056.084-7.5 9a.5.5 0 0 1-.738.033l-3.5-3.5-.064-.078a.501.501 0 0 1 .693-.693l.078.064 3.113 3.113 7.15-8.58z"></path></svg></div></div></div></button></div></div><div class="overflow-x-auto"><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed p-3.5" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre-wrap;"><span><span>RÉSEAU LOCAL (IPs privées)          INTERNET (IP publique)
</span></span><span>
</span><span>PC        192.168.1.10  ──┐
</span><span>Téléphone 192.168.1.11  ──┼──&gt; ROUTEUR/NAT ──&gt; 86.157.52.21
</span><span>Tablette  192.168.1.12  ──┘
</span><span>Imprimante 192.168.1.13</span></code></pre></div></div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Quand ton PC envoie une requête vers Google :</p>
<ol class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Le routeur remplace l'IP source privée (192.168.1.10) par son IP publique</li>
<li class="whitespace-normal break-words pl-2">Il note dans sa table NAT : "la requête vers Google vient du port X de 192.168.1.10"</li>
<li class="whitespace-normal break-words pl-2">Quand Google répond, le routeur consulte sa table et redirige la réponse vers 192.168.1.10</li>
</ol>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Du point de vue de Google, toutes les requêtes viennent de la même IP publique.</p>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">Les plages d'adresses privées</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">Ces plages sont réservées aux réseaux locaux et ne routent jamais sur Internet.</p>
<div class="overflow-x-auto w-full px-2 mb-6">
Plage | Notation CIDR | Usage
-- | -- | --
10.0.0.0 à 10.255.255.255 | 10.0.0.0/8 | Grands réseaux entreprise
172.16.0.0 à 172.31.255.255 | 172.16.0.0/12 | Réseaux moyens
192.168.0.0 à 192.168.255.255 | 192.168.0.0/16 | Réseaux domestiques

</div>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>Les questions à poser lors d'un audit</strong></p>
<ul class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">Y a-t-il une DMZ entre Internet et le réseau interne ?</li>
<li class="whitespace-normal break-words pl-2">Les règles de firewall sont-elles documentées et revues régulièrement ?</li>
<li class="whitespace-normal break-words pl-2">Le VPN utilise-t-il une authentification multifacteur ?</li>
<li class="whitespace-normal break-words pl-2">Les règles de port forwarding sont-elles toutes justifiées et documentées ?</li>
<li class="whitespace-normal break-words pl-2">Le trafic DNS est-il surveillé pour détecter des exfiltrations via DNS tunneling ?</li>
<li class="whitespace-normal break-words pl-2">Les zones réseau sont-elles cloisonnées avec le principe du moindre privilège ?</li>
</ul>
<p class="font-claude-response-body break-words whitespace-pre-wrap leading-[1.7]">Un réseau sans DMZ, sans VPN sécurisé, et avec des règles de firewall
jamais révisées c'est une non-conformité directe aux exigences NIS2
sur la gestion des risques liés aux réseaux, et un risque opérationnel
majeur pour toute organisation soumise à DORA ou aux obligations
sectorielles de l'ANSSI.</p>