# Bonjour, je suis Evan 👋

**Alternant administrateur réseau**, étudiant en **BTS SIO option SISR** à Grenoble. Autonome et rigoureux, je me spécialise dans l'administration systèmes et réseaux, l'automatisation par scripts (Bash, PowerShell), la supervision et la sécurisation des infrastructures. Mon objectif est de poursuivre vers un Bac+3 orienté **DevOps**.

> 📖 Un terme technique vous échappe ? Consultez mon **[glossaire](GLOSSAIRE.md)** : chaque notion utilisée sur cette page y est expliquée simplement.

**Mes centres d'intérêt :**

- Administration réseau (routage, VLAN, services DHCP/DNS)
- Administration de Windows Server et de Linux
- Automatisation et scripting
- Supervision et gestion de parc informatique
- Sécurisation des systèmes (recommandations de l'ANSSI)

**Je suis ouvert à :**

- Une alternance en administration systèmes et réseaux
- Des échanges autour de l'infrastructure, du DevOps et de la cybersécurité

## 🚀 Projets

> Ce que j'ai **réalisé**. Chaque projet a son propre dépôt : contexte, schéma, configuration, tests, problèmes rencontrés et explication des termes techniques.

#### Réseau

| Projet | Ce que j'ai mis en place |
| --- | --- |
| [🧱 VLAN et routage inter-VLAN](https://github.com/EvanBienvenu/vlan-routage-intervlan) | 2 VLAN sur un switch 2960, router-on-a-stick, routes statiques vers un serveur, et dépannage couche par couche |
| [📡 DHCP centralisé avec relais](https://github.com/EvanBienvenu/dhcp-relais-centralise) | Un routeur serveur DHCP pour plusieurs réseaux grâce à `ip helper-address` |
| [🛡️ Filtrage ACL et NAT/PAT](https://github.com/EvanBienvenu/acl-nat-pat) | ACL standard et étendues entre plusieurs entreprises, traduction d'adresses NAT/PAT |
| [🌐 Réseau multi-sites ALPEX](https://github.com/EvanBienvenu/reseau-multisites-alpex) | 4 routeurs Cisco 1941 en anneau : routage statique, RIPv2 puis OSPFv2 |
| [🧠 SDN et API REST](https://github.com/EvanBienvenu/sdn-api-rest) | Contrôleur SDN, déploiement centralisé, interrogation de l'API avec Postman et Python |

#### Systèmes et gestion de parc

| Projet | Ce que j'ai mis en place |
| --- | --- |
| [🗂️ Serveur GLPI et inventaire du parc](https://github.com/EvanBienvenu/installation-serveur-glpi) | GLPI 11 sur Debian (Apache, MariaDB, PHP), administré en SSH, inventaire automatique de 5 machines |

#### Automatisation et DevOps

| Projet | Ce que j'ai mis en place |
| --- | --- |
| [⚙️ Automatisation des comptes utilisateurs](https://github.com/EvanBienvenu/automatisation-comptes-utilisateurs) | Scripts Bash et PowerShell de création de comptes à partir d'un CSV |
| [🐳 Docker et MySQL](https://github.com/EvanBienvenu/docker-mysql) | Base de données MySQL déployée dans un conteneur avec Docker Compose |
| [🏗️ Homelab DevOps](https://github.com/EvanBienvenu/Homelab) | Projet personnel en cours : API FastAPI testée avec pytest et déployée par Ansible comme service systemd dans un conteneur Incus, reconstruction complète du conteneur en une commande, premiers conteneurs créés en code avec OpenTofu |

#### Développement web (projet SLAM)

| Projet | Ce que j'ai mis en place |
| --- | --- |
| [🦎 Fiche produit Caméléon](https://github.com/EvanBienvenu/fiche-cameleon) · [démo en ligne](https://evanbienvenu.github.io/fiche-cameleon/) | Défi Decathlon de la Nuit de l'Info 2026, en équipe : une fiche produit en HTML, CSS et JavaScript qui change d'interface selon l'article (chaussettes ou vélo gravel). Guide des tailles, mode débutant / expert, accessibilité, salle de musée 2006 → 2046, déploiement sur GitHub Pages |

## 🧰 Compétences

> Ce que je **sais faire**. Les compétences réseau sont détaillées dans mes **[fiches de synthèse](https://github.com/EvanBienvenu/competences-reseau)** : principe, commandes, vérifications et erreurs à éviter.

| Domaine | Ce que je maîtrise | Pour en savoir plus |
| --- | --- | --- |
| **Routage** | Routes statiques et par défaut, RIPv2, OSPFv2, lecture de la table de routage | [Fiche](https://github.com/EvanBienvenu/competences-reseau/blob/main/02-routage.md) |
| **Commutation** | VLAN, trunk 802.1Q, routage inter-VLAN (router-on-a-stick, SVI) | [Fiche](https://github.com/EvanBienvenu/competences-reseau/blob/main/03-vlan-intervlan.md) |
| **Services réseau** | DHCP et relais DHCP, DNS, NAT/PAT | [DHCP](https://github.com/EvanBienvenu/competences-reseau/blob/main/04-dhcp.md) · [NAT](https://github.com/EvanBienvenu/competences-reseau/blob/main/05-nat-pat.md) |
| **Sécurité réseau** | ACL standard et étendues, port security, DHCP snooping, BPDU Guard | [ACL](https://github.com/EvanBienvenu/competences-reseau/blob/main/06-acl.md) · [Commutateur](https://github.com/EvanBienvenu/competences-reseau/blob/main/07-securisation-commutateur.md) |
| **Automatisation réseau** | SDN, API REST, jetons d'authentification, tests avec Postman | [Fiche](https://github.com/EvanBienvenu/competences-reseau/blob/main/08-sdn-api-rest.md) |
| **Systèmes** | Windows Server 2022, Active Directory (AD DS, OU, GPO), Linux Debian/Ubuntu, SSH, machines virtuelles | |
| **Infrastructure as Code** | Ansible (playbooks, templates Jinja2, handlers, idempotence), OpenTofu (bases : plan, apply, destroy), conteneurs système Incus | [Projet](https://github.com/EvanBienvenu/Homelab) |
| **Gestion de parc** | GLPI (inventaire par agent, tickets), WAPT (packaging et déploiement multi-OS) | |
| **Supervision** | Centreon : intégration d'hôtes, alertes, métriques | |
| **Sécurité système** | Durcissement Linux (ANSSI), gestion des droits, pare-feu iptables et nftables | |
| **Scripting** | Bash, PowerShell : comptes utilisateurs, API REST, vérification SHA-256, sauvegardes et contrôles système | |
| **Développement web** | Bases de HTML, CSS et JavaScript (DOM, `fetch`, JSON), accessibilité, déploiement sur GitHub Pages | [Projet](https://github.com/EvanBienvenu/fiche-cameleon) |
| **Dépannage** | Méthode couche par couche (modèle OSI), tests de proche en proche | [Méthode](https://github.com/EvanBienvenu/competences-reseau#méthode-de-dépannage-que-japplique) |

#### Outils et technologies

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet_Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server_2022-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![GLPI](https://img.shields.io/badge/GLPI-2A7DE1?style=for-the-badge)
![WAPT](https://img.shields.io/badge/WAPT-0F4C81?style=for-the-badge)
![Centreon](https://img.shields.io/badge/Centreon-6CC24A?style=for-the-badge)
![Bash](https://img.shields.io/badge/Bash-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![OpenTofu](https://img.shields.io/badge/OpenTofu-FFDA18?style=for-the-badge&logo=opentofu&logoColor=black)
![Incus](https://img.shields.io/badge/Incus-333333?style=for-the-badge)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)

## 💼 Expériences

### Alternance au laboratoire G-SCOP, Grenoble (année scolaire 2026-2027, en cours)

- Mises à jour du serveur WAPT du laboratoire et préparation de la migration de WAPT 2.6 vers 2.7
- Agrandissement de la partition d'un serveur Linux pour y installer GLPI, testé d'abord sur une machine virtuelle
- Étude du remplacement du wiki interne de l'équipe (DokuWiki) : comparaison d'outils, puis maquette Wiki.js sur une VM Debian avec reprise du contenu

### Nuit de l'Info 2026 : défi Decathlon Digital (décembre 2026)

- Hackathon national d'une nuit, en équipe, sur le défi « Description produit Caméléon » de Decathlon Digital
- Fiche produit adaptative en HTML, CSS et JavaScript, mise en ligne sur GitHub Pages, avec des fonctions d'accessibilité (navigation au clavier, mode épuré, lecture audio)

### Stage au laboratoire G-SCOP, Grenoble (année scolaire 2025-2026)

- Déploiement multi-OS (Windows, Linux, macOS) et gestion de parc avec WAPT et GLPI
- Scripting Bash avancé : automatisation, appels d'API REST, vérification d'intégrité SHA-256
- Supervision réseau avec Centreon : intégration d'hôtes, alertes et métriques
- Sécurité Linux : gestion des droits, pare-feu iptables/nftables, recommandations de l'ANSSI
- Packaging logiciel avec WAPT et rédaction de documentation technique

### CPAM de l'Isère, Grenoble (stages en 2023 et 2024, puis CDD en juillet 2024)

- Mise à niveau du matériel : remplacement de disques durs (HDD) par des SSD, ajout de mémoire vive (RAM)
- Maintenance logicielle (mises à jour) et dépannage matériel
- Inventaire du matériel et repérage logistique dans la salle des serveurs

## 🎓 Parcours

- **BTS SIO option SISR** (Solutions d'Infrastructure, Systèmes et Réseaux), en cours
- **Bac professionnel SN option RISC** (Réseaux Informatiques et Systèmes Communicants), obtenu en 2025
- **Objectif** : Bac+3 orienté DevOps

## 🌍 Langues

- Français : langue maternelle
- Anglais : niveau B1+

## 📬 Me contacter

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/evan-bienvenu-2a095438a/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:evan.bienvenu1@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/EvanBienvenu)

| ![Statistiques GitHub](https://github-readme-stats.vercel.app/api?username=EvanBienvenu&show_icons=true&theme=radical&hide_border=true) | ![Langages les plus utilisés](https://github-readme-stats.vercel.app/api/top-langs/?username=EvanBienvenu&layout=compact&theme=radical&hide_border=true) |
| --- | --- |