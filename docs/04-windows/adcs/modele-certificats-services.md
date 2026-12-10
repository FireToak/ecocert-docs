---
description: Administration de l'autorité AD CS et création du modèle de certificats des services ECOCERT.
---

# Procédure — AD CS : modèle de certificats pour les services

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

> [!note] Informations
> **Auteur :** Amine KADA  
> **Date :** 10/12/2026  
> **Domaine :** Windows Server / Active Directory / PKI

## 1. Objectif

Créer et publier sur l'autorité d'entreprise `ECOCERT-CA` un modèle permettant de délivrer des certificats HTTPS distincts à GLPI et au portail Stormshield. Une même autorité signe les certificats, mais chaque service possède sa propre identité et sa propre clé privée. La compromission ou le renouvellement d'une clé de service ne nécessite donc pas de remplacer celle de l'autre service.

Cette fiche décrit la création et l'utilisation du modèle de services réalisées le 10/12/2026. Elle ne décrit pas l'installation initiale d'AD CS, ni un remplacement du certificat LDAPS du contrôleur de domaine.

## 2. Architecture et vocabulaire

| Élément | Valeur | Utilité |
| --- | --- | --- |
| Autorité de certification | `ECOCERT-CA` | Signe les certificats des services |
| Serveur AD CS | `adcs.local.ecocert4.fr` — `10.0.84.2/24` | Héberge l'autorité ; passerelle observée `10.0.84.254` |
| Contrôleur de domaine | `adecocert.local.ecocert4.fr` — `172.16.54.1` | Active Directory et DNS du domaine |
| Modèle | `ECOCERT-Serveurs-Web` | Définit les règles communes de délivrance |
| GLPI | `glpi.ecocert4.fr` — `172.16.54.40` | Certificat HTTPS propre à GLPI |
| Stormshield | `stormshield.ecocert4.fr` — `192.168.14.254` | Certificat HTTPS propre au portail captif |

Le **certificat public de la CA** permet aux clients de vérifier les certificats qu'elle a émis. La **clé privée de la CA** permet de les signer et reste protégée sur AD CS. Une **demande CSR** contient l'identité demandée et une clé publique ; le certificat délivré doit ensuite être associé à la clé privée correspondante du service.

Le certificat utilisé par le contrôleur de domaine pour **LDAPS** est une troisième identité distincte. La confiance LDAPS configurée sur GLPI et Stormshield signifie qu'ils font confiance à l'autorité qui signe le certificat du contrôleur ; cela ne signifie pas qu'ils doivent tous utiliser le même certificat serveur.

## 3. Accéder à l'autorité depuis Windows

Depuis un poste d'administration disposant des outils RSAT AD CS et des droits adaptés :

1. Ouvrir `mmc` via **Windows + R**.
2. Choisir **Fichier > Ajouter/Supprimer un composant logiciel enfichable > Autorité de certification > Ajouter**.
3. Sélectionner **Un autre ordinateur** et renseigner `adcs.local.ecocert4.fr`, puis valider.
4. Vérifier que l'arborescence affiche **ECOCERT-CA**, notamment **Certificats délivrés**, **Demandes en attente**, **Demandes ayant échoué** et **Modèles de certificats**.
5. Pour réutiliser cette configuration, enregistrer la console MMC avec **Fichier > Enregistrer sous**.

**Pourquoi ?** L'autorité est hébergée sur AD CS, pas sur le contrôleur de domaine. Une console qui cherche le service localement peut afficher `0x424 / ERROR_SERVICE_DOES_NOT_EXIST` sans que l'autorité distante soit désinstallée. En cas d'erreur RPC `1722`, vérifier le DNS, le réseau et les règles RPC avant toute réinstallation ; le port TCP 135 ne suffit pas à lui seul à établir que RPC fonctionnera de bout en bout.

## 4. Créer le modèle serveur Web

1. Ouvrir **Modèles de certificats** (`certtmpl.msc`) depuis un poste disposant des droits d'administration appropriés.
2. Repérer le modèle **Serveur Web**, faire un clic droit puis **Dupliquer le modèle**.
3. Dans **Général**, renseigner :
   - **Nom complet et nom du modèle** : `ECOCERT-Serveurs-Web` ;
   - **Validité** : deux ans ;
   - **Période de renouvellement** : six semaines.
