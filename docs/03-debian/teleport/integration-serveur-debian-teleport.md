---
description: Procédure générique d'installation et d'enregistrement d'un serveur Debian sur le bastion Teleport via l'interface graphique.
---

# Intégration d'un serveur Debian sur Teleport (Agent SSH)

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] "Informations"
>
> - **Auteur :** Louis MEDO
> - **Date :** 30/11/2026
> - **Domaine :** Debian

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Prérequis](#3-prerequis)
- [4. Enregistrement du serveur via l'interface graphique](#4-enregistrement-du-serveur-via-linterface-graphique-web-ui)
- [5. Vérification et validation](#5-verification-et-validation)

## 2. Contexte

L'agent Teleport installé sur un serveur Debian établit un **tunnel inversé sortant (HTTPS / port 443)** vers le serveur Proxy Teleport. Cette architecture permet d'administrer les serveurs sans exposer le port SSH (`22/TCP`) sur le réseau et d'appliquer automatiquement les règles RBAC (comptes éphémères, droits `sudo`, enregistrement des sessions) grâce aux labels `service` et `environnement`.

## 3. Prérequis {#3-prerequis}

| Élément | Valeur / Exigence |
| :--- | :--- |
| **Flux réseau sortant** | Serveur Debian → Proxy Teleport (`TCP/443`) |
| **Résolution DNS** | Le FQDN du bastion Teleport doit être résoluble depuis le serveur Debian |
| **Privilèges** | Accès SSH avec droits `root` ou `sudo` sur la machine cible |
| **Outils requis** | Paquet `curl` installé sur le serveur Debian |
| **Labels obligatoires** | `service: debian` et `environnement: prd` (ou `dev`) |

> [!note] Certificat hôte et déconnexion
> Une fois enregistré, l'agent stocke son certificat hôte dans `/var/lib/teleport` (valide 1 an et renouvelé automatiquement). Un redémarrage ou une coupure réseau de plusieurs jours ne nécessite pas de ré-enregistrement.

## 4. Enregistrement du serveur via l'interface graphique {#4-enregistrement-du-serveur-via-linterface-graphique-web-ui}

4.1. **Lancer l'assistant d'ajout de ressource.** Connectez-vous à l'interface Web de Teleport, cliquez sur **Add New** > **Resource**, puis sélectionnez **Debian**.

![Choix de l'assitant de configuration](./assets/integration-serveur-debian-teleport/01-capture-teleport-choisir-ressource.png)

4.2. **Générer et copier la commande d'installation.** Suivez l'assistant pour obtenir la commande pré-remplie contenant le jeton temporaire d'enregistrement, puis copiez-la dans votre presse-papiers.

> [!warning] LABEL
> Il est important d'ajouter les labels pour que les règles des rôles s'applique bien à cette ressource.
>
> - `service` : `debian` ou `windows`
> - `environnement` : `prd` ou `dev`

![Commande d'installation générée dans Teleport Web UI](./assets/integration-serveur-debian-teleport/02-capture-teleport-enroll-node.png)

4.3. **Se connecter en SSH sur le serveur Debian.** Ouvrez un terminal sur votre poste d'administration et connectez-vous à la machine cible.

```bash title="Connexion SSH au serveur cible"
ssh <utilisateur>@<ip_ou_fqdn_serveur>
```

- `<utilisateur>` : Compte disposant des droits `sudo` sur le serveur Debian.
- `<ip_ou_fqdn_serveur>` : Adresse IP ou nom DNS du serveur à intégrer.

4.4. **Exécuter la commande copiée.** Collez et lancez la commande récupérée depuis l'interface Web Teleport. Le script installe automatiquement le paquet `teleport`, configure `/etc/teleport.yaml` et démarre le service.

```bash title="Exemple de commande générée par l'assistant"
sudo bash -c "$(curl -fsSL https://teleport.ecocert.fr/scripts/<token>/install-node.sh)"
```

- `curl -fsSL` : Télécharge le script d'installation officiel généré par votre bastion Teleport.
- `sudo bash -c` : Exécute le script avec les privilèges administrateur pour installer et démarrer l'agent.

## 5. Vérification et validation {#5-verification-et-validation}

5.1. **Vérifier l'état local du service.** Contrôlez sur le serveur Debian que l'agent fonctionne sans erreur.

```bash title="Contrôle du statut systemd"
sudo systemctl status teleport --no-pager
```

- `systemctl status` : Vérifie que le service est à l'état `active (running)`.

5.2. **Valider la connexion depuis l'interface Web.** Retournez dans la Web UI de Teleport, vérifiez que le serveur apparaît bien dans la liste des ressources avec les labels `service: debian` et `environnement: prd` (ou `dev`), puis testez l'ouverture d'une session SSH nominative via **Connect**.

![Serveur Debian visible et accessible dans Teleport Web UI](./assets/integration-serveur-debian-teleport/03-capture-teleport-validation-node.png)
