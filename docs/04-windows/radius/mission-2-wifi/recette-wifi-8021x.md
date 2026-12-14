# Recette — Mission 2 : Wi-Fi UniFi 802.1X

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] Informations
> - Auteur : Amine KADA
> - Date : 14/12/2026
> - Domaine : Wi-Fi UniFi, RADIUS et 802.1X
> - SSID : TECHNIQUES-GP4
> - Réseau attendu : TECHNIQUE — VLAN 71

## 1. Contexte du test

Le point d’accès UniFi transmet les demandes du terminal au serveur NPS ADECOCERT via le profil RADIUS ADECOCERT. Le Wi-Fi visiteurs VISITEURS-GP4 / VLAN 81 reste hors périmètre.

## 2. Procédures de validation

| ID | Contrôle | Résultat attendu | Résultat observé | Statut |
| --- | --- | --- | --- | --- |
| WIFI-01 | Vérifier dans UniFi le profil ADECOCERT et le mode de sécurité du SSID. | Serveur 172.16.54.1, UDP 1812, WPA2-Enterprise, profil externe ADECOCERT. | Paramétrage réalisé et connexion fonctionnelle confirmée. | ☒ Réussi |
| WIFI-02 | Se connecter avec le compte AD amine.kada. | Certificat NPS vérifié et accès au SSID établi. | Réussi après correction de la saisie des identifiants, selon l’utilisateur. | ☒ Réussi |
| WIFI-03 | Se connecter avec un second compte autorisé, yacine.mataah. | NPS accepte un autre membre autorisé. | La connexion avait déjà fonctionné pour ce compte. | ☒ Réussi |
| WIFI-04 | Relever IP, masque, passerelle, DNS et réseau après connexion. | Paramètres conformes au VLAN technique 71 et au plan d’adressage actif. | Non consignés. | ☐ À compléter |
| WIFI-05 | Vérifier que VISITEURS-GP4 reste lié à WIFI-VISITEURS / VLAN 81. | Réseau visiteurs inchangé. | Pas de preuve après modification. | ☐ À vérifier |

Ne jamais inclure les mots de passe AD ni le secret RADIUS dans les preuves.

## 3. Résumé

Les connexions avec amine.kada et yacine.mataah ont fonctionné selon les essais rapportés. La validation IP/VLAN/DHCP et le contrôle du SSID visiteurs restent à archiver.

Procédure associée : [Configuration du Wi-Fi UniFi 802.1X](configuration-unifi-8021x.md).
