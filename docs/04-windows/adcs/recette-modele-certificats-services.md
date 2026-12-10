---
description: Recette complémentaire du modèle AD CS pour les certificats des services.
---

# Fiche de recette — AD CS et modèle des services

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

> [!note] Informations
> **Auteur :** Amine KADA  
> **Date des constats :** 10/12/2026  
> **Périmètre :** ECOCERT-CA et modèle `ECOCERT-Serveurs-Web`

## 1. Objectif

Vérifier que l'autorité AD CS est joignable, que le modèle Web est publié et que des identités distinctes ont été délivrées aux services. Cette fiche complète la recette AD CS / LDAPS existante : elle ne remplace pas les tests de LDAPS, de GPO et de restauration de la CA.

**État général :** délivrance des deux certificats constatée ; contrôles d'exploitation et de renouvellement à compléter.

## 2. Environnement

| Élément | Valeur |
| --- | --- |
| Serveur d'autorité | `adcs.local.ecocert4.fr` — `10.0.84.2` |
| Autorité | `ECOCERT-CA` |
| Modèle | `ECOCERT-Serveurs-Web` |
| Certificats attendus | `glpi.ecocert4.fr` et `stormshield.ecocert4.fr` |

## 3. Contrôles

| Réf. | Test et résultat attendu | Résultat observé | Statut |
| --- | --- | --- | --- |
| ADCS-SVC-01 | Sur AD CS, `Get-Service CertSvc` : service démarré. | `Running` sur la console du serveur. | Conforme |
| ADCS-SVC-02 | Sur AD CS, `ipconfig` : adresse attendue de l'autorité. | `10.0.84.2/24`, passerelle `10.0.84.254`. | Conforme |
| ADCS-SVC-03 | Ouvrir la console MMC distante et afficher `ECOCERT-CA`. | Arborescence et certificats délivrés visibles après rétablissement signalé. | Conforme |
| ADCS-SVC-04 | Dans **Modèles de certificats**, vérifier `ECOCERT-Serveurs-Web` et le rôle d'authentification serveur. | Modèle publié et visible dans la console de l'autorité. | Conforme |
| ADCS-SVC-05 | Examiner les certificats délivrés pour les deux noms et leur autorité. | Certificats séparés GLPI et Stormshield délivrés par `ECOCERT-CA`. | Conforme |


**Pourquoi ?** Le service démarré ne suffit pas à démontrer l'accessibilité distante ou le bon renouvellement. Le contrôle des droits est particulièrement nécessaire lorsque le sujet est fourni dans la demande.

L'accès RPC a échoué pendant l'intervention puis a été rétabli selon l'utilisateur. La cause n'a pas été identifiée ; ne pas conclure à une correction réseau précise. Le test local de TCP 135 ne prouve pas l'ensemble de la connectivité RPC.

## 4. Validation

| Champ | Valeur |
| --- | --- |
| Réalisateur / validateur | À renseigner |
| Date de validation finale | À renseigner |
| Décision globale | À prononcer après les contrôles restants |

Procédure associée : [AD CS — modèle des services](modele-certificats-services.md).
