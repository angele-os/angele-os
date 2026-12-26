# Ange Bonkoski
 
Étudiant en 3ᵉ année de BUT Informatique à l'IUT de Metz, parcours DACS (réseaux, systèmes et sécurité).
 
Du 22 février au 11 juin 2027, je serai en stage de fin de BUT chez Adista, à Nancy.
 
## Projets
 
| Projet | Ce que ça fait | Site |
|---|---|---|
| [net-toolkit](https://github.com/angele-os/net-toolkit) | Calcule un plan d'adressage VLSM, puis écrit la configuration Cisco du switch et du routeur. En TP, une erreur de calcul ou une faute de frappe fait perdre beaucoup de temps. Testé dans Packet Tracer. | [reseau.ange-bonkoski.fr](https://reseau.ange-bonkoski.fr) |
| [simulateur-but](https://github.com/angele-os/simulateur-but) | Répond à la question « il me faut combien au prochain partiel ? ». Il lit le relevé PDF de l'ENT dans le navigateur ; les notes ne sont ni envoyées ni enregistrées. | [notes.ange-bonkoski.fr](https://notes.ange-bonkoski.fr) |
| [blog](https://github.com/angele-os/blog) | Dix articles sur mon homelab, surtout des pannes et ce qui les a causées. | [journal.ange-bonkoski.fr](https://journal.ange-bonkoski.fr) |
 
Ce sont trois sites statiques. Si un test échoue, GitHub Actions ne publie rien. Les choix de sécurité sont expliqués dans le `SECURITY.md` de chaque dépôt.
 
## Homelab
 
Mon serveur est un vieux PC portable HP. Il héberge mon portfolio et quelques services privés, dans Docker.
 
Aucun port n'est ouvert sur la box. Le portfolio passe par un tunnel Cloudflare et le reste n'est accessible que par Tailscale. J'administre le serveur en SSH par clé, ou depuis un navigateur avec Guacamole et un code TOTP. CrowdSec lit les journaux et m'alerte sur Discord.
 
Le 18 novembre, une coupure de courant l'a éteint et mon portfolio est resté hors ligne plus de huit heures. Je n'ai reçu aucune alerte : Uptime Kuma tournait sur la machine qui venait de s'éteindre. Depuis, un service extérieur vérifie que le serveur répond toujours.
 
Les sauvegardes restic partent chaque nuit, chiffrées, et une copie est gardée hors ligne. J'ai testé la restauration. Tout est noté dans un dossier d'exploitation qui dépasse maintenant 70 pages.
 
## Outils et technos
 
- Réseau : TCP/IP, VLSM, VLAN, Spanning Tree, Cisco IOS, Packet Tracer, DNS, DNSSEC, DHCP, Modbus TCP
- Systèmes : Debian, Ubuntu, Windows Server, Active Directory, VMware ESXi, Docker
- Sécurité : Cloudflare, Tailscale, CrowdSec, TLS, restic
- Scripts et code : Git, GitHub Actions, Bash, PowerShell, Python
 
[Portfolio](https://ange-bonkoski.fr) · [LinkedIn](https://www.linkedin.com/in/ange-bonkoski-6aa5842b4)
 
<sub>Third-year Computer Science student (networks and security) in Metz, France. Internship at Adista in Nancy from February to June 2027.</sub>
 
