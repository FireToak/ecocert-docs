---
description: Déploiement, configuration et utilisation du client Teleport (tsh) sur poste administrateur Debian.
---

# Installation et utilisation du client Teleport (tsh)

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
- [3. Prérequis et ajout du dépôt Teleport](#3-prerequis-et-ajout-du-depot-teleport)
- [4. Installation du client tsh](#4-installation-du-client-tsh)
- [5. Authentification et utilisation courante](#5-authentification-et-utilisation-courante)
- [6. Commandes essentielles](#6-commandes-essentielles)

## 2. Contexte

**Teleport (`tsh`)** est le client en ligne de commande permettant aux administrateurs d'accéder de manière sécurisée (Zero Trust) aux serveurs SSH, clusters Kubernetes, bases de données et applications internes de l'infrastructure. Il remplace les clés SSH statiques par des certificats éphémères délivrés par le serveur **Teleport Proxy** via le port `443/TCP` (HTTPS).

> [!warning] "Compatibilité de version"
> La version majeure du client `tsh` doit correspondre à la version majeure du cluster Teleport (ou être inférieure d'au maximum une version majeure).

## 3. Prérequis et ajout du dépôt Teleport

3.1. **Installer les dépendances nécessaires.** Met à jour l'index des paquets et installe `curl` et `gnupg` pour récupérer la clé GPG officielle.

```bash
sudo apt-get update && sudo apt-get install -y curl gnupg
```

- `apt-get update` : Actualise la liste des paquets disponibles.
- `apt-get install -y` : Installe les paquets sans demander de confirmation.
- `curl` / `gnupg` : Outils de téléchargement HTTP et de gestion des clés cryptographiques.

3.2. **Télécharger la clé GPG de Teleport.** Permet à APT de vérifier l'authenticité et l'intégrité des paquets téléchargés.

```bash
sudo curl https://apt.releases.teleport.dev/gpg \
  -o /usr/share/keyrings/teleport-archive-keyring.asc
```

- `-o` : Spécifie le chemin de destination du fichier téléchargé (`/usr/share/keyrings/`).

3.3. **Ajouter le dépôt APT officiel.** Détecte automatiquement la distribution et la version Debian en cours pour enregistrer la source du dépôt.

```bash title="Configuration du dépôt APT"
source /etc/os-release
echo "deb [signed-by=/usr/share/keyrings/teleport-archive-keyring.asc] \
https://apt.releases.teleport.dev/${ID?}${VERSION_CODENAME?} stable/v17" \
| sudo tee /etc/apt/sources.list.d/teleport.list > /dev/null
```

- `source /etc/os-release` : Charge les variables système (`ID` pour `debian`, `VERSION_CODENAME` pour `bookworm`, etc.).
- `signed-by=...` : Associe le dépôt à la clé GPG téléchargée précédemment.
- `stable/v17` : Canal de version majeure (à adapter selon la version de votre cluster).
- `tee ... > /dev/null` : Écrit le flux dans le fichier avec les droits `sudo` sans l'afficher dans le terminal.

## 4. Installation du client tsh

4.1. **Installer le paquet Teleport.** Actualise les dépôts et installe la suite cliente incluant le binaire `tsh`.

```bash title="Installation du paquet"
sudo apt-get update && sudo apt-get install -y teleport
```

- `teleport` : Paquet officiel contenant les binaires `tsh` (client), `tctl` (administration) et `teleport` (agent).

4.2. **Vérifier l'installation.** Contrôle que le binaire `tsh` est accessible dans le `PATH` et affiche sa version.

```bash title="Vérification de la version"
tsh version
```

- `version` : Affiche la version exacte du client installé.

## 5. Authentification et utilisation courante

5.1. **Se connecter au cluster Teleport.** Authentifie l'administrateur auprès du Proxy et génère un certificat éphémère local dans `~/.tsh/`.

```bash title="Authentification au proxy"
tsh login --proxy=teleport.exemple.com:443 --user=admin
```

- `--proxy` : Adresse FQDN et port du serveur Teleport Proxy.
- `--user` : Nom d'utilisateur Teleport (optionnel si identique à l'utilisateur Linux local ou géré par SSO).

> [!tip] "Authentification SSO"
> Si l'infrastructure utilise un fournisseur d'identité (OIDC, SAML, GitHub), ajoutez `--auth=<nom_connecteur>` pour ouvrir automatiquement le navigateur.

5.2. **Lister les nœuds disponibles.** Affiche les serveurs accessibles avec leurs labels et identifiants.

```bash
tsh ls
```

- `ls` : Liste les machines enregistrées sur le cluster auxquelles votre rôle donne accès.

5.3. **Ouvrir une session SSH.** Établit une connexion sécurisée vers un serveur cible.

```bash
tsh ssh root@serveur-web-01
```

- `ssh` : Initie une session interactive via le proxy Teleport.
- `root@serveur-web-01` : Utilisateur système distant suivi du nom d'hôte ou de l'IP du nœud.

5.4. **Transférer un fichier (SCP).** Copie un fichier local vers un serveur distant via le tunnel Teleport.

```bash
tsh scp ./config.yaml root@serveur-web-01:/etc/app/
```

- `scp` : Utilise le protocole de copie sécurisée encapsulé par Teleport.

5.5. **Se déconnecter.** Révoque et supprime les certificats locaux stockés sur le poste.

```bash
tsh logout
```

- `logout` : Nettoie les jetons de session actifs pour sécuriser le poste.

## 6. Commandes essentielles

| Commande | Description |
| :------- | :---------- |
| `tsh status` | Affiche le profil actif, les rôles et l'expiration du certificat |
| `tsh ls env=prod` | Filtre les serveurs par label (ex: environnement de production) |
| `tsh ssh -A user@node` | Active le transfert d'agent SSH (*Agent Forwarding*) |
| `tsh kube ls` | Liste les clusters Kubernetes disponibles |
| `tsh kube login <cluster>` | Configure le fichier `kubeconfig` pour un cluster donné |
| `tsh db ls` | Liste les bases de données enregistrées |
| `tsh config` | Génère une configuration compatible OpenSSH (`~/.ssh/config`) |
