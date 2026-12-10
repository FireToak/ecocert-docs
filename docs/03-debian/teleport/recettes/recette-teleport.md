# Fiche recette - Validation de l'instance Teleport

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] "Informations"
>
> - **Auteur :** Louis MEDO
> - **Date :** 10/12/2026
> - **Domaine :** Cybersécurité

---

## 1. Contexte du test

Cette fiche valide le bon fonctionnement et la conformité du bastion **Teleport** (`bastion.ecocert4.fr`) déployé sur Debian dans l'infrastructure ECOCERT. Les tests couvrent l'état du démon système, le chiffrement TLS automatisé via Step-CA (ACME), la configuration RBAC (utilisateurs et rôles), la restriction horaire par timer systemd, ainsi que l'enrôlement des serveurs cibles Debian (SSH) et Windows (Active Directory / RDP).

> [!warning] Prérequis d'exécution
> Les commandes d'administration `tctl` et `systemctl` doivent être exécutées directement sur le serveur bastion Debian avec des privilèges `root` ou `sudo`.

## 2. Procédures de validation

### 2.1. État du service Teleport et version du binaire

**Objectif :** Vérifier que le démon Teleport est actif sans erreur et que la version déployée correspond au standard attendu (`v18.11.10`).

**Commande utilisée :**

```bash title="Contrôle du service et de la version"
sudo systemctl status teleport --no-pager && teleport version
```

- `systemctl status teleport` : Affiche l'état courant du service géré par systemd.
- `--no-pager` : Affiche la sortie directement dans le terminal sans ouvrir de lecteur paginé (`less`).
- `teleport version` : Affiche la version exacte du binaire installé ainsi que son commit Git.

**Résultat attendu :**

```text
● teleport.service - Teleport Service
     Active: active (running) since ...
Teleport v18.11.10 git:v18.11.10-0-g3e50964c go1.26.10
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.2. Écoute réseau et validité du certificat TLS (ACME Step-CA)

**Objectif :** Confirmer que Teleport écoute sur ses ports de service (`443` Proxy, `3025` Auth, `3028` Windows Desktop) et que le certificat HTTPS délivré par Step-CA est valide.

**Commande utilisée :**

```bash title="Vérification des sockets et du certificat HTTPS"
sudo ss -tulpn | grep teleport
curl -I https://bastion.ecocert4.fr
```

- `ss -tulpn` : Liste les sockets réseau ouverts (`-t` TCP, `-u` UDP, `-l` en écoute, `-p` processus associé, `-n` ports numériques).
- `grep teleport` : Filtre la sortie pour n'afficher que les ports utilisés par Teleport.
- `curl -I` : Effectue une requête HTTPS en récupérant uniquement les en-têtes HTTP (valide implicitement la chaîne de confiance TLS).

**Résultat attendu :**

```text
tcp   LISTEN 0  4096  *:443    *:*  users:(("teleport",...))
tcp   LISTEN 0  4096  *:3025   *:*  users:(("teleport",...))
tcp   LISTEN 0  4096  *:3028   *:*  users:(("teleport",...))

HTTP/2 200
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.3. Conformité des rôles RBAC et des utilisateurs

**Objectif :** Vérifier que les rôles métiers (`grp-<profil>-<service>-<env>`) et les comptes nominatifs (`prenom.nom`) avec leurs traits `logins` sont correctement enregistrés.

**Commande utilisée :**

```bash title="Contrôle RBAC et comptes locaux"
sudo tctl get roles --format=text
sudo tctl users ls
```

- `tctl get roles` : Récupère la liste des rôles RBAC configurés sur le cluster.
- `--format=text` : Formate la sortie en tableau lisible.
- `tctl users ls` : Liste les utilisateurs locaux, leurs rôles assignés et leurs logins système autorisés.

**Résultat attendu :**

```text
Role                     Allowed Logins         Node Labels
------------------------ ---------------------- ------------------------------
grp-admin-debian-prd     {{internal.logins}}    environnement=prd,service=debian
grp-tech-debian-prd      {{internal.logins}}    environnement=prd,service=debian
grp-audit-debian-prd     {{internal.logins}}    environnement=prd,service=debian

User        Roles                                           Logins
----------- ----------------------------------------------- -----------
louis.medo  grp-admin-debian-prd,grp-admin-windows-prd      louis.medo
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.4. Validation de la restriction horaire (08h00 – 18h00)

**Objectif :** S'assurer que le serveur est sur le bon fuseau horaire (`Europe/Paris`) et que le timer systemd de verrouillage quotidien à 18h00 est actif.

**Commande utilisée :**

```bash title="Vérification du fuseau horaire et du timer"
timedatectl | grep "Time zone"
systemctl list-timers teleport-lock-hours.timer --no-pager
sudo tctl get locks
```

- `timedatectl` : Affiche la configuration de l'horloge système et du fuseau horaire.
- `systemctl list-timers` : Vérifie l'activation du timer et la date de sa prochaine exécution (`NEXT`).
- `tctl get locks` : Liste les verrous RBAC actuellement actifs sur le cluster.

**Résultat attendu :**

```text
Time zone: Europe/Paris (CET, +0100)

NEXT                        LEFT       LAST PASSED UNIT                      ACTIVATES
Thu 2026-12-10 18:00:00 CET 6h left    -    -      teleport-lock-hours.timer teleport-lock-hours.service
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.5. Vérification de l'enrôlement des serveurs Debian (SSH)

**Objectif :** Confirmer que les serveurs Debian remontent bien dans le cluster via le tunnel inversé (443) avec les labels obligatoires (`service` et `environnement`).

**Commande utilisée :**

```bash title="Liste des nœuds SSH enregistrés"
sudo tctl nodes ls
```

- `tctl nodes ls` : Affiche tous les serveurs Linux connectés au cluster Teleport, leur adresse, leur ID et leurs labels associés.

**Résultat attendu :**

```text
Nodename        UUID                                 Address        Labels
--------------- ------------------------------------ -------------- --------------------------------
srv-deb-01      a1b2c3d4-...                         <- tunnel      environnement=prd,service=debian
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.6. Validation de l'intégration Windows Desktop Service (AD / LDAPS / CRL)

**Objectif :** Vérifier que la découverte LDAP des hôtes Windows fonctionne et que la publication de la liste de révocation (CRL) dans Active Directory ne génère aucune erreur de droits.

**Commande utilisée :**

```bash title="Contrôle des hôtes Windows et des logs CRL/LDAP"
sudo tctl desktop ls
sudo journalctl -u teleport -n 100 --no-pager | grep -iE "crl|ldap|insufficient"
```

- `tctl get desktops` : Liste les serveurs Windows découverts via LDAPS par le service Windows Desktop.
- `journalctl -u teleport -n 100` : Affiche les 100 dernières lignes de journaux du service Teleport.
- `grep -iE "crl|ldap|insufficient"` : Recherche sans distinction de casse (`-i`) les événements liés à LDAP, la CRL ou d'éventuelles erreurs `Insufficient Access Rights` (`-E` regex étendue).

**Résultat attendu :**

```text
Name             Address             Labels
---------------- ------------------- --------------------------------------
DC01             10.x.x.x:3389       teleport.dev/computer_name=DC01,...
```

> [!tip] Validation des logs CRL
> La commande `journalctl ... | grep` ne doit retourner **aucune** erreur `Insufficient Access Rights`.

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................
