---
description: Recette complémentaire du certificat et de la redirection du portail captif visiteurs.
---

# Fiche de recette — Certificat du portail captif visiteurs

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

> [!note] Informations
> **Auteur :** Amine KADA  
> **Date des constats :** 10/12/2026  
> **Périmètre :** Stormshield SNS 4.8.15 / Wi-Fi visiteurs VLAN 81

## 1. Objectif

Vérifier l'installation du certificat dédié, la résolution DNS et la redirection du portail vers `stormshield.ecocert4.fr`. Cette fiche complète la recette SP6 du portail captif ; les tests d'isolation, de filtrage et d'expiration doivent être conservés et vérifiés séparément.

**État général : partiellement conforme.** La redirection par nom est observée, mais macOS ne faisait pas confiance à la CA et les tests de bout en bout après le dernier changement restent à réaliser.

## 2. Tests et résultats

| Réf. | Test / résultat attendu | Résultat constaté | Statut |
| --- | --- | --- | --- |
| PORTAIL-TLS-01 | Vérifier le certificat et sa clé dans **Objets > Certificats et PKI**. | `stormshield.ecocert4.fr` sous `ECOCERT-CA`, icône de clé visible. | Conforme |
| PORTAIL-TLS-02 | Contrôler sujet, émetteur, SAN et dates. | Nom et SAN `stormshield.ecocert4.fr`, émetteur `ECOCERT-CA`, expiration 09/12/2028. | Conforme |
| PORTAIL-TLS-03 | Vérifier la sélection dans **Authentification > Portail captif > Serveur SSL**. | Certificat `stormshield.ecocert4.fr` sélectionné. | Conforme |
| PORTAIL-TLS-04 | Depuis le Wi-Fi visiteurs, résoudre le nom DNS. | Serveur DNS `172.16.54.51`, réponse `192.168.14.254`. | Conforme sur le client testé |
| PORTAIL-TLS-05 | Avec une session non authentifiée, contrôler l'URL de redirection et le certificat présenté. | Fenêtre macOS redirigée vers `stormshield.ecocert4.fr` après modification. | Conforme pour le nom |
| PORTAIL-TLS-06 | S'authentifier après le dernier changement de redirection, puis naviguer. | Authentification réussie observée avant ce changement | Conforme |

## 3. Exécution du test visiteur

1. Utiliser un terminal non authentifié connecté à `VISITEURS-GP4`.
2. Vérifier la résolution :

```bash
nslookup stormshield.ecocert4.fr
```

3. Attendre la fenêtre captive ou demander manuellement `http://neverssl.com` si elle ne s'ouvre pas. Noter que l'ouverture automatique dépend du client.
4. Vérifier que l'adresse affichée est `stormshield.ecocert4.fr` et inspecter le certificat. Un nom correct ne suffit pas : la chaîne doit aussi être fiable pour l'appareil.
5. Si le certificat est validé sans exception, s'authentifier avec un compte de test autorisé, puis vérifier l'accès Internet. Consigner séparément les résultats et le type de terminal.
6. Vérifier les autres réseaux concernés avant de valider la redirection globale.

Ne pas considérer une alerte ignorée comme un test de confiance réussi. Pour les appareils personnels, étudier un certificat publiquement reconnu avec un nom maîtrisé et un DNS adapté.

---

Procédure associée : [Certificat du portail captif Stormshield](../certificat-portail-stormshield.md).
