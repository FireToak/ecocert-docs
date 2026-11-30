# Fiche de recette — Autorité AD CS et intégration LDAPS

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] "Informations"
>
> - **Auteur :** Amine KADA
> - **Date :** 17/11/2026
> - **Domaine :** Windows Server 2025 et services d'infrastructure

---

## 1. Contexte du test

La recette vérifie l'autorité `ECOCERT-CA` sur `ADCS` (`172.16.54.3`), le certificat LDAPS du contrôleur `ADECOCERT` (`172.16.54.1`), l'inscription des postes et la connexion GLPI (`172.16.54.40`). La racine AD CS possède l'empreinte `DCB66D6E01ABAF7EEA1421B2890C30311168AEEF`. Son certificat est différent du certificat serveur LDAPS et des certificats individuels des postes.

Les contrôles ci-dessous reproduisent les tests d'exploitation. Les constats du 17/11/2026 sont indiqués uniquement lorsqu'ils ont été observés ; les autres cases restent à compléter après exécution.

## 2. Procédures de validation

### 2.1. Service et réponse de l'autorité

**Objectif :** Vérifier que l'autorité démarre et répond.

Sur ADCS, dans PowerShell administrateur :

```powershell title="ADCS - Service et réponse"
Get-Service CertSvc
certutil -ping
```

- `Get-Service CertSvc` affiche l'état du service AD CS.
- `certutil -ping` contacte l'autorité configurée.

**Résultat attendu :** `Running` et commande `-ping` terminée correctement.

**Statut :** ☑ OK au 17/11/2026 ☐ KO

### 2.2. Certificat racine et clé privée de la CA

**Objectif :** Vérifier l'identité et la validité de la racine sur ADCS.

```powershell title="ADCS - Identité du certificat racine"
Get-ChildItem Cert:\LocalMachine\My |
    Where-Object { $_.Thumbprint -eq 'DCB66D6E01ABAF7EEA1421B2890C30311168AEEF' } |
    Format-List Subject, Issuer, Thumbprint, NotAfter, HasPrivateKey
```

- Le filtre sélectionne le certificat racine connu ; l'empreinte doit être réactualisée si la racine est renouvelée.
- `HasPrivateKey` confirme la présence de l'association à la clé privée, sans tester une restauration.

**Résultat attendu :** sujet et émetteur `ECOCERT-CA`, date valide, `HasPrivateKey : True`.

**Statut :** ☑ OK au 17/11/2026 ☐ KO

### 2.3. Confiance et points de publication

**Objectif :** Contrôler la confiance d'ADECOCERT et les points AIA/CDP.

Sur ADECOCERT, vérifier la racine dans `Cert:\LocalMachine\Root`, puis ouvrir `pkiview.msc` et développer `ECOCERT-CA`.

**Résultat attendu :** empreinte de la racine correspondante ; certificat, AIA, CDP et DeltaCRL à l'état `OK`.

**Statut :** ☑ OK au 17/11/2026 depuis ADECOCERT ☐ KO

Ce résultat ne prouve pas que les clients Linux ou les appliances accèdent aux points de révocation LDAP. Vérifier leurs capacités et accès séparément avant de considérer la révocation validée pour ces clients.

### 2.4. Certificat LDAPS sur ADECOCERT

**Objectif :** Vérifier l'identité du certificat serveur et l'association de sa clé.

Dans la console MMC sur ADECOCERT, ajouter **Certificats > Compte de service > Ordinateur local > Services de domaine Active Directory**, puis ouvrir **NTDS\\Personnel > Certificats**.

**Résultat attendu :** certificat délivré à `ADECOCERT.local.ecocert4.fr` par `ECOCERT-CA`, empreinte `5149047F8DE41D9AE974085CF43CE201731366E3`, clé privée présente. Ces valeurs identifient le certificat actuel et changeront lors de son renouvellement.

**Statut :** ☑ OK au 17/11/2026 ☐ KO

### 2.5. Liaison TLS depuis GLPI

