---
description: Procédure générique de création, d'assignation de rôles et d'activation d'un utilisateur local sur Teleport via Web UI et CLI.
---

# Création et gestion d'un utilisateur sur Teleport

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
- [3. Convention de nommage et prérequis](#3-convention-de-nommage-et-prerequis)
- [4. Création d'un utilisateur via l'interface graphique (Web UI)](#4-creation-dun-utilisateur-via-linterface-graphique-web-ui)
- [5. Création d'un utilisateur via la ligne de commande (CLI `tctl`)](#5-creation-dun-utilisateur-via-la-ligne-de-commande-cli-tctl)
- [6. Activation du compte (Onboarding)](#6-activation-du-compte-onboarding)
- [7. Vérification et validation](#7-verification-et-validation)

## 2. Contexte

Teleport impose une authentification nominative et forte (mot de passe + MFA) pour chaque personne accédant aux ressources de l'infrastructure. Un compte utilisateur Teleport ne possède aucun droit par défaut : ses permissions d'accès (serveurs Debian, hôtes Windows) dépendent exclusivement des **rôles RBAC** qui lui sont assignés et de son identifiant nominatif (`logins`), injecté dynamiquement via la variable `{{internal.logins}}`.

Cette procédure détaille la création d'un utilisateur local via l'interface Web et via l'outil CLI `tctl`, ainsi que l'étape d'activation initiale du compte.

## 3. Convention de nommage et prérequis {#3-convention-de-nommage-et-prerequis}

Chaque utilisateur doit respecter la convention de nommage nominative suivante afin d'assurer la correspondance avec les comptes Active Directory (Windows) et les comptes Linux éphémères (Debian).

| Paramètre | Convention | Exemple |
| :--- | :--- | :--- |
| **Identifiant Teleport** | `prenom.nom` (minuscules, sans accents) | `louis.medo` |
| **Trait `logins`** | Identique à l'identifiant Teleport | `louis.medo` |
| **Rôles RBAC** | `grp-<profil>-<service>-<env>` | `grp-admin-debian-prd` |

> [!warning] Correspondance `logins` et Active Directory
> Le trait `logins` défini sur l'utilisateur Teleport doit correspondre **exactement** à son identifiant Active Directory (SAMAccountName) pour que la connexion RDP Windows fonctionne via `{{internal.logins}}`.

## 4. Création d'un utilisateur via l'interface graphique (Web UI) {#4-creation-dun-utilisateur-via-linterface-graphique-web-ui}

4.1. **Accéder au menu de gestion des utilisateurs.** Connectez-vous à l'interface Web de Teleport avec un compte disposant du rôle `editor`. Dans le menu latéral gauche, naviguez vers **Zero Trust Access** > **Users**.

![Menu Users dans Teleport Web UI](./assets/creation-utilisateur-teleport/01-capture-teleport-menu-users.png)

4.2. **Initialiser un nouvel utilisateur.** Cliquez sur le bouton **Create New User** en haut à droite de l'écran.

![Bouton Create New User](./assets/creation-utilisateur-teleport/02-capture-teleport-create-user.png)

4.3. **Renseigner l'identifiant et les rôles.** Saisissez le nom d'utilisateur au format `prenom.nom` (ex. `louis.medo`), puis sélectionnez un ou plusieurs rôles RBAC dans la liste déroulante (ex. `grp-admin-debian-prd`, `grp-admin-windows-prd`).

![Formulaire de création utilisateur](./assets/creation-utilisateur-teleport/03-capture-teleport-form-user.png)

4.4. **Générer le lien d'invitation.** Cliquez sur **Create User**. Teleport affiche une fenêtre contenant une URL d'invitation unique. Copiez ce lien pour le transmettre de manière sécurisée à l'utilisateur.

![Lien d'invitation généré](./assets/creation-utilisateur-teleport/04-capture-teleport-invite-link.png)

> [!note] Validité du lien d'invitation
> Le lien d'invitation généré par Teleport est à usage unique et expire automatiquement au bout d'une heure.

## 5. Création d'un utilisateur via la ligne de commande (CLI `tctl`) {#5-creation-dun-utilisateur-via-la-ligne-de-commande-cli-tctl}

Cette méthode est recommandée pour l'automatisation ou la création rapide depuis le serveur Auth Teleport.

5.1. **Créer l'utilisateur avec ses rôles et son login.** Exécutez la commande `tctl users add` en spécifiant les rôles RBAC et le trait `logins` qui sera injecté dans `{{internal.logins}}`.

```bash title="Création d'un utilisateur local Teleport"
tctl users add louis.medo \
  --roles=grp-admin-debian-prd,grp-admin-windows-prd \
  --logins=louis.medo
```

- `users add <nom>` : Crée le compte utilisateur dans la base du serveur Auth et génère un jeton d'invitation.
- `--roles` : Liste des rôles RBAC attribués à l'utilisateur (séparés par des virgules).
- `--logins` : Définit le ou les noms de comptes système autorisés pour la variable `{{internal.logins}}`.

5.2. **Récupérer le lien d'invitation.** La commande retourne directement dans le terminal l'URL d'activation complète à transmettre à l'utilisateur.

```text title="Exemple de sortie terminal"
User "louis.medo" has been created but requires a password. Share this URL with the user to complete user setup, link is valid for 1h:
https://teleport.ecocert.fr/web/invite/<token_unique>
```

5.3. **Réinitialiser un lien expiré (si nécessaire).** Si l'utilisateur n'a pas activé son compte dans le délai imparti, générez un nouveau lien sans recréer l'utilisateur.

```bash title="Regénération d'un lien d'activation"
tctl users reset louis.medo
```

- `users reset <nom>` : Invalide les anciens jetons et génère une nouvelle URL d'initialisation de mot de passe et MFA.

## 6. Activation du compte (Onboarding) {#6-activation-du-compte-onboarding}

6.1. **Ouvrir le lien d'invitation.** L'utilisateur ouvre l'URL transmise dans son navigateur Web et clique sur **Get Started**.

6.2. **Définir le mot de passe.** L'utilisateur saisit un mot de passe robuste conforme à la politique de sécurité interne.

![Configuration du mot de passe](./assets/creation-utilisateur-teleport/05-capture-teleport-onboarding-password.png)

6.3. **Configurer le second facteur (MFA).** L'utilisateur enregistre son dispositif d'authentification multifacteur (application TOTP comme Bitwarden/FreeOTP ou clé matérielle WebAuthn/FIDO2) en scannant le QR Code et en validant le code généré.

![Configuration du MFA](./assets/creation-utilisateur-teleport/06-capture-teleport-onboarding-mfa.png)

## 7. Vérification et validation {#7-verification-et-validation}

7.1. **Lister les utilisateurs enregistrés.** Vérifiez que le compte apparaît bien dans le cluster avec les bons rôles et le bon trait `logins`.

```bash title="Vérification de la liste des utilisateurs"
tctl users ls
```

- `users ls` : Affiche tous les utilisateurs locaux, leurs rôles assignés et leurs logins système autorisés.

7.2. **Valider l'accès aux ressources.** Connectez-vous avec le nouveau compte sur l'interface Web de Teleport et vérifiez :

- Que seules les machines correspondant aux rôles assignés sont visibles.
- Que l'identifiant nominatif (`louis.medo`) est bien proposé lors du clic sur **Connect**.
- Que l'ouverture de session SSH (avec création du compte éphémère) ou RDP aboutit sans erreur.
