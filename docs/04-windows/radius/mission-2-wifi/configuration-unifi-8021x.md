---
description: Mission 2 — Configuration du Wi-Fi 802.1X avec UniFi.
---

# Mission 2 — Configuration du Wi-Fi 802.1X avec UniFi

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] Informations
> - Auteur : Amine KADA
> - Date : 14/12/2026
> - Domaine : Windows Server, Active Directory, RADIUS et Wi-Fi 802.1X

---

## 1. Configuration du profil RADIUS UniFi

Dans UniFi Network, créer ou modifier le profil RADIUS `ADECOCERT` :

| Champ | Valeur |
| --- | --- |
| Adresse d’authentification | `172.16.54.1` |
| Port d’authentification | UDP `1812` |
| Secret partagé | Même valeur que dans le client NPS `AP-A1` |
| Comptabilité | Activée selon le choix retenu |
| Adresse de comptabilité | `172.16.54.1` |
| Port de comptabilité | UDP `1813` |
| TLS / RadSec | Désactivé ; ne pas confondre avec PEAP |
| Affectation dynamique de VLAN | Désactivée, non requise pour le scénario actuel |

Si la comptabilité est activée, saisir le secret configuré dans NPS pour les demandes de comptabilité et vérifier que les journaux NPS les acceptent. Ne pas publier la valeur du secret.

**Pourquoi ?** Le port 1812 transporte les demandes d’authentification. Le port 1813 transporte les événements de comptabilité. TLS/RadSec est une protection distincte entre l’équipement et le serveur RADIUS ; ce n’est pas le tunnel PEAP utilisé entre le terminal et NPS.

## 2. Raccordement du SSID technique

Le SSID existant `TECHNIQUES-GP4` a été conservé et raccordé au profil RADIUS externe `ADECOCERT` :

1. Dans **Paramètres > WiFi**, modifier `TECHNIQUES-GP4`.
2. Conserver le réseau `TECHNIQUE` (VLAN 71) et la diffusion existante.
3. Choisir **WPA2-Enterprise** et **External RADIUS Server**.
4. Sélectionner le profil `ADECOCERT`.
5. Appliquer les changements.
6. Rejoindre le SSID depuis un terminal avec un compte AD autorisé.

Le SSID visiteurs `VISITEURS-GP4` reste associé au VLAN 81 et ne doit pas être raccordé à cette stratégie.

**Pourquoi ?** Le mode Enterprise délègue l’authentification à NPS. Conserver le SSID et son VLAN évite de modifier inutilement le plan réseau existant.
