---
description: Création, import et affectation du certificat du portail captif Stormshield SNS 4.8.15.
---

# Procédure — Certificat du portail captif Stormshield

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

> [!note] Informations
> **Auteur :** Amine KADA  
> **Date :** 10/12/2026  
> **Domaine :** PKI / Réseau / Stormshield SNS 4.8.15

## 1. Objectif et éléments utilisés

Installer un certificat serveur propre au portail captif, signé par `ECOCERT-CA`, indépendant du certificat HTTPS de GLPI. Le certificat public de la CA est déjà importé dans le Stormshield pour la confiance LDAPS ; sa clé privée reste sur AD CS.

| Élément | Valeur |
| --- | --- |
| Nom du portail et SAN DNS | `stormshield.ecocert4.fr` |
| Adresse du Stormshield | `192.168.14.254` |
| Réseau visiteurs | VLAN 81 — `192.168.4.96/27` |
| DNS observé depuis le Wi-Fi | `172.16.54.51` |
| Autorité | `ECOCERT-CA`, serveur `adcs.local.ecocert4.fr` — `10.0.84.2` |
| Modèle d'inscription | `ECOCERT-Serveurs-Web` : sujet fourni dans la demande, authentification serveur |

Contrôler que le DNS des visiteurs résout le nom vers l'adresse du portail et que les flux DNS et HTTPS sont autorisés avant authentification. Sauvegarder la configuration avant modification. Le réglage de redirection est global : vérifier son incidence sur les autres réseaux utilisant le portail.

## 2. Préparer la demande sur Windows

Sur le poste Windows d'administration, ouvrir `mmc` et ajouter **Certificats > Compte d'ordinateur > Ordinateur local**. Ne pas confondre ce magasin avec **Certificats (\\adcs.local.ecocert4.fr)**.

1. Clic droit sur **Personnel > Toutes les tâches > Opérations avancées > Créer une demande personnalisée**.
2. Sélectionner la stratégie d'inscription Active Directory, le modèle `ECOCERT-Serveurs-Web` et le format **PKCS #10**.
3. Dans **Détails > Propriétés > Objet**, ajouter le nom commun `stormshield.ecocert4.fr`, puis dans **Autre nom**, ajouter le type **DNS** avec la même valeur.
4. Dans **Clé privée > Options de clé**, utiliser une clé de 2048 bits et cocher **Permettre l'exportation de la clé privée**. Cette clé est celle du portail, jamais celle de la CA. Selon les paramètres du modèle, l'exportabilité peut nécessiter un ajustement ; vérifier le résultat effectif.
5. Valider et enregistrer la demande en **Base 64** sous `C:\Temp\stormshield.req`.

**Pourquoi ?** Le nom alternatif DNS lie le certificat à l'adresse utilisée par les visiteurs. La demande contient la clé publique ; la clé privée est générée sur l'ordinateur local et sera transférée au firewall dans un PFX protégé.

## 3. Délivrer et associer le certificat

Dans la console **Autorité de certification** connectée à `adcs.local.ecocert4.fr`, clic droit sur `ECOCERT-CA > Toutes les tâches > Soumettre une nouvelle demande`, puis sélectionner `C:\Temp\stormshield.req`. Enregistrer le certificat délivré sous `C:\Temp\stormshield.cer` et vérifier son sujet, son émetteur et son SAN.

Sur le même poste Windows, dans PowerShell administrateur :

```powershell
certreq -accept -machine 'C:\Temp\stormshield.cer'
```

Dans **Certificats (ordinateur local) > Personnel > Certificats**, actualiser puis vérifier la présence de `stormshield.ecocert4.fr` et sa clé privée associée. Lors de l'intervention, le certificat a été délivré par `ECOCERT-CA` et expirait le **09/12/2028**.

**Pourquoi ?** La signature atteste le nom demandé et `certreq -accept -machine` installe la réponse dans le contexte ordinateur associé à la demande. Le certificat seul ne permet pas au Stormshield de prouver son identité sans sa clé privée correspondante.

## 4. Exporter le certificat et sa clé

Sur le certificat du portail uniquement, clic droit **Toutes les tâches > Exporter** :

1. Choisir **Oui, exporter la clé privée** et le format **PKCS #12 (.PFX)**.
2. Ne pas cocher **Supprimer la clé privée si l'exportation réussit**.
3. Protéger l'export par un mot de passe ; ne pas documenter ce secret.
4. Enregistrer sous `C:\Temp\stormshield-portail.pfx` et confirmer la réussite.

