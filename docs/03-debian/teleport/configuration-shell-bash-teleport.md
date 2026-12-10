---
description: Procédure de configuration de Bash comme shell par défaut pour les comptes éphémères créés par Teleport sur Debian.
---

# Configuration du shell Bash par défaut pour les comptes Teleport (Debian)

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] "Informations"
>
> - **Auteur :** Louis MEDO
> - **Date :** 01/12/2026
> - **Domaine :** Debian

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Prérequis](#3-prerequis)
- [4. Configuration du shell par défaut sur Debian](#4-configuration-du-shell-par-defaut-sur-debian)
- [5. Vérification](#5-verification)

## 2. Contexte

Lorsque Teleport provisionne automatiquement un compte Linux éphémère à la connexion (`create_host_user: true`), l'agent s'appuie sur l'utilitaire système `useradd`. Sur Debian, le shell par défaut attribué par `useradd` est `/bin/sh`, ce qui ouvre une session basique sans autocomplétion ni historique étendu.

Teleport ne permettant pas de définir le shell directement dans les rôles RBAC, cette procédure configure `/bin/bash` comme shell par défaut au niveau du système Debian pour tous les futurs comptes générés.

## 3. Prérequis {#3-prerequis}

| Élément | Valeur / Exigence |
| :--- | :--- |
| **Serveur cible** | Serveur Debian enregistré sur le bastion Teleport |
| **Privilèges** | Accès `root` ou `sudo` sur la machine cible |
| **Mode de compte** | Rôles Teleport configurés avec `create_host_user: true` |

> [!note] Portée de la modification
> Cette configuration s'applique uniquement aux **nouveaux** comptes créés après l'exécution de la commande. Avec l'option `create_host_user_mode: drop`, la prise en compte est immédiate dès la prochaine connexion SSH.

## 4. Configuration du shell par défaut sur Debian {#4-configuration-du-shell-par-defaut-sur-debian}

4.1. **Définir `/bin/bash` comme shell par défaut.** Exécutez la commande `useradd -D` sur le serveur Debian cible pour modifier la configuration par défaut stockée dans `/etc/default/useradd`.

```bash title="Modification du shell par défaut pour useradd"
sudo useradd -D -s /bin/bash
```

- `useradd -D` : Modifie les valeurs par défaut utilisées lors de la création de nouveaux utilisateurs (sans créer de compte).
- `-s /bin/bash` : Définit `/bin/bash` comme interpréteur de commandes par défaut.

4.2. **Contrôler la prise en compte dans la configuration système.** Vérifiez que le paramètre `SHELL` a bien été mis à jour.

```bash title="Vérification de la configuration useradd"
useradd -D | grep SHELL
```

- `grep SHELL` : Filtre la sortie pour afficher uniquement la ligne correspondant au shell par défaut (résultat attendu : `SHELL=/bin/bash`).

## 5. Vérification et validation {#5-verification}

5.1. **Ouvrir une nouvelle session SSH via Teleport.** Fermez votre session en cours (afin que Teleport supprime le compte éphémère si `create_host_user_mode: drop` est actif), puis reconnectez-vous au serveur Debian depuis la Web UI ou `tsh ssh`.

5.2. **Vérifier le shell actif dans la session.** Exécutez la commande suivante pour confirmer que la session démarre directement sous Bash.

```bash title="Vérification du shell actif"
echo $SHELL
```

- `echo $SHELL` : Affiche le chemin de l'interpréteur de commandes de la session en cours (résultat attendu : `/bin/bash`).
