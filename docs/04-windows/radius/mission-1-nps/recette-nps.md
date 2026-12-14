# Recette — Mission 1 : serveur NPS

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] Informations
> - Auteur : Amine KADA
> - Date : 14/12/2026
> - Domaine : Windows Server, Active Directory, NPS et AD CS
> - Serveur : ADECOCERT — 172.16.54.1

## 1. Contexte du test

Vérifier que le rôle NPS, son certificat, son client RADIUS et sa stratégie sont prêts à authentifier les comptes AD utilisés par le Wi-Fi.

## 2. Procédures de validation

| ID | Contrôle | Résultat attendu | Résultat observé | Statut |
| --- | --- | --- | --- | --- |
| NPS-01 | Ouvrir la console Serveur de stratégie réseau sur ADECOCERT. | Console accessible et service disponible. | Console utilisée pour la configuration. | ☒ Réussi |
| NPS-02 | Contrôler l’inscription NPS dans Active Directory. | NPS autorisé à lire les informations AD utiles. | L’authentification AD a fonctionné ; archiver la preuve d’inscription. | ☒ Fonctionnement confirmé |
| NPS-03 | Vérifier le certificat sélectionné dans PEAP et le magasin Ordinateur local > Personnel. | Certificat valide, clé privée présente, usage Authentification du serveur et chaîne ECOCERT-CA. | Certificat ADECOCERT.local.ecocert4.fr présenté au Mac ; connexion ensuite réussie. | ☒ Réussi pour le test |
| NPS-04 | Vérifier le client RADIUS AP-A1 et la stratégie WiFi - Service Technique - AD. | Client actif, IP source exacte, groupe ECOCERT4\ServiceTech, PEAP/EAP-MSCHAPv2 et NAS IEEE 802.11. | Configuration réalisée ; source observée 172.16.54.31. | ☒ Configuré |
| NPS-05 | Se connecter avec un compte AD autorisé au SSID technique. | NPS accepte la requête et le terminal rejoint le Wi-Fi. | L’utilisateur confirme la réussite après correction de la saisie des identifiants. | ☒ Réussi |
| NPS-06 | Vérifier les propriétés AD du compte, son activation et son groupe. | Compte actif et membre du groupe prévu. | À confirmer dans la preuve de recette. | ☐ À compléter |

Ne jamais inscrire les mots de passe ou le secret partagé RADIUS dans cette fiche.

## 3. Résumé

Le service NPS et l’authentification par compte AD sont fonctionnels selon la confirmation de l’utilisateur. Conserver les preuves d’inscription AD, du certificat, du client et de la stratégie.

Procédure associée : [Configuration du serveur NPS](configuration-nps.md).
