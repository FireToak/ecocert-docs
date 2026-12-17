---
description: Parcours de lecture des procédures et fiches de recette de l'infrastructure ECOCERT.
---

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

# Plan de lecture de la documentation ECOCERT

Ce plan permet de comprendre l'infrastructure, puis de retrouver les procédures dans l'ordre de leurs principaux prérequis. Il s'agit d'un **ordre de lecture**, pas d'une liste d'actions à exécuter sur une infrastructure déjà installée.

Pour chaque service, lire d'abord l'installation, puis la configuration et enfin la fiche de recette. Les parcours GLPI, NAS, Ansible, MDT et Wi-Fi peuvent ensuite être consultés séparément selon le besoin.

## 1. Comprendre l'infrastructure

Commencer ici pour connaître le contexte, identifier les équipements et comprendre leurs liaisons.

1. [Contexte et situations professionnelles](contexte.md) — comprendre les objectifs du projet.
2. [Schémas de l'infrastructure](schemas.md) — visualiser la topologie physique et logique.
3. [Plan d'adressage](plan-adressage.md) — repérer les VLAN et les sous-réseaux.
4. [Annuaire des machines et services](annuaire-machine.md) — identifier les serveurs et leurs adresses.
5. [Tables de routage](table-routage.md) et [tables NAT](table-nat.md) — comprendre le chemin des flux.
6. [Configurations des équipements](configuration.md) — consulter les sauvegardes et configurations disponibles.

## 2. Réseau : commutateurs et pare-feu

Le switch **EC-SW-C1 est le commutateur de niveau 3** : il assure notamment les passerelles des VLAN. Le Stormshield assure le filtrage et les fonctions de pare-feu documentées.

1. [Configurations des équipements Cisco](configuration.md) — retrouver les configurations de référence.
2. [Recette des commutateurs](../02-reseau/commutateur/recettes/recettes-configuration-commutateurs-cisco.md) — vérifier la connectivité et le routage.
3. [Interfaces Stormshield](../02-reseau/pare-feu/configuration-interface-stormshield.md) — comprendre l'adressage du pare-feu.
4. [Routage Stormshield](../02-reseau/pare-feu/configuration-routage-stormshield.md) — configurer les routes nécessaires.
5. [NAT Stormshield](../02-reseau/pare-feu/configuration-nat-stormshield.md) — comprendre la translation d'adresses.
6. [Sauvegarde Stormshield](../02-reseau/pare-feu/sauvegarde-configuration-stormshield.md) — conserver une configuration avant intervention.
7. [Recette Stormshield](../02-reseau/pare-feu/recettes/recette-configuration-stormshield.md) — vérifier le fonctionnement du pare-feu.

La [réinitialisation d'un switch Cisco](../02-reseau/reinitialisation-switch-cisco.md) est une procédure de maintenance à utiliser uniquement lorsque nécessaire, après sauvegarde et validation ; elle ne fait pas partie des étapes systématiques.

## 3. Préparer les systèmes et Active Directory

Le domaine et la résolution DNS associée sont des prérequis pour l'authentification centralisée et AD CS.

1. [Configuration réseau Windows](../04-windows/commun/configuration-network-windows.md) — préparer l'adressage du serveur.
2. [Agent QEMU Guest](../04-windows/commun/installation-qemu-guest-agent.md) et [bureau à distance](../04-windows/commun/activer-bureau-distance.md) — préparer l'administration des machines Windows.
3. [Nom d'hôte Debian](../03-debian/commun/configuration-hostname-debian.md) — préparer les serveurs Debian.
4. [Installation du rôle AD DS](../04-windows/ad/procedures/installation-ad-windows.md) — installer le rôle d'annuaire.
5. [Configuration et intégration AD](../04-windows/ad/procedures/configuration-ad-windows.md) — configurer le domaine et ses objets.
6. [Recette Active Directory](../04-windows/ad/procedures/recette/fiche-recette-ad.md) — vérifier l'intégration et la connexion d'un client.

## 4. Services DNS et DHCP

Configurer ces services selon l'architecture existante et vérifier les flux réseau avant de raccorder les clients.

### DNS BIND9 et Unbound

1. BIND9 : [installation](../03-debian/bind9/installation-bind9.md) → [configuration](../03-debian/bind9/configuration-bind9.md) → [recette](../03-debian/bind9/recette-bind9.md).
2. Unbound : [installation](../03-debian/unbound/installation-unbound.md) → [configuration](../03-debian/unbound/configuration-unbound.md) → [recette](../03-debian/unbound/recette-unbound.md).

### DHCP Kea

1. [Installation](../03-debian/dhcp/installation-dhcp-kea.md) → [configuration de base](../03-debian/dhcp/configuration-dhcp-kea.md).
2. [Configuration avancée](../03-debian/dhcp/configuration-avancee-kea.md) et [automatisation](../03-debian/dhcp/explication-script-dhcp.md) — selon le déploiement retenu.
3. [Recette du script](../03-debian/dhcp/recette-script-dhcp.md) → [recette avec les clients](../03-debian/dhcp/fiche-recette-dhcp.md).

En complément : [comprendre AppArmor](../03-debian/commun/explication-apparmor-debian.md).

## 5. Certificats et LDAPS

### Autorité AD CS — ECOCERT-CA

1. [Installation AD CS](../04-windows/adcs/installation-adcs.md) — consulter l'architecture et les prérequis de l'autorité existante.
2. [Configuration AD CS et intégration aux services](../04-windows/adcs/configuration-adcs-services.md) — comprendre les certificats machines, LDAPS et la confiance de la CA.
3. [Recette AD CS et LDAPS](../04-windows/adcs/recette-adcs.md) — vérifier l'autorité et les échanges sécurisés.
4. [Modèle de certificats des services](../04-windows/adcs/modele-certificats-services.md) → [recette du modèle](../04-windows/adcs/recette-modele-certificats-services.md) — délivrer des certificats distincts aux services.

Les anciennes procédures [LDAPS sur serveur Core](../04-windows/ad/procedures/configuration-ldaps-ad-core.md) et [LDAPS avec interface Bureau](../04-windows/ad/procedures/configuration-ldaps-ad-bureau.md) sont des **variantes historiques**, pas deux installations à suivre l'une après l'autre. L'autorité actuelle est `ECOCERT-CA` sur `adcs.local.ecocert4.fr`.

### Autorité step-ca

Step-ca est une autorité distincte d'AD CS. Vérifier celle qui délivre le certificat de chaque service.

1. [Installation step-ca](../03-debian/step-ca/installation-step-ca.md) → [configuration step-ca](../03-debian/step-ca/configuration-step-ca.md).
2. Déploiement de sa racine : [sur Linux](../03-debian/step-ca/deploiement-certificat-racine-linux.md), [sur Windows manuellement](../03-debian/step-ca/deploiement-certificat-racine-windows.md) ou [sur Windows par GPO](../03-debian/step-ca/deploiement-certificat-racine-windows-automatique.md).
3. [Recette step-ca](../03-debian/step-ca/recettes/recette-step-ca.md).

## 6. Applications et stockage

### GLPI

1. [Installation de GLPI](../03-debian/glpi/installation-glpi.md) → [configuration et inventaire](../03-debian/glpi/configuration-glpi.md).
2. [Connexion à l'Active Directory en LDAPS](../03-debian/glpi/configuration-ldaps-glpi.md) — à réaliser après la mise en place de l'annuaire et de sa confiance.
3. [Certificat HTTPS de GLPI](../03-debian/glpi/certificat-https-glpi.md) → [recette du certificat](../03-debian/glpi/recette-certificat-https-glpi.md).
4. [Déploiement et configuration de l'agent GLPI par GPO](../03-debian/glpi/configuration-gpo.md).

### NAS TrueNAS

1. [Installation du NAS](../03-debian/nas/installation-nas.md) → [création du pool](../03-debian/nas/creation-pool-nas.md).
2. [Configuration du NAS et des partages](../03-debian/nas/configuration-nas.md) → [recette d'accès](../03-debian/nas/fiche-recette-nas.md).

La documentation TrueNAS se trouve actuellement sous `03-debian/nas` ; il s'agit d'un classement documentaire.

## 7. Automatisation et déploiement des postes

### Ansible

1. [Installation](../03-debian/ansible/installation-ansible.md) → [configuration](../03-debian/ansible/configuration-ansible.md).
2. [Ajouter un hôte](../03-debian/ansible/ajouter-hote-ansible.md) → [créer un rôle](../03-debian/ansible/creer-role-ansible.md) → [créer un playbook](../03-debian/ansible/creer-playbook-ansible.md).
3. [Recette du serveur](../03-debian/ansible/recettes/recette-configuration-serveur-ansible.md) → [recette d'un playbook](../03-debian/ansible/recettes/recette-application-playbook-ansible.md).

### WDS et MDT

1. [Installation WDS et MDT](../04-windows/mdt/installation-mdt-wds.md) → [configuration du déploiement PXE](../04-windows/mdt/configuration-mdt-wds.md).
2. [Recette de déploiement](../04-windows/mdt/fiche-recette-mdt-wds.md) — tester l'amorçage, l'installation et l'intégration au domaine.

## 8. Wi-Fi, authentification 802.1X et portail captif visiteurs

### Wi-Fi 802.1X — SP7

Suivre les missions dans l’ordre : NPS/Active Directory, raccordement UniFi, puis sécurisation et journaux. Chaque mission possède sa configuration et sa recette.

1. [Index des missions RADIUS](../04-windows/index.md).
2. Mission 1 : [configuration NPS](../04-windows/radius/mission-1-nps/configuration-nps.md) → [recette NPS](../04-windows/radius/mission-1-nps/recette-nps.md).
3. Mission 2 : [configuration Wi-Fi UniFi 802.1X](../04-windows/radius/mission-2-wifi/configuration-unifi-8021x.md) → [recette Wi-Fi](../04-windows/radius/mission-2-wifi/recette-wifi-8021x.md).
4. Mission 3 : [sécurisation et journalisation](../04-windows/radius/mission-3-securisation/configuration-securisation.md) → [recette sécurité et journaux](../04-windows/radius/mission-3-securisation/recette-securisation.md).

### Portail captif visiteurs

Ce parcours s'appuie sur le réseau, le DHCP, le DNS, Active Directory et l'autorité AD CS.

1. Contrôleur UniFi : [installation](../02-reseau/wifi/installation-controleur-unifi.md) → [configuration](../02-reseau/wifi/configuration-post-installation-unifi.md).
2. Équipements et réseau : [ajouter un équipement](../02-reseau/wifi/ajouter-equipement-unifi.md) → [créer le réseau Wi-Fi](../02-reseau/wifi/creer-reseau-wifi-unifi.md).
3. Vérifications : [recette du contrôleur](../02-reseau/wifi/recettes/recette-controleur-unifi.md) → [recette du Wi-Fi](../02-reseau/wifi/recettes/recette-reseau-wifi.md).
4. [Configuration du portail captif](../02-reseau/pare-feu/configuration-portail-captif-stormshield.md) — annuaire, filtrage et accès visiteurs.
5. [Certificat du portail Stormshield](../02-reseau/pare-feu/certificat-portail-stormshield.md) — identité du portail et redirection par nom DNS.
6. [Recette SP6 du portail](../02-reseau/pare-feu/recettes/fiche-recette-sp6-portail-captif-visiteurs.md) → [recette du certificat du portail](../02-reseau/pare-feu/recettes/recette-certificat-portail-visiteurs.md).

Les fiches distinguent les résultats observés des tests restant à réaliser, notamment la confiance dans la CA sur les appareils des visiteurs.

## 9. Exploitation et maintenance ponctuelles

Ces documents répondent à des besoins précis ; leur lecture n'est pas obligatoire pour déployer chaque service.

- **Gestion des utilisateurs AD** : [création et modification](../04-windows/ad/runbook/script-creation-modification-utilisateurs.md) et [recette](../04-windows/ad/recettes/recette-script-creation-modification-utilisateurs.md) ; [suppression](../04-windows/ad/runbook/script-suppression-utilisateurs.md) et [recette](../04-windows/ad/recettes/recette-script-suppression-utilisateurs.md).
- **Lecteurs réseau** : [administrateurs](../04-windows/ad/procedures/creer-lecteur-administrateurs.md), [journaux](../04-windows/ad/procedures/creer-lecteur-journaux.md) et [utilisateurs](../04-windows/ad/procedures/creer-lecteur-utilisateurs.md).
- **Stockage Windows** : [redimensionner un disque serveur](../04-windows/ad/runbook/redimensionner-disque-windows-serveur-diskpart.md), après vérification des sauvegardes et de l'impact.
