---
description: Index des procédures Windows du projet ECOCERT : préparation, Active Directory, certificats, RADIUS et déploiement.
---

# Documentation Windows

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

Cette section regroupe les procédures Windows Server du projet ECOCERT. Les documents sont classés par service afin de retrouver rapidement les étapes d’installation, de configuration et de validation.

## Parcours conseillé

Pour préparer un nouveau serveur, suivre d’abord les procédures communes, puis celles du service concerné. Pour un service déjà déployé, ouvrir directement sa configuration et sa recette.

1. Préparer l’administration et le réseau du serveur.
2. Installer et configurer Active Directory lorsque le service en dépend.
3. Déployer l’autorité de certification si des certificats sont nécessaires.
4. Suivre la procédure propre au service, puis sa fiche de recette.

## Préparation des serveurs

Procédures communes avant la configuration des rôles :

- [Configurer l’adresse réseau Windows](commun/configuration-network-windows.md)
- [Installer l’agent QEMU Guest](commun/installation-qemu-guest-agent.md)
- [Activer le Bureau à distance](commun/activer-bureau-distance.md)

## Active Directory

Installation, configuration du domaine, validation des clients et tâches d’exploitation :

- [Installer le rôle AD DS](ad/procedures/installation-ad-windows.md)
- [Configurer Active Directory](ad/procedures/configuration-ad-windows.md)
- [Recette Active Directory avec un poste client](ad/procedures/recette/fiche-recette-ad.md)
- [Runbooks de création et modification des utilisateurs](ad/runbook/script-creation-modification-utilisateurs.md) · [recette](ad/recettes/recette-script-creation-modification-utilisateurs.md)
- [Runbook de désactivation et suppression des utilisateurs](ad/runbook/script-suppression-utilisateurs.md) · [recette](ad/recettes/recette-script-suppression-utilisateurs.md)

Autres procédures AD :
- [Configurer LDAPS sur Windows avec interface](ad/procedures/configuration-ldaps-ad-bureau.md) · [variante Server Core](ad/procedures/configuration-ldaps-ad-core.md)
- [Créer le lecteur des administrateurs](ad/procedures/creer-lecteur-administrateurs.md) · [des journaux](ad/procedures/creer-lecteur-journaux.md) · [des utilisateurs](ad/procedures/creer-lecteur-utilisateurs.md)
- [Désactiver la récursivité DNS](ad/procedures/desactiver-recursivite-dns-windows.md)
- [Redimensionner un disque serveur](ad/runbook/redimensionner-disque-windows-serveur-diskpart.md)

## Autorité de certification AD CS

Installation et exploitation de l’autorité ECOCERT-CA, modèles de certificats et contrôles :

- [Installation AD CS](adcs/installation-adcs.md)
- [Configuration AD CS et intégration aux services](adcs/configuration-adcs-services.md)
- [Créer les modèles de certificats de services](adcs/modele-certificats-services.md)
- [Recette AD CS](adcs/recette-adcs.md) · [recette des modèles](adcs/recette-modele-certificats-services.md)

## Wi-Fi 802.1X avec NPS et UniFi — SP7

Les procédures détaillées sont maintenant classées par mission :

- [Mission 1 — Configuration NPS](radius/mission-1-nps/configuration-nps.md)
- [Mission 2 — Configuration Wi-Fi UniFi 802.1X](radius/mission-2-wifi-8021x/configuration-unifi-8021x.md)
- [Mission 3 — Sécurisation et journalisation](radius/mission-3-securisation-journalisation/configuration-securisation.md)


Les recettes détaillées sont maintenant classées par mission :

- [Mission 1 — Recette NPS](radius/mission-1-nps/recette-nps.md)
- [Mission 2 — Recette Wi-Fi UniFi 802.1X](radius/mission-2-wifi-8021x/recette-wifi-8021x.md)
- [Mission 3 — Recette sécurité et journalisation](radius/mission-3-securisation-journalisation/recette-securisation.md)


## Déploiement Windows avec WDS et MDT

- [Installation WDS et MDT](mdt/installation-mdt-wds.md)
- [Configuration du déploiement](mdt/configuration-mdt-wds.md)
- [Recette du déploiement](mdt/fiche-recette-mdt-wds.md)

> [!note] Classement documentaire
> Les procédures LDAPS sur serveur avec interface et serveur Core sont deux variantes. Choisir celle qui correspond au serveur concerné ; elles ne sont pas à exécuter l’une après l’autre.
