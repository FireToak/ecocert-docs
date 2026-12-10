---
description: Recette du certificat HTTPS propre au serveur GLPI.
---

# Fiche de recette — Certificat HTTPS GLPI

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

> [!note] Informations
> **Auteur :** Amine KADA  
> **Date des constats :** 10/12/2026  
> **Périmètre :** Apache et accès HTTPS de GLPI

## 1. Objectif

Vérifier que GLPI présente son propre certificat pour `glpi.ecocert4.fr`, que celui-ci correspond à sa clé privée et qu'un poste faisant confiance à `ECOCERT-CA` peut accéder au service.

**État général :** contrôles principaux constatés ; clients additionnels et renouvellement restent à tester.

## 2. Tests et résultats

| Réf. | Test / résultat attendu | Résultat constaté | Statut |
| --- | --- | --- | --- |
| GLPI-TLS-01 | `Resolve-DnsName glpi.ecocert4.fr` depuis Windows : résolution vers le serveur. | `172.16.54.40`. | Conforme |
| GLPI-TLS-02 | Examiner sujet, émetteur, validité et SAN du certificat. | `glpi.ecocert4.fr`, émetteur `ECOCERT-CA`, SAN DNS correct, expiration 09/12/2028. | Conforme |
| GLPI-TLS-03 | Comparer les empreintes des clés publiques du certificat et de la clé privée. | Deux empreintes SHA-256 identiques. | Conforme |
| GLPI-TLS-04 | `sudo apache2ctl configtest` : syntaxe valide. | `Syntax OK`. | Conforme |
| GLPI-TLS-05 | Vérifier le certificat effectivement présenté sur le port 443. | Nom, émetteur et SAN attendus affichés par `openssl s_client`. | Conforme |
| GLPI-TLS-06 | Accéder en HTTPS depuis Firefox après installation de la CA de confiance et suppression de l'exception. | Interface GLPI accessible sans l'indication précédente « Non sécurisé ». | Conforme |

## 3. Commandes de contrôle

Sur GLPI :

```bash
sudo apache2ctl configtest
openssl s_client -connect 127.0.0.1:443 -servername glpi.ecocert4.fr </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

La seconde commande affiche le certificat servi ; elle ne prouve pas à elle seule que la chaîne est reconnue. Depuis un client faisant confiance à la CA, vérifier également la chaîne et le nom sans désactiver la validation :

```bash
openssl s_client -connect glpi.ecocert4.fr:443 -servername glpi.ecocert4.fr -verify_hostname glpi.ecocert4.fr -verify_return_error -CAfile /chemin/vers/ECOCERT-CA.pem </dev/null
```

Adapter le chemin au certificat **public** de l'autorité. Résultat attendu : `Verify return code: 0 (ok)`. Cette vérification complémentaire n'a pas été montrée lors de l'intervention.

---

Procédure associée : [Certificat HTTPS de GLPI](certificat-https-glpi.md).