4. Dans **Traitement de la demande**, conserver **Signature et chiffrement**. Lors de la création du modèle, l'option d'exportation de clé privée était décochée.
5. Dans **Chiffrement**, conserver une taille minimale de **2048 bits** et des fournisseurs compatibles avec les clients concernés.
6. Dans **Nom du sujet**, sélectionner **Fournir dans la demande** pour pouvoir renseigner le nom du service et son nom alternatif DNS.
7. Dans **Extensions > Stratégies d'application**, vérifier la présence de **Authentification du serveur**.
8. Dans **Sécurité**, vérifier que **Utilisateurs authentifiés** dispose de **Lecture** sans droit **Inscrire**. Les captures montrent que **Admins du domaine** disposait de **Lecture**, **Écriture** et **Inscrire**. Vérifier aussi les autres entrées et permissions effectives ; limiter l'inscription et la modification aux personnes autorisées.
9. Dans **Conditions d'émission**, constater que l'approbation du gestionnaire n'était pas cochée lors de la configuration observée. Sans approbation, une demande autorisée peut être délivrée automatiquement.
10. Valider le modèle.

**Pourquoi ces choix ?** L'usage « Authentification du serveur » correspond à la présentation d'un service HTTPS. Le nom DNS alternatif permet au navigateur de contrôler l'adresse réellement utilisée. L'option « Fournir dans la demande » est nécessaire ici car les noms de services sont saisis manuellement, mais elle impose de restreindre les droits d'inscription : une personne autorisée peut demander des noms arbitraires. Examiner les noms et adapter les conditions d'émission aux pratiques de l'organisation.

> [!important] Clé privée du portail
> Dans la demande personnalisée du portail sur l'ordinateur local, l'option **Permettre l'exportation de la clé privée** a été cochée ; l'export avec clé a ensuite été proposé. Ce réglage concerne la clé du portail. Il ne faut jamais exporter la clé privée d'`ECOCERT-CA` pour l'installer sur un service. Protéger et limiter les copies PFX.

## 5. Publier le modèle sur ECOCERT-CA

1. Dans la console de l'autorité distante, clic droit sur **Modèles de certificats**.
2. Choisir **Nouveau > Modèle de certificat à délivrer**.
3. Sélectionner `ECOCERT-Serveurs-Web` puis valider.
4. Vérifier que le modèle apparaît dans la liste des modèles délivrés par `ECOCERT-CA`, avec le rôle **Authentification du serveur**.

**Pourquoi ?** Créer un modèle dans Active Directory ne suffit pas : sa publication autorise l'autorité choisie à l'utiliser pour délivrer des certificats.

## 6. Soumettre et suivre les demandes

Chaque service utilise une demande distincte. Pour GLPI, la clé et la CSR sont créées sur Linux puis la CSR est soumise avec `certreq -submit`. Pour le portail Stormshield, une demande personnalisée est créée sur le poste Windows et soumise dans la console de l'autorité ; le certificat est ensuite associé à la clé locale avec `certreq -accept -machine` avant export PFX.

Dans la console de l'autorité :

- **Certificats délivrés** permet de retrouver les certificats émis et leurs identifiants de demande.
- **Demandes en attente** permet de consulter les demandes dont l'émission attend une action.
- **Demandes ayant échoué** permet d'examiner les refus et erreurs.

Contrôler le nom demandé, le SAN, l'émetteur, l'usage, la période de validité et l'association à la bonne clé avant l'installation sur un service. La signature par la CA ne configure pas automatiquement Apache ou le portail : l'affectation est réalisée sur chaque service.

## 7. Résultats et vérifications

| Contrôle | Constat issu de l'intervention |
| --- | --- |
| Autorité distante | `ECOCERT-CA` accessible depuis la console MMC après rétablissement signalé par l'utilisateur |
| Adresse AD CS | `10.0.84.2` confirmée dans l'annuaire et par `ipconfig` sur la VM |
| Service AD CS | `CertSvc` observé **Running** ; TCP 135 répondait en local |
| Modèle | `ECOCERT-Serveurs-Web` visible parmi les modèles publiés |
| GLPI | Certificat distinct délivré, installé et présenté par Apache ; accès Firefox vérifié après confiance dans la CA |
| Stormshield | Certificat distinct délivré, exporté avec sa clé et importé sur SNS ; redirection DNS observée |
| Clients visiteurs | La fenêtre macOS indiquait encore que `ECOCERT-CA` n'était pas fiable ; confiance client à traiter séparément |

Un incident de connectivité entre l'AD et l'autorité a été observé pendant l'intervention, puis l'utilisateur a indiqué que l'accès fonctionnait à nouveau. **La cause et la correction de cet incident n'ont pas été établies** ; ne pas documenter une modification réseau comme réalisée.

## 8. Procédures associées

- [Certificat HTTPS de GLPI](../../03-debian/glpi/certificat-https-glpi.md)
- [Certificat du portail captif Stormshield](../../02-reseau/pare-feu/certificat-portail-stormshield.md)
- [Microsoft — certreq](https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/certreq_1)
- [Microsoft — demandes de certificats AD CS](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/request-renew-certificates-certificates-mmc)

Fiche de recette associée : [contrôles et résultats](recette-modele-certificats-services.md).
