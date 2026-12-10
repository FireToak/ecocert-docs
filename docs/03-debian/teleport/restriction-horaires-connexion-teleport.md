---
description: Procédure de restriction des horaires de connexion Teleport (8h-18h) via verrous RBAC et timer systemd.
---

# Restriction des horaires de connexion Teleport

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
- [4. Création du script de verrouillage](#4-creation-du-script-de-verrouillage)
- [5. Configuration du service et du timer systemd](#5-configuration-du-service-et-du-timer-systemd)
- [6. Activation et vérification](#6-activation-et-verification)

## 2. Contexte

Teleport ne dispose pas nativement de restriction par plage horaire fixe dans ses rôles RBAC. Pour limiter l'accès de certains rôles à la plage **08h00 – 18h00**, cette procédure déploie un **timer systemd** sur le serveur Auth Teleport.

Chaque jour à **18h00**, systemd exécute un script qui pose automatiquement un verrou (`tctl lock`) sur les rôles ciblés pour une durée de **14 heures** (`--ttl=14h`). Le verrou expire automatiquement à **08h00** le lendemain matin, sans intervention manuelle.

## 3. Prérequis {#3-prerequis}

| Élément | Valeur / Exigence |
| :--- | :--- |
| **Serveur cible** | Serveur hébergeant le service Auth Teleport (accès `tctl` local) |
| **Privilèges** | Accès `root` ou `sudo` |
| **Fuseau horaire** | Serveur configuré sur le bon fuseau (`Europe/Paris`) vérifiable via `timedatectl` |
| **Option RBAC (optionnel)** | Ajouter `lock: strict` dans `spec.options` des rôles concernés pour couper les sessions déjà actives à 18h00 |

> [!warning] Ne pas verrouiller le rôle administrateur
> N'ajoutez jamais les rôles d'administration d'urgence (`editor` ou `access`) dans la liste des rôles verrouillés afin de conserver un accès permanent au bastion en cas d'incident nocturne.

## 4. Création du script de verrouillage {#4-creation-du-script-de-verrouillage}

4.1. **Créer le script shell.** Créez le fichier `/usr/local/sbin/teleport-lock-hours.sh` listant les rôles à verrouiller chaque soir à 18h00.

```bash
sudoedit /usr/local/sbin/teleport-lock-hours.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

ROLES=(
  "grp-tech-debian-prd"
  "grp-audit-debian-prd"
  "grp-tech-windows-prd"
  "grp-audit-windows-prd"
)

for role in "${ROLES[@]}"; do
  /usr/local/bin/tctl lock \
    --role="${role}" \
    --ttl="14h" \
    --message="Accès autorisé uniquement de 08h00 à 18h00"
done
```

- `set -euo pipefail` : Arrête immédiatement le script en cas d'erreur ou de variable non définie.
- `ROLES=(...)` : Tableau listant les rôles RBAC soumis à la restriction horaire.
- `--role` : Cible le rôle Teleport à verrouiller.
- `--ttl="14h"` : Durée de validité du verrou (18h00 + 14h = levée automatique à 08h00).
- `--message` : Motif affiché à l'utilisateur s'il tente de se connecter en dehors de la plage autorisée.

> [!note] Chemin du binaire `tctl`
> Vérifiez le chemin exact de `tctl` avec la commande `which tctl` (généralement `/usr/local/bin/tctl` ou `/usr/bin/tctl`) et adaptez le script si nécessaire.

4.2. **Rendre le script exécutable.** Appliquez les permissions restrictives afin que seul `root` puisse le modifier ou l'exécuter.

```bash title="Application des permissions"
sudo chmod 700 /usr/local/sbin/teleport-lock-hours.sh
```

- `chmod 700` : Donne les droits lecture/écriture/exécution uniquement au propriétaire (`root`).

## 5. Configuration du service et du timer systemd {#5-configuration-du-service-et-du-timer-systemd}

5.1. **Créer l'unité de service.** Créez le fichier `/etc/systemd/system/teleport-lock-hours.service` chargé d'exécuter le script.

```bash
sudoedit /etc/systemd/system/teleport-lock-hours.service
```

```ini
[Unit]
Description=Verrouillage horaire des rôles Teleport (18h00 - 08h00)
After=teleport.service
Requires=teleport.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/teleport-lock-hours.sh
```

- `After=` / `Requires=` : Garantit que le service `teleport` est démarré avant l'exécution du script.
- `Type=oneshot` : Indique à systemd que le service exécute une tâche ponctuelle puis s'arrête.
- `ExecStart` : Chemin absolu du script à lancer.

5.2. **Créer le timer systemd.** Créez le fichier `/etc/systemd/system/teleport-lock-hours.timer` pour planifier l'exécution tous les jours à 18h00.

```bash
sudoedit /etc/systemd/system/teleport-lock-hours.timer
```

```ini
[Unit]
Description=Planification quotidienne du verrouillage Teleport à 18h00

[Timer]
OnCalendar=*-*-* 18:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

- `OnCalendar=*-*-* 18:00:00` : Déclenche le service chaque jour à 18h00 précises.
- `Persistent=true` : Rattrape l'exécution si le serveur était éteint à 18h00 et redémarre pendant la nuit.
- `WantedBy=timers.target` : Active automatiquement le timer au démarrage du système.

## 6. Activation et vérification {#6-activation-et-verification}

6.1. **Recharger systemd et activer le timer.** Prenez en compte les nouveaux fichiers d'unités et démarrez la planification.

```bash title="Activation du timer systemd"
sudo systemctl daemon-reload
sudo systemctl enable --now teleport-lock-hours.timer
```

- `daemon-reload` : Recharge la configuration de systemd pour détecter les nouveaux fichiers `.service` et `.timer`.
- `enable --now` : Active le timer au démarrage et le lance immédiatement.

6.2. **Vérifier la planification du timer.** Contrôlez que la prochaine exécution est bien prévue à `18:00:00`.

```bash title="Vérification de la prochaine exécution"
systemctl list-timers teleport-lock-hours.timer --no-pager
```

- `list-timers` : Affiche la date et l'heure exactes du prochain déclenchement (`NEXT`) et du dernier (`LAST`).

6.3. **Tester le verrouillage manuellement.** Exécutez le service une fois à blanc, vérifiez la création des verrous dans Teleport, puis supprimez les verrous de test.

```bash title="Test d'exécution et contrôle des verrous"
sudo systemctl start teleport-lock-hours.service
sudo tctl get locks
```

- `systemctl start` : Lance immédiatement le script sans attendre 18h00.
- `tctl get locks` : Liste les verrous actifs ainsi que leur identifiant (`metadata.name`) et leur date d'expiration.

6.4. **Supprimer un verrou (en cas de test ou d'urgence).** Pour débloquer immédiatement un rôle avant 08h00, supprimez le verrou correspondant à son identifiant.

```bash title="Suppression manuelle d'un verrou"
sudo tctl rm lock/<id_du_verrou>
```

- `tctl rm lock/<id>` : Supprime le verrou spécifié et rétablit immédiatement l'accès pour le rôle concerné.