Transférer le fichier par un canal maîtrisé vers le poste qui ouvre l'interface web SNS. Le PFX contient une clé privée : limiter son accès, le conserver dans une sauvegarde protégée si nécessaire et supprimer les copies temporaires après validation conformément à la politique locale. L'exportabilité augmente l'exposition de cette clé ; l'option consistant à créer la CSR directement sur le firewall évite son transfert.

## 5. Importer et affecter dans Stormshield

1. Dans **Configuration > Objets > Certificats et PKI**, choisir **Ajouter > Importer un fichier**.
2. Choisir le PFX et sélectionner explicitement le format **P12**. Saisir le mot de passe de l'export et sélectionner **Tous** pour importer le certificat et sa clé.
3. Laisser **Écraser le contenu existant dans la PKI** décoché, puis importer. Si le fichier n'est pas reconnu, vérifier d'abord que le format est bien **P12**, le mot de passe et l'intégrité de la copie. Si le sélecteur filtre l'extension `.pfx`, une copie renommée `.p12` conserve le format PKCS #12.
4. Vérifier l'identité `stormshield.ecocert4.fr` sous `ECOCERT-CA` et l'icône de clé.
5. Dans **Utilisateurs > Authentification > Portail captif > Serveur SSL**, sélectionner cette identité dans **Certificat (clé privée)**, puis **Appliquer**.

L'assistant **Ajouter > Identité serveur** demande une autorité capable de signer directement. Le certificat public de `ECOCERT-CA` présent sur SNS ne contient pas la clé privée de la CA ; ne pas importer cette dernière. [Stormshield — création d'une demande CSR](https://kb.stormshield.eu/en/network-security/sns-appliance/objects/certificates-and-pki/how-can-i-create-a-csr-certificate-signing-request).

## 6. Configurer la redirection et tester

Depuis le Wi-Fi visiteurs, vérifier avant la modification :

```bash
nslookup stormshield.ecocert4.fr
```

Résultat constaté : DNS `172.16.54.51`, réponse `192.168.14.254`.

Dans **Système > Configuration > Configuration générale > Configuration avancée > Portail captif**, choisir **Préciser un nom de domaine (FQDN)** et saisir `stormshield.ecocert4.fr`, puis appliquer. L'ancienne option utilisait l'adresse IP du firewall. Pour revenir en arrière en cas de problème, sélectionner à nouveau cette option puis appliquer ; cela peut réintroduire un avertissement de nom sur le certificat.

**Pourquoi ?** Le certificat porte le nom DNS et non l'adresse IP : la redirection doit employer ce même nom pour que le client puisse le comparer au SAN. Le DNS doit donc fonctionner avant l'authentification.

Tester avec une session visiteur non authentifiée : connexion au SSID, ouverture du portail, nom présenté, certificat et authentification. Une demande HTTP telle que `http://neverssl.com` peut servir de test manuel si la fenêtre automatique ne s'ouvre pas. L'ouverture automatique dépend du système client et n'est pas garantie.

### Résultats observés

- Identité importée avec clé dans SNS et sélectionnée pour le portail.
- Avant changement de nom, ouverture automatique et authentification réussie ; après changement, fenêtre de portail redirigée vers `stormshield.ecocert4.fr`.
- Sur le Mac de test, la fenêtre captive affichait encore que `ECOCERT-CA` n'était pas fiable : la confiance ajoutée dans Firefox ne prouve pas la confiance système macOS. Le test sans avertissement reste à réaliser après distribution de la racine publique à l'appareil.
- La confiance des appareils visiteurs personnels n'est pas acquise. Pour un portail destiné à ces appareils, étudier un certificat publiquement reconnu pour un nom de domaine maîtrisé, avec DNS et accès adaptés. Ne pas demander aux visiteurs d'ignorer systématiquement les alertes.
- Tester séparément l'authentification après la dernière modification, l'accès Internet, les autres interfaces utilisant le portail et le renouvellement.

[Stormshield — configuration du portail captif](https://documentation.stormshield.eu/SNS/v4/fr/Content/SSL_VPN_Administration/Configuring_authentication_captive_portal.htm).

Fiche de recette associée : [contrôles et résultats](recettes/recette-certificat-portail-visiteurs.md).
