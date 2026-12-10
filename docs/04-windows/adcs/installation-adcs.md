---
description: Configuration réseau, jonction au domaine et déploiement de l'autorité de certification racine d'entreprise AD CS ECOCERT sur Windows Server Core.
---

# Installation de l'autorité de certification AD CS

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] "Informations"
>
> - **Auteur :** Amine KADA
> - **Date :** 16/11/2026
> - **Domaine :** Windows Server 2025
> - **Système cible :** Windows Server 2025 Standard (Server Core)

---

<a id="1-sommaire"></a>
## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte et architecture](#2-contexte-et-architecture)
- [3. Configuration réseau et jonction au domaine](#3-configuration-reseau-et-jonction-au-domaine)
- [4. Installation et configuration du rôle AD CS](#4-installation-et-configuration-du-role-ad-cs)
- [5. Vérification opérationnelle et sauvegarde de l'autorité](#5-verification-operationnelle-et-sauvegarde-de-lautorite)
- [6. Procédures associées et références](#6-procedures-associees-et-references)

<a id="2-contexte-et-architecture"></a>
## 2. Contexte et architecture

Cette procédure détaille l'initialisation et le déploiement de l'Autorité de Certification d'Entreprise (**Active Directory Certificate Services - AD CS**) au sein du domaine `local.ecocert4.fr`. 

Hébergée sur le serveur **Windows Server 2025 Standard en mode Server Core** nommé `ADCS`, cette autorité de certification racine a pour vocation d'émettre les certificats internes du domaine : sécurisation des échanges d'annuaire (LDAPS port 636 pour GLPI et le portail captif Stormshield) et inscription automatique (*Auto-enrollment*) des certificats machines.

| Paramètre | Valeur | Description |
| :--- | :--- | :--- |
| **Nom d'hôte (NetBIOS / FQDN)** | `ADCS` / `adcs.local.ecocert4.fr` | Serveur dédié aux services de certificats |
| **Adresse IPv4 statique** | `10.0.84.2/24` | VLAN 84 PKI |
| **Passerelle par défaut** | `10.0.84.254` | SVI VLAN 84 sur le switch L3 Cisco (`ec-sw-c1`) |
| **Serveur DNS principal** | `172.16.54.1` | Contrôleur de domaine `ADECOCERT` |
| **Domaine Active Directory** | `local.ecocert4.fr` | Domaine racine de l'entreprise |
| **Contrôleur de domaine (DC)** | `adecocert.local.ecocert4.fr` (`172.16.54.1`) | Rôles AD DS et DNS intégrés |
| **Nom de l'Autorité (CA Name)** | `ECOCERT-CA` | Autorité Racine d'Entreprise en ligne (*Enterprise Root CA*) |

> [!warning] "Coexistence avec la PKI step-ca"
> L'infrastructure ECOCERT dispose également d'une autorité de certification distincte basée sur **step-ca** (`pki.ecocert4.fr`, VLAN 84). Les deux autorités sont distinctes : **step-ca** fournit notamment des certificats via ACME ; **AD CS** prend en charge le domaine Windows, LDAPS et des certificats de services. Les certificats HTTPS de GLPI et du portail Stormshield ont été délivrés par `ECOCERT-CA` le 10/12/2026. Vérifier l’autorité prévue pour chaque service avant son renouvellement.

Avant de débuter le déploiement, exécuter les vérifications préliminaires sur le contrôleur de domaine ou un poste d'administration :

```powershell title="Console PowerShell (Contrôleur de domaine ADECOCERT)"
certutil -config - -ping
certutil -viewstore -enterprise CA
```

- `certutil -config - -ping` : Vérifie si une autorité de certification d'entreprise est déjà publiée dans l'annuaire.
- `certutil -viewstore -enterprise CA` : Affiche le magasin des autorités de certification publiées dans Active Directory.

<a id="3-configuration-reseau-et-jonction-au-domaine"></a>
## 3. Configuration réseau et jonction au domaine

3.1. **Paramétrage de l'adressage IP statique et renommage.** Depuis l'interface d'administration textuelle `sconfig` sur le serveur `ADCS` :
1. Choisir l'option **8) Paramètres réseau**, sélectionner l'adaptateur réseau principal et configurer l'adresse IP statique :
   - Adresse IP : `10.0.84.2`
   - Masque de sous-réseau : `255.255.255.0`
   - Passerelle par défaut : `10.0.84.254`
   - Serveur DNS préféré : `172.16.54.1` (Contrôleur de domaine `ADECOCERT`). Laisser le DNS secondaire vide.
2. Revenir au menu principal, sélectionner l'option **2) Nom de l'ordinateur**, saisir `ADCS`, puis valider le redémarrage immédiat.

3.2. **Jonction au domaine Active Directory.** Après redémarrage du serveur :
1. Dans `sconfig`, sélectionner l'option **1) Domaine/groupe de travail**, puis choisir **D** (Domaine).
2. Saisir le domaine `local.ecocert4.fr` et renseigner les identifiants d'un compte administrateur du domaine habilité.
3. Valider le redémarrage du serveur.

3.3. **Validation de l'intégration au domaine.** Ouvrir PowerShell (Option 15) sur `ADCS` et exécuter le contrôle de connectivité :

```powershell title="Console PowerShell (ADCS) - Contrôle réseau et domaine"
hostname
Get-NetIPConfiguration
Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.local.ecocert4.fr
Test-NetConnection adecocert.local.ecocert4.fr -Port 389
w32tm /query /status
```

- `Get-CimInstance` : Confirme le nom d'hôte `ADCS`, le domaine `local.ecocert4.fr` et l'état `PartOfDomain=True`.
- `Resolve-DnsName` : Valide la résolution DNS des enregistrements de localisation de service SRV du contrôleur.
- `Test-NetConnection` : Confirme la connectivité réseau TCP sur le port 389 (LDAP) vers `ADECOCERT`.
- `w32tm /query /status` : S'assure que la synchronisation de l'horloge système avec le contrôleur de domaine est effective (élément critique pour la validité des certificats Kerberos et X.509).

<a id="4-installation-et-configuration-du-role-ad-cs"></a>
## 4. Installation et configuration du rôle AD CS

4.1. **Installation des composants de l'autorité de certification.** Ouvrir une session avec un compte membre des groupes **Administrateurs du domaine** et **Administrateurs de l'entreprise** (*Enterprise Admins*, requis pour la création d'une CA d'entreprise).

```powershell title="Console PowerShell (ADCS) - Installation du rôle"
Get-WindowsFeature ADCS-Cert-Authority
Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools
```

4.2. **Vérification du compte de configuration.** Sur `ADCS`, ouvrir une session de domaine disposant des droits d'administration de l'entreprise et ouvrir PowerShell en administrateur :

```powershell title="Console PowerShell (ADCS) - Vérification du compte"
whoami
whoami /groups
Test-ComputerSecureChannel
```

- `whoami` identifie la session ; `ECOCERT4\Administrateur` est un compte du domaine alors que `ADCS\Administrateur` est local.
- `whoami /groups` doit afficher le groupe **Administrateurs de l'entreprise** comme actif ; `Test-ComputerSecureChannel` doit renvoyer `True`.
- Une erreur `0x80072082` lors du choix d'une autorité d'entreprise peut résulter d'un compte sans les droits requis ou d'une jonction au domaine absente. Contrôler aussi `C:\Windows\certocm.log` et l'état éventuel d'une installation partielle avant une nouvelle tentative. Ne pas utiliser d'option d'écrasement.

4.3. **Déploiement de l'Autorité Racine d'Entreprise.** Initialiser l'autorité de certification avec une clé privée de 4096 bits et l'algorithme de hachage SHA-256 :

```powershell title="Console PowerShell (ADCS) - Déploiement de la CA ECOCERT"
Import-Module ADCSDeployment

Install-AdcsCertificationAuthority -CAType EnterpriseRootCA `
  -CACommonName "ECOCERT-CA" `
  -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" `
  -KeyLength 4096 `
  -HashAlgorithmName SHA256 `
  -ValidityPeriod Years `
  -ValidityPeriodUnits 10
```

> [!important] "Paramètres structurants de l'autorité"
> - **Type d'autorité :** `EnterpriseRootCA` (s'intègre à Active Directory et publie les informations de l'autorité dans l'annuaire).
> - **Fournisseur de chiffrement :** `RSA#Microsoft Software Key Storage Provider` (CNG moderne).
> - **Longueur de clé :** 4096 bits avec SHA-256, garantissant un haut niveau de robustesse.
> - **Durée de validité :** 10 ans.

Pour l'administration graphique à distance depuis un poste d'administration Windows ou un serveur relais avec interface graphique, utiliser les consoles MMC RSAT :
- **Autorité de certification :** `certsrv.msc`
- **Modèles de certificats :** `certtmpl.msc`
- **PKI d'entreprise :** `pkiview.msc`

<a id="5-verification-operationnelle-et-sauvegarde-de-lautorite"></a>
## 5. Vérification opérationnelle et sauvegarde de l'autorité

5.1. **Contrôle du service et export du certificat public.** S'assurer du bon fonctionnement du service `CertSvc` et exporter le certificat public de la racine :

```powershell title="Console PowerShell (ADCS) - Contrôle opérationnel"
Get-Service CertSvc
certutil -ping
$empreinte = "DCB66D6E01ABAF7EEA1421B2890C30311168AEEF"
$certificat = Get-Item "Cert:\LocalMachine\My\$empreinte"
Export-Certificate -Cert $certificat -FilePath "C:\Windows\Temp\ECOCERT-CA.cer" -NoClobber
certutil -getreg CA\CRLPublicationURLs
certutil -getreg CA\CACertPublicationURLs
```

```text title="Résultat attendu du service"
Status   Name      DisplayName
------   ----      -----------
Running  CertSvc   Services de certificats Active Directory
```

Vérifier l'empreinte numérique et les attributs du certificat public exporté :

```powershell title="Console PowerShell (ADCS) - Validation de l'empreinte"
Get-PfxCertificate C:\Windows\Temp\ECOCERT-CA.cer | Format-List Subject, Issuer, Thumbprint, NotBefore, NotAfter
```

- `Subject` et `Issuer` doivent afficher : `CN=ECOCERT-CA, DC=local, DC=ecocert4, DC=fr`.
- L’empreinte doit correspondre au certificat sélectionné : `DCB66D6E01ABAF7EEA1421B2890C30311168AEEF`.
- `-NoClobber` évite d’écraser un fichier existant ; si le fichier existe déjà, comparer son empreinte avant de le conserver ou de choisir un nouveau nom.
- L’export contient uniquement le certificat public. La sauvegarde de la clé privée est réalisée séparément.

5.2. **Sauvegarde de la clé privée et de la base de données.** Sauvegarder la base de données et la clé privée de l’autorité avec les outils AD CS :

```powershell title="Console PowerShell (ADCS) - Sauvegarde sécurisée de la CA"
New-Item -ItemType Directory -Path "C:\Sauvegardes\ADCS" -Force
Backup-CARoleService -Path "C:\Sauvegardes\ADCS" -Password (Read-Host -Prompt "Saisir le mot de passe de protection de la clé privée" -AsSecureString)
```

> [!caution] "Sécurité de la sauvegarde PKI"
> La sauvegarde générée dans `C:\Sauvegardes\ADCS` contient la clé privée de l'autorité racine chiffrée par le mot de passe saisi. Copier cette sauvegarde sur un support externe sécurisé et hors ligne. Un simple instantané de machine virtuelle ne constitue pas une sauvegarde cryptographique conforme.

<a id="6-procedures-associees-et-references"></a>
## 6. Procédures associées et références

6.1. **Continuité du déploiement.** Poursuivre avec la configuration des modèles de certificats et l'intégration aux services :
- [Configuration et intégration AD CS aux services](configuration-adcs-services.md)
- [Fiche de recette AD CS](recette-adcs.md)
- [Configuration du portail captif Stormshield avec LDAPS](../../02-reseau/pare-feu/configuration-portail-captif-stormshield.md)

6.2. **Documentation officielle Microsoft :**
- [Microsoft Learn — Installer l'Autorité de Certification AD CS](https://learn.microsoft.com/en-us/windows-server/networking/core-network-guide/cncg/server-certs/install-the-certification-authority)
- [Cmdlet Install-AdcsCertificationAuthority](https://learn.microsoft.com/en-us/powershell/module/adcsdeployment/install-adcscertificationauthority?view=windowsserver2025-ps)
