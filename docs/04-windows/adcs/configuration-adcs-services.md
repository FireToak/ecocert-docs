---
description: Configuration, déploiement des modèles de certificats et intégration de l'autorité AD CS aux services de l'infrastructure ECOCERT.
---

# Configuration et intégration AD CS aux services

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] "Informations"
>
> - **Auteur :** Amine KADA
> - **Date :** 16/11/2026
> - **Domaine :** Windows Server 2025
> - **Composant :** Active Directory Certificate Services (AD CS)

---

<a id="1-sommaire"></a>
## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte et périmètre applicatif](#2-contexte-et-perimetre-applicatif)
- [3. Validation de la chaîne de certification et de la révocation](#3-validation-de-la-chaine-de-certification-et-de-la-revocation)
- [4. Déploiement du certificat LDAPS sur le contrôleur de domaine](#4-deploiement-du-certificat-ldaps-sur-le-controleur-de-domaine)
- [5. Inscription automatique des postes et serveurs par GPO](#5-inscription-automatique-des-postes-et-serveurs-par-gpo)
- [6. Intégration et confiance de la racine sur les services tiers](#6-integration-et-confiance-de-la-racine-sur-les-services-tiers)
- [7. Recette technique et exploitation](#7-recette-technique-et-exploitation)

<a id="2-contexte-et-perimetre-applicatif"></a>
## 2. Contexte et périmètre applicatif

L'autorité de certification d'entreprise **AD CS** (`ECOCERT-CA`) hébergée sur `ADCS` (`10.0.84.2`) fournit l'infrastructure à clés publiques (PKI) interne pour l'écosystème Windows et l'authentification sécurisée des services d'infrastructure.

Elle a pour rôles prioritaires :
1. La délivrance du certificat serveur **LDAPS (TCP 636)** pour le contrôleur de domaine `ADECOCERT`.
2. L'inscription et le renouvellement automatique des certificats d'ordinateurs (*Auto-enrollment*) via GPO pour l'ensemble des postes et serveurs membres du domaine.
3. La fourniture de l'ancre de confiance racine aux équipements tiers (serveur GLPI sous Debian et pare-feu Stormshield) pour valider les connexions chiffrées vers l'Active Directory.

| Équipement / Service | Rôle dans la PKI | Objectif et protocole |
| :--- | :--- | :--- |
| **ADECOCERT** (`172.16.54.1`) | Contrôleur de domaine | Certificat serveur d'annuaire pour **LDAPS (port 636)** |
| **Stormshield SNS** (`192.168.14.254`) | Pare-feu / Passerelle | Import de la racine `ECOCERT-CA` pour valider l'annuaire LDAPS du portail captif |
| **GLPIECOCERT** (`172.16.54.40`) | Gestion de parc (Debian) | Import de la racine dans le magasin système Linux pour la synchronisation LDAPS |
| **MDTECOCERT** (`172.16.54.4`) | Serveur de déploiement | Confiance de domaine pour la jonction et les requêtes LDAP sécurisées |
| **Parc Postes et Serveurs** | Machines clientes | Inscription automatique d'un certificat d'ordinateur pour l'authentification réseau |

> [!important] "Séparation des autorités PKI"
> La PKI **step-ca** (`pki.ecocert4.fr`) et l’autorité **AD CS** `ECOCERT-CA` sont distinctes. Step-ca fournit notamment les certificats ACME des services Linux/Web ; AD CS sert l’Active Directory et a aussi délivré les certificats HTTPS dédiés de `glpi.ecocert4.fr` et `stormshield.ecocert4.fr`. Déterminer l’autorité utilisée service par service avant toute modification ou renouvellement.

<a id="3-validation-de-la-chaine-de-certification-et-de-la-revocation"></a>
## 3. Validation de la chaîne de certification et de la révocation

3.1. **Vérification de la publication dans Active Directory.** Vérifier la présence de la racine sur les machines du domaine. Les magasins racine et NTAuth ont des rôles distincts ; leur contenu doit être vérifié séparément.

Sur une machine membre du domaine (ou sur le contrôleur de domaine) :

```powershell title="Console PowerShell - Vérification de la racine AD"
certutil -store -enterprise Root
certutil -store Root
```

- `certutil -store -enterprise Root` : Confirme la présence du certificat `ECOCERT-CA` dans le magasin d'entreprise répliqué par Active Directory.
- `certutil -store Root` : Vérifie la présence du certificat dans le magasin local des autorités racines de confiance.

3.2. **Contrôle des points de distribution de listes de révocation (CDP / AIA).** Depuis la console MMC **PKI d'entreprise** (`pkiview.msc`) sur un poste d'administration doté des RSAT :
- S'assurer que le statut de l'autorité `ECOCERT-CA`, des emplacements AIA (accès aux informations de l'autorité) et CDP (point de distribution de la liste de révocation) présente l'état **OK**.

<a id="4-deploiement-du-certificat-ldaps-sur-le-controleur-de-domaine"></a>
## 4. Déploiement du certificat LDAPS sur le contrôleur de domaine

4.1. **Publication du modèle de certificat pour contrôleur de domaine.**
Depuis ADECOCERT, installer `RSAT-ADCS`, ouvrir `certsrv.msc`, puis utiliser **Rediriger l’autorité de certification > Un autre ordinateur** et sélectionner `adcs.local.ecocert4.fr\ECOCERT-CA`. Sur le serveur `ADCS` ou via cette console distante :
1. Ouvrir la console **Autorité de certification** (`certsrv.msc`).
2. Vérifier les modèles déjà publiés ; si le modèle requis est absent, faire un clic droit sur **Modèles de certificats** > **Nouveau** > **Modèle de certificat à délivrer**.
3. Sélectionner le modèle **Contrôleur de domaine** (*Domain Controller*).
4. Ce modèle contient l'utilisation de clé améliorée (EKU) **Authentification du serveur** (`1.3.6.1.5.5.7.3.1`) et inscrit automatiquement le FQDN `adecocert.local.ecocert4.fr` dans le nom alternatif de sujet (*Subject Alternative Name - SAN*).

4.2. **Inscription du certificat sur ADECOCERT.**
Sur le contrôleur de domaine `ADECOCERT` :

```powershell title="Console PowerShell (ADECOCERT) - Inscription du certificat"
certutil -pulse
Get-ChildItem Cert:\LocalMachine\My | Select-Object Subject, Issuer, Thumbprint, NotAfter, HasPrivateKey | Format-List
Test-NetConnection adecocert.local.ecocert4.fr -Port 636
```

- `certutil -pulse` : Déclenche l'inscription immédiate des certificats en attente.
- `Get-ChildItem Cert:\LocalMachine\My` : Vérifie l'obtention du certificat émis par `ECOCERT-CA` avec sa clé privée associée (`HasPrivateKey=True`).
- `Test-NetConnection` : Confirme l'écoute effective du service d'annuaire sur le port TCP 636.

4.3. **Sélection du certificat LDAPS.** Sur ADECOCERT, comparer les certificats du magasin personnel. L'ancien certificat autosigné porte l'empreinte `C9A7EBFFF3B35BD4D447E1291BAA4209689EF76F` ; le certificat émis par `ECOCERT-CA` porte l'empreinte `5149047F8DE41D9AE974085CF43CE201731366E3`. Vérifier le nom DNS, l'usage Authentification du serveur et la clé privée avant de changer le certificat servi.

```powershell title="Console PowerShell (ADECOCERT) - Contrôle du certificat"
$empreinte = '5149047F8DE41D9AE974085CF43CE201731366E3'
$certificat = Get-Item "Cert:\LocalMachine\My\$empreinte"
$certificat | Format-List Subject, Issuer, Thumbprint, NotBefore, NotAfter, HasPrivateKey, DnsNameList, EnhancedKeyUsageList
```

Lorsque plusieurs certificats sont présents dans le magasin ordinateur, AD DS vérifie en priorité `NTDS\Personnel`. Sur ADECOCERT, ouvrir `mmc`, ajouter **Certificats > Compte de service > Ordinateur local > Services de domaine Active Directory**, puis contrôler `NTDS\Personnel`. L'import dans NTDS peut changer immédiatement le certificat LDAPS : installer au préalable la racine publique sur les clients, identifier leurs dépendances et prévoir un retour arrière.

Le certificat délivré est non exportable. Dans le cas ECOCERT, son entrée a été copiée du registre du magasin ordinateur vers le magasin NTDS sans exporter la clé privée. Cette méthode s'appuie sur le code communautaire [Posh-ACME.Deploy](https://www.powershellgallery.com/packages/Posh-ACME.Deploy/2.1.0/Content/Public%5CSet-ActiveDirectoryLDAPS.ps1), et non sur une procédure pas-à-pas Microsoft. Sur une nouvelle installation, adapter l'empreinte après contrôle ; ne jamais écraser une entrée existante ni supprimer d'autres certificats.

```powershell title="Console PowerShell (ADECOCERT) - Copie ciblée vers NTDS"
$empreinte = '5149047F8DE41D9AE974085CF43CE201731366E3'
$source = "HKLM:\SOFTWARE\Microsoft\SystemCertificates\My\Certificates\$empreinte"
$destination = 'HKLM:\SOFTWARE\Microsoft\Cryptography\Services\NTDS\SystemCertificates\My\Certificates'
if (-not (Test-Path $source)) { throw 'Certificat source introuvable.' }
if (Test-Path $destination) {
    if (@(Get-ChildItem $destination).Count -gt 0) { throw 'Le magasin NTDS contient déjà des entrées.' }
} else {
    New-Item -Path $destination -Force | Out-Null
}
Copy-Item -Path $source -Destination $destination -Recurse -ErrorAction Stop
Get-ChildItem $destination | Select-Object PSChildName
```

Dans MMC, actualiser `NTDS\Personnel`, ouvrir le certificat et vérifier que sa clé privée est associée. Si AD DS présente encore l'ancien certificat, actualiser sa sélection sur ADECOCERT, dans une console PowerShell administrateur :

```powershell title="Console PowerShell (ADECOCERT) - Actualisation LDAPS"
$rootDse = [ADSI]'LDAP://localhost/RootDSE'
$rootDse.Put('renewServerCertificate', 1)
$rootDse.SetInfo()
```

L'opération demande à AD DS de recharger les certificats sans redémarrage ; elle ne garantit pas la sélection correcte. Contrôler ensuite le certificat réellement présenté et les clients, et conserver l'ancien certificat pendant la transition. [Microsoft — sélection du certificat LDAPS](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/enable-ldap-over-ssl-3rd-certification-authority).

> [!warning] "Renouvellement du certificat LDAPS"
> Le certificat copié dans NTDS expire le 17/11/2027. L'inscription automatique dans le magasin ordinateur ne met pas nécessairement à jour la copie NTDS : surveiller l'expiration, prévoir une procédure de mise à jour du magasin NTDS et tester le renouvellement effectif.

4.4. **Vérification cryptographique de la session TLS LDAPS.**
Depuis une machine tierce du domaine (ex. `MDTECOCERT`), exécuter le script PowerShell d'analyse de la liaison chiffrée afin de vérifier le certificat réellement négocié :

```powershell title="Console PowerShell (MDTECOCERT) - Contrôle de la liaison TLS LDAPS"
$serveur = 'adecocert.local.ecocert4.fr'
$tcp = [System.Net.Sockets.TcpClient]::new()
try {
    $tcp.Connect($serveur, 636)
    $tls = [System.Net.Security.SslStream]::new($tcp.GetStream(), $false)
    try {
        $tls.AuthenticateAsClient($serveur)
        $cert = [System.Security.Cryptography.X509Certificates.X509Certificate2]::new($tls.RemoteCertificate)
        $cert | Format-List Subject, Issuer, Thumbprint, NotBefore, NotAfter
    } finally { $tls.Dispose() }
} finally { $tcp.Dispose() }
```

- **Critère de conformité :** `Issuer` doit renvoyer formellement `CN=ECOCERT-CA, DC=local, DC=ecocert4, DC=fr` et le `Subject` doit comporter `CN=adecocert.local.ecocert4.fr`.

<a id="5-inscription-automatique-des-postes-et-serveurs-par-gpo"></a>
## 5. Inscription automatique des postes et serveurs par GPO

5.1. **Création du modèle de certificat machine.**
Depuis la console **Modèles de certificats** (`certtmpl.msc`) :
1. Dupliquer le modèle standard **Ordinateur** (*Computer*).
2. Dans **Général**, définir le nom complet et le nom du modèle `ECOCERT-Machine-TLS`, avec une validité d’un an et une période de renouvellement de six semaines. Dans **Nom du sujet**, conserver la construction à partir d’Active Directory et cocher le nom DNS dans le nom de substitution.
3. Dans l'onglet **Sécurité**, accorder les autorisations **Lecture**, **Inscription** et **Inscription automatique** (*Autoenroll*) au groupe de machines cibles (ex. `Ordinateurs du domaine`).
4. Dans `certsrv.msc`, publier ce modèle sous **Modèles de certificats à délivrer**.

5.2. **Configuration de la stratégie de groupe (GPO).**
Dans la console **Gestion des stratégies de groupe** (`gpmc.msc`) sur le contrôleur de domaine :
1. Créer une nouvelle GPO nommée `GPO-ADCS-AutoEnrollment` liée à l'OU parente `OU=Ecocert,DC=local,DC=ecocert4,DC=fr` : elle couvre les ordinateurs des sous-OU, y compris les serveurs qui s'y trouvent. Les OU de postes sont placées sous chaque service, par exemple `OU=Postes,OU=RH,OU=Ecocert,DC=local,DC=ecocert4,DC=fr`.
2. Naviguer vers :
   `Configuration ordinateur > Stratégies > Paramètres Windows > Paramètres de sécurité > Stratégies de clé publique`.
3. Ouvrir la directive **Client des services de certificats - Inscription automatique** :
   - Configurer le modèle de configuration : **Activé**.
   - Cocher l'option : **Renouveler les certificats arrivés à expiration, mettre à jour les certificats en attente et supprimer les certificats révoqués**.
   - Cocher l'option : **Mettre à jour les certificats qui utilisent des modèles de certificats**.

5.3. **Validation sur un poste client de test.**
Sur une station cliente Windows membre du domaine :

```powershell title="Console PowerShell (Poste client)"
gpupdate /force
certutil -pulse
Get-ChildItem Cert:\LocalMachine\My | Select-Object Subject, Issuer, NotAfter, Thumbprint
```

- Le magasin personnel local (`Cert:\LocalMachine\My`) doit contenir un certificat valide délivré au nom de la machine par `ECOCERT-CA`.

<a id="6-integration-et-confiance-de-la-racine-sur-les-services-tiers"></a>
## 6. Intégration et confiance de la racine sur les services tiers

6.1. **Installation de la racine sur GLPI et configuration LDAPS.** Depuis PowerShell sur ADCS, transférer le certificat public DER vers GLPI :

```powershell title="Console PowerShell (ADCS) - Transfert du certificat public"
scp "C:\Windows\Temp\ECOCERT-CA.cer" etudiant@172.16.54.40:/home/etudiant/ECOCERT-CA.cer
```

Vérifier la clé d'hôte SSH lors de la première connexion. Sur GLPI, convertir le fichier DER en PEM et vérifier son empreinte avant l'installation :

```bash title="Terminal (GLPI) - Conversion et vérification"
openssl x509 -inform DER -in ~/ECOCERT-CA.cer -out ~/ECOCERT-CA.crt
openssl x509 -in ~/ECOCERT-CA.crt -noout -subject -issuer -fingerprint -sha1
```

L'empreinte de la racine ECOCERT-CA est `DC:B6:6D:6E:01:AB:AF:7E:EA:14:21:B2:89:0C:30:31:11:68:AE:EF`. Installer le certificat public PEM dans le magasin système, sans supprimer la racine step-ca existante :

```bash title="Terminal (GLPI) - Installation de la racine"
sudo install -m 0644 ~/ECOCERT-CA.crt /usr/local/share/ca-certificates/ecocert-adcs.crt
sudo update-ca-certificates
```

Dans GLPI, ouvrir **Configuration > Authentification > Annuaires LDAP**, sélectionner l'annuaire existant, renseigner `ldaps://adecocert.local.ecocert4.fr` et le port `636`. Conserver la base DN, le compte de liaison et son secret ; laisser l'option StartTLS désactivée pour une connexion LDAPS directe. Dans **Tester**, vérifier la connexion, le bind et la recherche. Le test TLS et les critères de recette figurent dans la [fiche de recette](recette-adcs.md).

6.2. **Import de la racine sur le pare-feu Stormshield SNS.**
Pour permettre au portail captif du pare-feu d'authentifier les visiteurs en LDAPS :
1. Se connecter à l'interface d'administration Stormshield (`https://192.168.14.254`).
2. Naviguer dans **Configuration > Objets > Certificats et PKI**.
3. Cliquer sur **Ajouter > Importer un certificat** et téléverser le certificat public `ECOCERT-CA.cer`.
4. Valider l'autorité comme **Autorité de certification de confiance**.

<a id="7-recette-technique-et-exploitation"></a>
## 7. Recette technique et exploitation

Les vérifications de l’autorité, de LDAPS, des postes et des applications sont détaillées dans la [fiche de recette AD CS](recette-adcs.md).

---

### Recommandations d'exploitation
- **Sauvegarde régulière :** Planifier la sauvegarde de la clé privée de la CA et de la base avec `Backup-CARoleService` à chaque modification structurelle.
- **Surveillance de la CRL :** Vérifier régulièrement la date d'expiration de la liste de révocation des certificats (CRL) pour éviter tout blocage des vérifications d'annuaire.

---

### Procédures associées
- [Installation de l'autorité de certification AD CS](installation-adcs.md)
- [Configuration du portail captif visiteurs Stormshield](../../02-reseau/pare-feu/configuration-portail-captif-stormshield.md)
