---
description: Création et installation du certificat HTTPS propre à GLPI avec ECOCERT-CA.
---

# Procédure — Certificat HTTPS de GLPI

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

> [!note] Informations
> **Auteur :** Amine KADA  
> **Date :** 10/12/2026  
> **Domaine :** PKI / Debian / Apache

## 1. Objectif et prérequis

Attribuer à GLPI un certificat serveur et une clé privée distincts, signés par l'autorité interne `ECOCERT-CA`. Le certificat public de cette autorité reste commun aux services qui lui font confiance.

| Élément | Valeur |
| --- | --- |
| Serveur GLPI | `glpi.ecocert4.fr` — `172.16.54.40` |
| Autorité | `ECOCERT-CA` sur `adcs.local.ecocert4.fr` — `10.0.84.2` |
| Modèle | `ECOCERT-Serveurs-Web` |
| Serveur Web | Apache ; configuration HTTPS `default-ssl.conf` |
| Nom DNS du certificat | `glpi.ecocert4.fr` dans le sujet et le SAN |

Vérifier le DNS, l'accès à l'autorité et les droits d'inscription. Le certificat de l'autorité ne remplace pas un certificat d'identité de service. Sauvegarder la configuration et identifier les agents ou clients utilisant l'adresse IP avant la bascule.

## 2. Modèle AD CS

Depuis `certtmpl.msc`, dupliquer **Serveur Web**, nommer le modèle `ECOCERT-Serveurs-Web`, conserver **Fournir dans la demande** et l'usage **Authentification du serveur**, avec une clé d'au moins 2048 bits. La validité choisie est de deux ans. Restreindre les droits **Inscrire** aux administrateurs autorisés ; les utilisateurs authentifiés disposent uniquement de la lecture dans la configuration observée. Un sujet fourni dans la demande exige de contrôler les noms demandés.

Dans la console **Autorité de certification** reliée à `adcs.local.ecocert4.fr`, clic droit sur **Modèles de certificats > Nouveau > Modèle de certificat à délivrer**, puis publier le modèle. Vérifier sa présence dans la liste de l'autorité.

## 3. Créer la demande sur GLPI

La clé privée est générée sur GLPI et n'est pas transmise à l'autorité :

```bash
mkdir -p ~/demande-certificat-glpi
cd ~/demande-certificat-glpi
umask 077
openssl req -new -newkey rsa:2048 -nodes \
  -keyout glpi.key -out glpi.csr \
  -subj '/CN=glpi.ecocert4.fr' \
  -addext 'subjectAltName=DNS:glpi.ecocert4.fr'
openssl req -in glpi.csr -noout -subject -text | grep -A1 -E 'Subject:|Subject Alternative Name'
```

Contrôler le nom commun et `DNS:glpi.ecocert4.fr`. Protéger `glpi.key` ; transférer uniquement `glpi.csr` vers le poste Windows. Ne pas relancer la génération en écrasant une clé existante.

**Pourquoi ?** La CSR transporte la clé publique et le nom du service jusqu'à l'autorité. Le SAN DNS permet aux navigateurs de vérifier l'adresse utilisée, tandis que `umask 077` limite les droits des nouveaux fichiers contenant notamment la clé privée.

## 4. Faire signer la demande

Copier le contenu de `glpi.csr`, y compris ses lignes BEGIN et END, dans `C:\Temp\glpi.csr` sur le poste Windows. Dans PowerShell, avec un compte autorisé à inscrire le modèle :

```powershell
certreq -submit -config 'adcs.local.ecocert4.fr\ECOCERT-CA' -attrib 'CertificateTemplate:ECOCERT-Serveurs-Web' 'C:\Temp\glpi.csr' 'C:\Temp\glpi.cer'
```

Vérifier que la demande est délivrée. Lors de l'intervention, elle portait l'identifiant **7**. Transférer le certificat public vers GLPI au format PEM, sans réencoder un fichier déjà PEM. Si le transfert est réalisé par copier-coller, conserver exactement les lignes `BEGIN CERTIFICATE` et `END CERTIFICATE`.

Si un certificat PEM a été par erreur encodé une seconde fois avec `certutil -encode`, retirer une seule couche, comme lors de l'intervention :

```bash
sed '1d;$d' glpi.cer | openssl base64 -d -out glpi-corrige.cer
```

Cette correction concerne ce cas précis ; ne pas l'appliquer à un certificat PEM déjà lisible.

## 5. Vérifier et installer

Dans `~/demande-certificat-glpi`, contrôler les caractéristiques et comparer les empreintes des clés publiques :

```bash
openssl x509 -in glpi-corrige.cer -noout -subject -issuer -dates -ext subjectAltName
openssl x509 -in glpi-corrige.cer -pubkey -noout | openssl pkey -pubin -outform DER | openssl dgst -sha256
openssl pkey -in glpi.key -pubout -outform DER | openssl dgst -sha256
```

Les deux empreintes doivent être identiques. Vérifier également la chaîne vers la racine publique ECOCERT-CA de confiance avant déploiement.

**Pourquoi ?** Le serveur doit posséder la clé privée correspondant au certificat reçu. Comparer les empreintes des clés publiques permet de confirmer cette correspondance sans afficher la clé privée.

Installer les fichiers, après vérification que les destinations ne contiennent pas déjà des fichiers à préserver :

```bash
sudo install -m 644 glpi-corrige.cer /etc/ssl/certs/glpi-ecocert.crt
sudo install -m 600 glpi.key /etc/ssl/private/glpi-ecocert.key
sudo cp -n /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-available/default-ssl.conf.sauvegarde
```

Dans `/etc/apache2/sites-available/default-ssl.conf`, conserver le répertoire GLPI et définir :

```apache
ServerName glpi.ecocert4.fr
SSLCertificateFile /etc/ssl/certs/glpi-ecocert.crt
SSLCertificateKeyFile /etc/ssl/private/glpi-ecocert.key
```

Vérifier puis recharger uniquement si la syntaxe est valide :

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

En cas d'échec, ne pas recharger ; corriger ou restaurer la configuration sauvegardée et refaire `configtest`.

**Pourquoi ?** La sauvegarde facilite un retour arrière, et `configtest` permet de détecter une erreur de configuration avant de demander à Apache de la charger. La racine ECOCERT-CA doit être reconnue par chaque client pour qu'il valide le certificat sans exception.

## 6. Contrôles et exploitation

```bash
openssl s_client -connect 127.0.0.1:443 -servername glpi.ecocert4.fr </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

Lors de l'intervention : `Syntax OK`, certificat `glpi.ecocert4.fr` émis par `ECOCERT-CA`, clés correspondantes et GLPI accessible dans Firefox après ajout de l'autorité de confiance. Expiration observée : **09/12/2028**. Chaque poste doit faire confiance à la CA ; l'accès par IP ne correspond pas au SAN DNS. Vérifier séparément les agents et connexions existants utilisant une URL par IP. Surveiller le renouvellement et tester la chaîne de confiance.

Référence : [Microsoft — certreq](https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/certreq_1).

Fiche de recette associée : [contrôles et résultats](recette-certificat-https-glpi.md).
