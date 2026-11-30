---
description: Procédure générique de création et gestion des rôles (groupes utilisateurs) RBAC sur Teleport via interface graphique et fichiers YAML.
---

# Gestion des groupes utilisateurs (Rôles RBAC) sur Teleport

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
- [3. Matrice des labels et profils](#3-matrice-des-labels-et-profils)
- [4. Création des groupes via l'interface graphique (Web UI)](#4-creation-des-groupes-via-linterface-graphique-web-ui)
- [5. Création des groupes via fichiers YAML (IaC)](#5-creation-des-groupes-via-fichiers-yaml-iac)
- [6. Vérification et validation](#6-verification-et-validation)

## 2. Contexte

Teleport centralise les accès aux ressources de l'infrastructure (serveurs Linux Debian et Windows) en appliquant le principe du moindre privilège. Dans Teleport, la notion de **groupe utilisateur** est implémentée par les **Rôles (RBAC)**.

Un rôle associe des utilisateurs à des ressources cibles en filtrant dynamiquement sur leurs **labels** (`service` et `environnement`) et en utilisant leurs comptes nominatifs (`{{internal.logins}}`). Sur Debian, Teleport provisionne automatiquement des comptes Linux éphémères (`create_host_user`) avec leurs droits `sudo` associés, garantissant une traçabilité individuelle sans compte générique partagé. Cette procédure couvre la création générique de ces rôles via l'interface Web ainsi que leur déploiement déclaratif en YAML via l'outil CLI `tctl`.

## 3. Matrice des labels et profils

L'attribution des droits s'appuie sur la convention de nommage suivante, appliquée à l'ensemble des nœuds enregistrés dans le cluster Teleport.

| Type | Clé / Profil | Valeurs / Périmètre |
| :--- | :--- | :--- |
| **Label** | `service` | `windows`, `debian` |
| **Label** | `environnement` | `prd`, `dev` |
| **Profil** | `admin` | Administration complète (`sudo` / `NOPASSWD: ALL` sur Debian, droits AD Admin sur Windows) |
| **Profil** | `tech` | Technicien (groupes `adm`, `systemd-journal`, `systemctl`/`journalctl` sur Debian, droits AD Tech sur Windows) |
| **Profil** | `audit` | Audit / Lecture seule (`adm`, `systemd-journal` sur Debian, restrictions de session RDP sur Windows) |

> [!warning] Sensibilité à la casse
> Les noms de comptes nominatifs (`{{internal.logins}}`) et les valeurs de labels (`service`, `environnement`) sont sensibles à la casse. Toute erreur empêchera l'ouverture de session SSH/RDP.

## 4. Création des groupes via l'interface graphique (Web UI) {#4-creation-des-groupes-via-linterface-graphique-web-ui}

4.1. **Accéder au menu de gestion des rôles.** Connectez-vous à l'interface Web de Teleport avec un compte disposant du rôle `editor` ou `access`. Dans le menu latéral gauche, naviguez vers **Zero Trust Access** > **Roles**.

![Menu Roles dans Teleport Web UI](./assets/creation-groupe-teleport/01-capture-teleport-menu-roles.png)

4.2. **Initialiser un nouveau rôle.** Cliquez sur le bouton **Create New Role** en haut à droite de l'écran. L'éditeur YAML intégré s'ouvre avec un modèle par défaut.

![Bouton Create New Role](./assets/creation-groupe-teleport/02-capture-teleport-create-role.png)

4.3. **Configurer le manifeste du rôle.** Remplacez le contenu par défaut en adaptant le nom du rôle (`metadata.name`), les options de provisionnement de compte, les droits (`host_groups`, `host_sudoers`) et les filtres de labels (`node_labels` ou `windows_desktop_labels`).

```yaml title="Exemple : Rôle Administrateur Debian (Prd)"
kind: role
version: v8
metadata:
  name: grp-admin-debian-prd
spec:
  options:
    create_host_user: true
    create_host_user_mode: drop
  allow:
    logins:
      - "{{internal.logins}}"
    host_groups:
      - "sudo"
    host_sudoers:
      - "ALL=(ALL) NOPASSWD: ALL"
    node_labels:
      service: "debian"
      environnement: "prd"
```

![Édition YAML dans la Web UI](./assets/creation-groupe-teleport/03-capture-teleport-creation-teleport.png)

4.4. **Enregistrer le rôle.** Cliquez sur **Create Role** pour appliquer immédiatement la configuration sur le cluster.

4.5. **Assigner le rôle à un utilisateur.** Naviguez vers **Zero Trust Access** > **Users**, cliquez sur **Options** > **Edit** sur l'utilisateur cible, puis ajoutez le rôle nouvellement créé dans la liste des rôles assignés.

![Assignation du rôle à un utilisateur (Accès)](./assets/creation-groupe-teleport/04-capture-teleport-assign-user.png)

![Assignation du rôle à un utilisateur](./assets/creation-groupe-teleport/05-capture-teleport-assign-user-role.png)

## 5. Création des groupes via fichiers YAML (IaC) {#5-creation-des-groupes-via-fichiers-yaml-iac}

Cette méthode est recommandée pour la mise en production afin de versionner les règles RBAC dans un dépôt Git et garantir l'idempotence des déploiements.

> [!note] Fichiers de configuration YAML
>
> **Debian :**
>
> - [Télécharger / Consulter : `grp-admin-debian-prd`](./assets/creation-groupe-teleport/grp-admin-debian-prd.yaml)
> - [Télécharger / Consulter : `grp-tech-debian-prd`](./assets/creation-groupe-teleport/grp-tech-debian-prd.yaml)
> - [Télécharger / Consulter : `grp-audit-debian-prd`](./assets/creation-groupe-teleport/grp-audit-debian-prd.yaml)
>
> **Windows :**
>
> - [Télécharger / Consulter : `grp-admin-windows-prd`](./assets/creation-groupe-teleport/grp-admin-windows-prd.yaml)
> - [Télécharger / Consulter : `grp-tech-windows-prd`](./assets/creation-groupe-teleport/grp-tech-windows-prd.yaml)
> - [Télécharger / Consulter : `grp-audit-windows-prd`](./assets/creation-groupe-teleport/grp-audit-windows-prd.yaml)

5.1. **Préparer le manifeste YAML générique.** Créez un fichier `.yaml` décrivant le rôle. Pour les serveurs Debian, activez la création de comptes éphémères (`create_host_user`). Pour les serveurs Windows, utilisez `windows_desktop_logins` et `windows_desktop_labels`.

```yaml title="role-generique.yaml"
kind: role
version: v8
metadata:
  name: grp-<profil>-<service>-<env>
spec:
  options:
    # Création et suppression automatique du compte Linux à la volée (Debian)
    create_host_user: true
    create_host_user_mode: drop
  allow:
    # Compte nominatif pour Linux (SSH)
    logins:
      - "{{internal.logins}}"
    # Groupes et droits sudo attribués au compte éphémère (Debian)
    host_groups:
      - "sudo"
    host_sudoers:
      - "ALL=(ALL) NOPASSWD: ALL"
    # Compte AD nominatif pour Windows (RDP)
    windows_desktop_logins:
      - "{{internal.logins}}"
    # Filtrage par labels sur les nœuds SSH
    node_labels:
      service: "debian"
      environnement: "prd"
    # Filtrage par labels sur les hôtes Windows
    windows_desktop_labels:
      service: "windows"
      environnement: "prd"
```

- `metadata.name` : Nom unique du groupe/rôle dans Teleport.
- `create_host_user` / `create_host_user_mode: drop` : Crée le compte système Linux à la connexion SSH et le supprime automatiquement à la déconnexion.
- `logins` / `windows_desktop_logins` : Utilise la variable `{{internal.logins}}` pour injecter dynamiquement l'identifiant nominatif de l'utilisateur Teleport (ex. `louis.medo`).
- `host_groups` / `host_sudoers` : Définit les groupes Linux (`sudo`, `adm`, `systemd-journal`) et les règles `/etc/sudoers.d/` temporaires attribuées à l'utilisateur.
- `node_labels` / `windows_desktop_labels` : Paires clé/valeur déterminant l'accès aux machines cibles (utilisez `"*"` pour autoriser toutes les valeurs d'un label).

5.2. **Appliquer la configuration sur le cluster.** Déployez le ou les fichiers YAML depuis le serveur Auth Teleport (ou un poste administrateur authentifié) via la commande `tctl`.

```bash title="Déploiement d'un rôle YAML"
tctl create -f role-generique.yaml
```

- `create` : Crée ou met à jour une ressource Teleport à partir d'un manifeste.
- `-f` : Spécifie le chemin vers le fichier YAML à appliquer (ajoutez `--force` pour écraser un rôle existant sans erreur).

5.3. **Assigner le rôle à un utilisateur en ligne de commande.** Associez le rôle créé à un compte Teleport existant.

```bash
tctl users update <nom_utilisateur> --set-roles=grp-admin-debian-prd
```

- `users update` : Modifie les attributs d'un utilisateur existant.
- `--set-roles` : Définit la liste complète des rôles attribués (séparés par des virgules).

> [!warning] Écrasement des rôles existants
> L'option `--set-roles` remplace l'intégralité des rôles actuels de l'utilisateur. Pensez à inclure ses rôles précédents dans la liste séparée par des virgules.

## 6. Vérification et validation {#6-verification-et-validation}

6.1. **Lister les rôles déployés.** Vérifiez que le nouveau rôle est bien enregistré dans la base du serveur Auth.

```bash title="Vérification de la liste des rôles"
tctl get roles --format=text
```

- `get roles` : Récupère l'ensemble des objets de type `role` configurés sur le cluster.
- `--format=text` : Affiche le résultat sous forme de tableau synthétique.

6.2. **Inspecter un rôle spécifique.** Contrôlez la syntaxe et les règles effectivement appliquées.

```bash title="Inspection détaillée d'un rôle"
tctl get role/grp-admin-debian-prd
```

6.3. **Valider l'accès utilisateur.** Connectez-vous avec l'utilisateur de test (via Web UI ou `tsh login`) et vérifiez que seuls les serveurs correspondant aux labels `service` et `environnement` sont visibles, que son identifiant nominatif (`{{internal.logins}}`) est proposé à la connexion, et que les permissions (`sudo`, lecture des logs ou restrictions RDP) correspondent bien au profil attribué.
