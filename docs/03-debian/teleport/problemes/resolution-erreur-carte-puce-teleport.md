---
description: Résolution de l'erreur carte à puce Teleport RDP via la GPO GPO_Certutil_Pulse et procédure manuelle.
---

# Résolution de l'erreur carte à puce Teleport

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] Informations
>
> - **Auteur :** Louis MEDO
> - **Date :** 14/12/2026
> - **Domaine :** Teleport

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte et analyse du problème](#2-contexte-et-analyse-du-probleme)
- [3. Déploiement de la GPO `GPO_Certutil_Pulse`](#3-deploiement-de-la-gpo-gpo_certutil_pulse)
- [4. Résolution manuelle de l'incident](#4-resolution-manuelle-de-lincident)

## 2. Contexte et analyse du problème {#2-contexte-et-analyse-du-probleme}

Lors d'une connexion RDP vers un serveur Windows via le bastion **Teleport**, le message d'erreur suivant peut apparaître après un arrêt prolongé de l'infrastructure :

> [!warning] Message d'erreur Windows / KDC
> *« La connexion par carte à puce n'est pas prise en charge pour votre compte. »*

Ce message provient d'Active Directory (service KDC) et non de Teleport. Pour authentifier les utilisateurs en RDP sans mot de passe, Teleport émule une carte à puce à l'aide de certificats éphémères signés par sa propre autorité de certification (CA), préalablement publiée dans les magasins `RootCA` et `NTAuthCA` d'Active Directory.

Après plusieurs jours d'inactivité et un redémarrage à froid, deux mécanismes expliquent ce dysfonctionnement :

- **Échec de synchronisation du cache local au démarrage :** Windows ne lit pas les certificats en temps réel dans LDAP mais les met en cache localement via l'Auto-Enrollment (cycle de 8 heures par défaut). Si les serveurs membres démarrent avant que les services ADDS/LDAP du Contrôleur de Domaine ne soient prêts, leur magasin local `NTAuth` reste obsolète.
- **Renouvellement du certificat KDC :** Si le certificat d'authentification Kerberos du Contrôleur de Domaine a expiré durant l'arrêt, l'authentification par carte à puce est rejetée tant que l'Auto-Enrollment n'a pas déclenché son renouvellement.

> [!tip] Bonne pratique d'exploitation
> Lors d'un redémarrage complet de l'infrastructure, démarrez toujours le Contrôleur de Domaine en premier et attendez la disponibilité des services ADDS, DNS et LDAP avant de démarrer les serveurs membres et le service Teleport.

## 3. Déploiement de la GPO `GPO_Certutil_Pulse` {#3-deploiement-de-la-gpo-gpo_certutil_pulse}

Pour automatiser la resynchronisation des magasins de certificats après chaque démarrage sans intervention manuelle, une tâche planifiée est déployée par GPO.

> [!note] Pourquoi ne pas automatiser `certutil -dspublish` ?
> La publication dans l'AD est persistante et requiert des droits *Enterprise Admin*. Seule la commande `certutil -pulse` doit être automatisée sur les serveurs via le compte local `SYSTEM`.

3.1. **Création et liaison de la GPO.** Ouvrez la console de gestion des stratégies de groupe sur le Contrôleur de Domaine.

```powershell title="Console GPMC"
gpmc.msc
```

- `gpmc.msc` : Ouvre la console *Group Policy Management Console* permettant de créer, éditer et lier les GPO.

Créez une nouvelle GPO nommée **`GPO_Certutil_Pulse`** et liez-la aux Unités d'Organisation (OU) contenant vos serveurs Windows membres ainsi que vos Contrôleurs de Domaine.

3.2. **Configuration de la tâche planifiée.** Éditez la GPO **`GPO_Certutil_Pulse`** et naviguez vers :
`Configuration ordinateur > Préférences > Paramètres du Panneau de configuration > Tâches planifiées`.

Effectuez un clic droit > **Nouveau > Tâche planifiée (au moins Windows 7)**, puis appliquez les paramètres ci-dessous :

| Onglet | Paramètre | Valeur à configurer |
| :--- | :--- | :--- |
| **Général** | Action | `Mettre à jour` (idempotent : crée ou met à jour sans effacer l'historique) |
| **Général** | Nom | `Certutil -pulse` |
| **Général** | Compte utilisateur | `AUTORITE NT\Système` |
| **Général** | Options de sécurité | Cocher **Exécuter même si l'utilisateur n'est pas connecté** et **Exécuter avec les privilèges les plus élevés** |
| **Déclencheurs** | Type | **Au démarrage** |
| **Déclencheurs** | Paramètres avancés | Cocher **Différer la tâche pendant : 2 minutes** (laisse le temps au réseau et au DC de monter) |
| **Actions** | Programme/script | `certutil.exe` |
| **Actions** | Ajouter des arguments | `-pulse` |

3.3. **Application et validation de la GPO.** Sur un serveur Windows cible, forcez la récupération de la stratégie puis vérifiez la création et l'exécution de la tâche.

```powershell title="Application et vérification"
gpupdate /force
taskschd.msc
```

- `gpupdate /force` : Force le téléchargement et la réapplication immédiate de l'ensemble des GPO sur la machine.
- `taskschd.msc` : Ouvre le Planificateur de tâches Windows. Exécutez manuellement la tâche `Certutil -pulse` et vérifiez que la colonne *Résultat de la dernière exécution* affiche `0x0` (succès).

## 4. Résolution manuelle de l'incident {#4-resolution-manuelle-de-lincident}

Si l'erreur persiste malgré la GPO (par exemple après une régénération de la CA Teleport ou une restauration de snapshot du Contrôleur de Domaine), appliquez la procédure manuelle suivante.

4.1. **Republication de la CA Teleport dans Active Directory.** Sur le Contrôleur de Domaine, publiez de nouveau le certificat `teleport.cer` dans la partition de configuration AD et forcez l'Auto-Enrollment.

```powershell title="ADDS - Publication de la CA Teleport"
certutil -dspublish -f ..\..\Certificats\teleport.cer RootCA
certutil -dspublish -f ..\..\Certificats\teleport.cer NTAuthCA
certutil -pulse
```

- `certutil -dspublish -f` : Publie le certificat dans la partition de configuration Active Directory en forçant l'écrasement s'il existe déjà.
- `RootCA` : Ajoute la CA Teleport aux autorités de certification racines de confiance du domaine.
- `NTAuthCA` : Autorise les certificats émis par Teleport à être utilisés pour l'authentification par carte à puce (Smart Card).
- `certutil -pulse` : Force la récupération immédiate des certificats depuis LDAP et déclenche l'Auto-Enrollment sans attendre le cycle de 8 heures.

4.2. **Resynchronisation du magasin local sur les serveurs membres.** Sur chaque serveur Windows cible inaccessible en RDP, forcez la mise à jour du cache de certificats et des GPO.

```powershell title="Serveur membre - Rafraîchissement local"
certutil -pulse
gpupdate /force
certutil -viewstore -enterprise NTAuth
```

- `certutil -pulse` : Force la synchronisation immédiate du magasin de certificats local depuis Active Directory.
- `gpupdate /force` : Réapplique les stratégies de groupe liées aux certificats.
- `certutil -viewstore -enterprise NTAuth` : Ouvre le magasin local `NTAuth` afin de vérifier visuellement la présence du certificat CA de Teleport.