**Objectif :** Vérifier le certificat effectivement présenté par LDAPS et sa validation depuis Debian.

```bash title="GLPI - Vérification TLS LDAPS"
openssl s_client -connect adecocert.local.ecocert4.fr:636 \
  -servername adecocert.local.ecocert4.fr \
  -verify_hostname adecocert.local.ecocert4.fr \
  -verify_return_error -CApath /etc/ssl/certs </dev/null
```

- `-connect` contacte le port LDAPS ; `-servername` transmet le nom du serveur.
- `-verify_hostname` vérifie le nom DNS ; `-verify_return_error` arrête la négociation si la validation échoue ; `-CApath` utilise les autorités de confiance système.

**Résultat attendu :** sujet ADECOCERT, émetteur ECOCERT-CA et `Verify return code: 0 (ok)`. Ce test ne vérifie ni le bind LDAP ni la révocation, sauf configuration explicite supplémentaire.

**Statut :** ☑ OK au 17/11/2026 depuis GLPI ☐ KO

### 2.6. GPO et certificat des postes

**Objectif :** Vérifier l'application de la GPO et la délivrance d'un certificat machine.

Sur un poste du domaine en PowerShell administrateur :

```powershell title="Poste client - GPO et certificats machine"
gpresult /scope computer /r
certutil -pulse
Get-ChildItem Cert:\LocalMachine\My |
    Where-Object { $_.Issuer -like '*ECOCERT-CA*' } |
    Format-List Subject, Issuer, Thumbprint, NotAfter, HasPrivateKey, DnsNameList
```

- `gpresult` affiche les GPO ordinateur appliquées ; `certutil -pulse` déclenche l'évaluation de l'inscription automatique.
- Le dernier bloc liste les certificats émis par l'autorité ; vérifier séparément le modèle dans les détails du certificat si plusieurs modèles existent.

**Résultat attendu :** `GPO-ADCS-AutoEnrollment` appliquée, certificat machine valide et clé privée présente.

**Statut :** ☑ OK sur les postes contrôlés selon retour utilisateur du 17/11/2026 ☐ KO

Le test confirme l'inscription initiale ; le renouvellement effectif et la couverture exhaustive de tous les postes restent à tester.

### 2.7. Authentification LDAPS de GLPI

**Objectif :** Vérifier la liaison à l'annuaire depuis GLPI.

Dans **GLPI > Configuration > Authentification > Annuaires LDAP > AD - ECOCERT4 > Tester**, lancer le test.

**Résultat attendu :** connexion TCP à `adecocert.local.ecocert4.fr:636`, URI valide, authentification bind réussie et recherche d'entrées réussie.

**Statut :** ☑ OK au 17/11/2026 : bind réussi et 50 entrées trouvées ☐ KO

Une ouverture de session avec un utilisateur AD permet de vérifier séparément le parcours utilisateur ; ce test n'est pas attesté par le seul test du connecteur.

### 2.8. Sauvegarde et restauration de la CA

**Objectif :** S'assurer que la base, la configuration et la clé privée peuvent être restaurées depuis une sauvegarde protégée sur un environnement isolé.

**Résultat attendu :** sauvegarde hors serveur, clé et secret protégés, restauration vérifiée et procédure consignée.

**Statut :** ☐ OK ☐ KO

### 2.9. Renouvellement LDAPS et Stormshield

**Objectif :** Vérifier le renouvellement effectif du certificat LDAPS dans le magasin NTDS et la confiance du pare-feu.

**Résultat attendu :** nouveau certificat valide effectivement présenté après renouvellement, chaîne vérifiée depuis les clients et connexion LDAPS du pare-feu réussie. Le certificat actuel expire le 17/11/2027 ; surveiller aussi les échéances de CRL.

**Statut :** ☐ OK ☐ KO

## 3. Procédures associées

- [Installation d'AD CS](installation-adcs.md)
- [Configuration et intégration AD CS](configuration-adcs-services.md)
- [Configuration du portail captif Stormshield](../../02-reseau/pare-feu/configuration-portail-captif-stormshield.md)
