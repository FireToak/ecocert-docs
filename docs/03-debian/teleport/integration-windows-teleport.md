---
description: Procédure d'enrôlement de serveurs Windows Active Directory avec ADCS séparé sur le bastion Teleport.
---

# Enrôlement de serveurs Windows (Active Directory) sur Teleport

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] "Informations"
>
> - **Auteur :** Louis MEDO
> - **Date :** 10/12/2026
> - **Domaine :** Debian

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Exportation de la CA Teleport](#3-exportation-de-la-ca-teleport)
- [4. Préparation de l'Active Directory (ADDS)](#4-preparation-de-lactive-directory-adds)
- [5. Exportation du certificat de l'autorité ADCS](#5-exportation-du-certificat-de-lautorite-adcs)
- [6. Configuration du Windows Desktop Service sur Debian](#6-configuration-du-windows-desktop-service-sur-debian)
- [7. Configuration RBAC et validation](#7-configuration-rbac-et-validation)

## 2. Contexte

Ce guide détaille l'intégration du service **Windows Desktop Service** de Teleport (hébergé sur Debian) avec un domaine Active Directory pour l'accès RDP sans mot de passe (authentification par carte à puce virtuelle / certificat éphémère).

Dans cette architecture, le rôle **ADCS** (Active Directory Certificate Services) est installé sur un serveur distinct du contrôleur de domaine (**ADDS**). Le script PowerShell d'installation automatique fourni par Teleport échouant dans cette topologie, la configuration s'effectue manuellement conformément à la documentation officielle.

> [!warning] Prérequis réseau et DNS
> Le bastion Teleport (Debian) doit impérativement résoudre le nom de domaine Active Directory (enregistrements DNS internes) et joindre les flux suivants :
>
> | Protocole | Port | Destination | Usage |
> | :--- | :--- | :--- | :--- |
> | `LDAPS` | `636/TCP` | Contrôleur de domaine (ADDS) | Découverte automatique des hôtes Windows |
> | `Kerberos` | `88/TCP` | Contrôleur de domaine (ADDS) | Authentification par certificat |
> | `RDP` | `3389/TCP` | Serveurs Windows cibles | Ouverture de session graphique |

## 3. Exportation de la CA Teleport

3.1. **Exporter le certificat de l'autorité utilisateur Teleport.** Sur le bastion Debian, générez le fichier `.cer` qui sera injecté dans l'Active Directory pour établir la relation de confiance.

```bash title="Bastion Debian - Export CA"
sudo tctl auth export --type=windows > teleport.cer
```

- `tctl auth export` : Commande d'administration Teleport permettant d'extraire les certificats du cluster.
- `--type=windows` : Formate le certificat de l'autorité utilisateur (User CA) au format compatible Windows/AD.
- `> teleport.cer` : Redirige la sortie vers un fichier local à transférer ensuite sur le contrôleur de domaine.

## 4. Préparation de l'Active Directory (ADDS) {#4-preparation-de-lactive-directory-adds}

4.1. **Créer le compte de service dédié et récupérer son SID.** Exécutez ces commandes PowerShell sur le contrôleur de domaine (ADDS) pour créer un compte à privilèges minimaux utilisé par Teleport pour les requêtes LDAP.

```powershell title="ADDS - Création du compte de service"
$Password = ConvertTo-SecureString "MotDePasseComplexe!2026" -AsPlainText -Force
New-ADUser -Name "svc-teleport" -SamAccountName "svc-teleport" -AccountPassword $Password -Enabled$true -PasswordNeverExpires $true -CannotChangePassword$true
Get-ADUser -Identity "svc-teleport" | Select-Object SID
```

- `New-ADUser` : Crée le compte Active Directory `svc-teleport`.
- `-PasswordNeverExpires $true` : Empêche l'expiration du mot de passe du compte de service.
- `Get-ADUser ... | Select-Object SID` : Affiche le Security Identifier (format `S-1-5-21-...`), obligatoire dans le fichier `teleport.yaml`.

4.2. **Publier la CA Teleport dans l'Active Directory.** Copiez le fichier `teleport.cer` sur le contrôleur de domaine et publiez-le dans les magasins de confiance du domaine.

```powershell title="ADDS - Publication de la CA Teleport"
certutil -dspublish -f ..\..\Certificats\teleport.cer RootCA
certutil -dspublish -f ..\..\Certificats\teleport.cer NTAuthCA
certutil -pulse
```

- `certutil -dspublish -f` : Publie le certificat dans la partition de configuration Active Directory en forçant l'écrasement si existant.
- `RootCA` : Ajoute Teleport aux autorités de certification racines de confiance du domaine.
- `NTAuthCA` : Autorise les certificats émis par Teleport à être utilisés pour l'authentification par carte à puce (Smart Card).
- `certutil -pulse` : Force la récupération immédiate des certificats depuis LDAP sans attendre le cycle de réplication.

4.3. **Autoriser `svc-teleport` à publier la CRL dans l'AD.** Teleport génère des certificats éphémères dont Windows vérifie la liste de révocation (CRL) dans l'annuaire. Sans droits sur le conteneur `CDP`, l'authentification par carte à puce échoue.

1. Sur le contrôleur de domaine (ADDS), ouvrez **Modification ADSI** en exécutant `adsiedit.msc`.
2. Faites un clic droit sur **Modification ADSI** > **Connexion...**, sélectionnez le contexte de nommage connu **Configuration**, puis validez par **OK**.
3. Déroulez l'arborescence : `CN=Configuration,DC=...` > `CN=Services` > `CN=Public Key Services` > **`CN=CDP`**.
4. Faites un clic droit sur **`CN=CDP`** > **Propriétés** > onglet **Sécurité** > **Avancé**.
5. Cliquez sur **Ajouter**, sélectionnez le principal **`svc-teleport`**, choisissez **S'applique à : Cet objet et tous les objets descendants**, puis cochez **Contrôle total**.
6. Validez toutes les fenêtres par **OK**.

4.4. **Configurer les stratégies de groupe (GPO).** Créez et liez deux GPO depuis la console *Gestion des stratégies de groupe* (`gpmc.msc`) :

- **GPO 1 — Durcissement du compte de service :**
  - Dans *Configuration ordinateur > Stratégies > Paramètres Windows > Paramètres de sécurité > Stratégies locales > Attribution des droits utilisateur*, ajoutez `svc-teleport` aux stratégies *Refuser l'ouverture de session locale* et *Refuser l'ouverture de session par les services Bureau à distance*.

![Durcissement du compte de service](./assets/integration-windows-teleport/01-durcissement-compte-service.png)

- **GPO 2 — Accès RDP, Smart Card et RemoteFX :**
  - **Accès RDP :** Activez *Configuration ordinateur > Stratégies > Modèles d'administration > Composants Windows > Services Bureau à distance > Hôte de session Bureau à distance > Connexions > Autoriser les utilisateurs à se connecter à distance*.
  - **Désactivation NLA (CredSSP) :** Désactivez *Configuration ordinateur > Stratégies > Modèles d'administration > Composants Windows > Services Bureau à distance > Hôte de session Bureau à distance > Sécurité > Exiger l'authentification des utilisateurs pour les connexions à distance en utilisant l'authentification au niveau du réseau*.
  - **Pare-feu Windows :** Autorisez le port TCP `3389` (règle entrante restreinte à l'IP du bastion Teleport) dans *Configuration ordinateur > Stratégies > Paramètres Windows > Paramètres de sécurité > Pare-feu Windows Defender avec fonctions avancées de sécurité > Règles de trafic entrant*.
  - **Autorité de certification :** Déployez `teleport.cer` dans *Configuration ordinateur > Stratégies > Paramètres Windows > Paramètres de sécurité > Stratégies de clé publique > Autorités de certification racines de confiance*.
  - **Service Carte à puce (Smart Card) :** Dans *Configuration ordinateur > Stratégies > Paramètres Windows > Paramètres de sécurité > Services système*, double-cliquez sur **Carte à puce** (*Smart Card*), cochez **Définir ce paramètre de stratégie**, sélectionnez **Automatique**, puis validez par **OK**.
  - **Codec RemoteFX :**
    1. Dans *Configuration ordinateur > Stratégies > Modèles d'administration > Composants Windows > Services Bureau à distance > Hôte de session Bureau à distance > Environnement de session à distance > RemoteFX pour Windows Server 2008 R2*, activez **Configurer RemoteFX** (*Configure RemoteFX*).
    2. Dans *Environnement de session à distance*, activez **Activer l'encodage RemoteFX pour les clients RemoteFX conçus pour Windows Server 2008 R2 SP1** (*Enable RemoteFX encoding for RemoteFX clients designed for Windows Server 2008 R2 SP1*).
    3. Dans *Environnement de session à distance*, activez **Limiter l'intensité de couleur maximale** (*Limit maximum color depth*) et sélectionnez **32 bits**.

4.5. **Forcer l'application des GPO sur les hôtes cibles.** Exécutez cette commande PowerShell sur les serveurs Windows concernés.

```powershell title="Serveurs Windows - Mise à jour GPO"
gpupdate.exe /force
```

- `gpupdate.exe /force` : Réapplique immédiatement l'ensemble des stratégies de groupe sans attendre le cycle de rafraîchissement AD.

## 5. Exportation du certificat de l'autorité ADCS {#5-exportation-du-certificat-de-lautorite-adcs}

> [!note] Serveur cible
> Cette commande peut être exécutée directement depuis le contrôleur de domaine (ADDS) en ciblant l'autorité ADCS distante via l'option `-config -`, ou localement sur le serveur ADCS.

5.1. **Exporter le certificat racine ADCS au format PEM.** Ce certificat permet au bastion Teleport de valider la connexion TLS (LDAPS) vers le contrôleur de domaine.

```powershell title="Export du certificat CA ADCS"
$WindowsDERFile = "$env:TEMP\windows.der"
$WindowsPEMFile = "$env:TEMP\windows.pem"
certutil -config - "-ca.cert" $WindowsDERFile
certutil -encode $WindowsDERFile$WindowsPEMFile
Get-Content $WindowsPEMFile
```

- `-config -` : Ouvre une fenêtre graphique listant les autorités de certification (ADCS) publiées dans l'Active Directory afin de sélectionner celle à exporter.
- `"-ca.cert"` : Télécharge le certificat de la CA sélectionnée au format binaire DER (les guillemets sont requis sous PowerShell).
- `-encode` : Convertit le fichier DER en format texte Base64 (PEM).
- `Get-Content` : Affiche le contenu du certificat dans le terminal.

## 6. Configuration du Windows Desktop Service sur Debian

6.1. **Installer le certificat ADCS dans le magasin de confiance Debian.** Enregistrez le certificat PEM récupéré à l'étape précédente avec l'extension `.crt`, puis mettez à jour les certificats système afin que Teleport fasse confiance à l'autorité ADCS pour le flux LDAPS.

```bash title="Bastion Debian - Installation du certificat ADCS"
sudoedit /usr/local/share/ca-certificates/adcs-ca.crt
# Coller le certificat PEM récupéré précédemment
sudo chmod 644 /usr/local/share/ca-certificates/adcs-ca.crt
sudo update-ca-certificates
```

- `sudoedit` : Édite le fichier de manière sécurisée avec les privilèges administrateur.
- `/usr/local/share/ca-certificates/adcs-ca.crt` : Emplacement standard Debian pour les CA locales (l'extension `.crt` est obligatoire pour la prise en compte).
- `chmod 644` : Garantit les droits de lecture au système et au démon `teleport`.
- `update-ca-certificates` : Régénère le magasin de certificats système (`/etc/ssl/certs/ca-certificates.crt`) en y incluant `adcs-ca.crt`.

6.2. **Configurer le service dans `/etc/teleport.yaml`.** Ajoutez le bloc `windows_desktop_service` sans écraser les sections existantes (`auth_service`, `proxy_service`, `ssh_service`).

```yaml title="/etc/teleport.yaml" hl_lines="1 5-8"
windows_desktop_service:
  enabled: yes
  listen_addr: 0.0.0.0:3028
  ldap:
    addr: "dc01.domaine.local:636"
    domain: "domaine.local"
    username: "DOMAINE\\svc-teleport"
    sid: "S-1-5-21-XXXXXXXXXX-XXXXXXXXXX-XXXXXXXXXX-XXXX"
  discovery:
    base_dn: "*"
```

- `listen_addr` : Adresse et port d'écoute interne du service Desktop (mode direct).
- `addr` : FQDN et port LDAPS (`636`) du contrôleur de domaine ADDS.
- `username` : Nom du compte de service au format `NETBIOS\compte`.
- `sid` : Identifiant de sécurité du compte `svc-teleport` récupéré à l'étape 4.1.
- `base_dn: "*"` : Active la découverte automatique de l'ensemble des machines Windows de l'annuaire.

6.3. **Redémarrer Teleport et vérifier la découverte ainsi que la publication CRL.** Appliquez la configuration et contrôlez les journaux système.

```bash title="Bastion Debian - Redémarrage et vérification des logs"
sudo systemctl restart teleport
sudo journalctl -u teleport -n 50 --no-pager
sudo journalctl -u teleport -n 100 --no-pager | grep -iE "crl|ldap|insufficient"
```

- `systemctl restart teleport` : Recharge le démon Teleport avec le nouveau service Windows Desktop.
- `journalctl -u teleport -n 50` : Affiche les 50 dernières lignes de logs pour confirmer la connexion LDAPS et l'enregistrement des hôtes Windows.
- `grep -iE "crl|ldap|insufficient"` : Vérifie l'absence d'erreur `Insufficient Access Rights` lors de la publication de la CRL (un sous-conteneur `CN=Teleport` doit apparaître dans `CN=CDP` après actualisation dans `adsiedit.msc`).

## 7. Configuration RBAC et validation

7.1. **Créer un rôle RBAC pour l'accès Windows.** Définissez un manifeste YAML limitant l'accès à une Unité d'Organisation (OU) spécifique selon le principe du moindre privilège.

**Exemple de configuration : [grp-admin-windows-prd.yaml](./assets/creation-groupe-teleport/grp-admin-windows-prd.yaml)**

- `windows_desktop_labels` : Filtre les machines autorisées via le label automatique `teleport.dev/ou`.
- `windows_desktop_logins` : Liste les comptes Windows autorisés à ouvrir une session RDP (incluant la variable dynamique liée à l'utilisateur Teleport).

7.2. **Appliquer le rôle dans le cluster.**

```bash title="Bastion Debian - Création du rôle"
sudo tctl create -f /etc/teleport/grp-admin-windows-prd.yaml --force
```

- `tctl create -f` : Importe la définition du rôle dans le backend Teleport.
- `--force` : Met à jour le rôle s'il existe déjà dans le cluster.

7.3. **Attribuer le rôle et tester la connexion.**

1. Dans l'interface Web Teleport, accédez à **Management > Users**, éditez votre utilisateur et associez-lui le rôle `grp-admin-windows-prd` ainsi que le **User Traits** : `windows_logins`:`louis.medo`.

![Configuration utilisateur](./assets/integration-windows-teleport/02-configuration-utilisateur.png)

2. Déconnectez-vous puis reconnectez-vous pour régénérer votre certificat de session.

3. Dans **Resources > Desktops**, cliquez sur **Connect** face à un serveur Windows découvert et sélectionnez le compte autorisé (`Administrateur` ou votre compte AD). La session RDP s'ouvre automatiquement sans saisie de mot de passe.
