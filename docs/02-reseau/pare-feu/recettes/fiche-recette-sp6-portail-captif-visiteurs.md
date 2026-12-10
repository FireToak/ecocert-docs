---
description: Fiche recette validant l'accès Wi-Fi visiteurs (VLAN 81), l'isolation Cisco L3 et le portail captif Stormshield avec authentification Active Directory via LDAPS (SP6).
---

# Fiche recette - Portail captif visiteurs (SP6)

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] "Informations"
>
> - **Auteur :** Amine KADA
> - **Date :** 30/11/2026
> - **Domaine :** Réseau / Pare-feu (Stormshield SNS 4.8.15)

---

<a id="1-sommaire"></a>
## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte et périmètre du test](#2-contexte-et-perimetre-du-test)
- [3. Matrice d'adressage et environnement de test](#3-matrice-dadressage-et-environnement-de-test)
- [4. Contrôles Wi-Fi, réseau et isolation L3](#4-controles-wi-fi-reseau-et-isolation-l3)
- [5. Validation du raccordement LDAPS et du portail Stormshield](#5-validation-du-raccordement-ldaps-et-du-portail-stormshield)
- [6. Recette du parcours visiteur et du filtrage Internet](#6-recette-du-parcours-visiteur-et-du-filtrage-internet)
- [7. Grille de conformité et recette globale](#7-grille-de-conformite-et-recette-globale)
- [8. Documents associés](#8-documents-associes)

<a id="2-contexte-et-perimetre-du-test"></a>
## 2. Contexte et périmètre du test

Cette fiche recette valide le déploiement de la chaîne complète d'accès réseau des visiteurs externes (situation **SP6**) au sein de l'infrastructure ECOCERT :

1. **Accès sans fil et adressage :** connexion au SSID `VISITEURS-GP4` sur le **VLAN 81**, attribution d'adresse IP par relais DHCP vers `DHCPECOCERT` et résolution DNS avant authentification.
2. **Isolation réseau :** cloisonnement des flux visiteurs sur le commutateur cœur de niveau 3 `ec-sw-c1` via l'ACL `ACL_WIFI_VISITEURS_IN` bloquant les réseaux internes RFC 1918.
3. **Authentification et portail captif :** interception des flux HTTP, redirection vers le portail captif du pare-feu Stormshield (`ec-fw-c1`), validation des identifiants auprès d'`ADECOCERT` en **LDAPS (TCP 636)** et ouverture contrôlée vers Internet.

<a id="3-matrice-dadressage-et-environnement-de-test"></a>
## 3. Matrice d'adressage et environnement de test

| Équipement / Rôle | Identifiant / FQDN | Paramètre réseau | Rôle dans la recette |
| :--- | :--- | :--- | :--- |
| **Wi-Fi Visiteurs** | `VISITEURS-GP4` (UniFi) | VLAN 81 — `192.168.4.96/27` | Réseau sans fil dédié aux invités |
| **Switch L3 (Passerelle)** | `ec-sw-c1` | `192.168.4.126/27` (VLAN 81) | Routage, relais DHCP et ACL `ACL_WIFI_VISITEURS_IN` |
| **Serveur DHCP** | `dhcpecocert.local.ecocert4.fr` | `172.16.54.2/24` | Attribution dynamique du bail IP et options DNS |
| **Résolveurs DNS** | `dns01.ecocert4.fr` / `adecocert` | `172.16.54.51` / `172.16.54.1` | Résolution interne/externe autorisée en pré-auth |
| **Pare-feu / Portail captif** | `ec-fw-c1` (SNS 4.8.15) | `192.168.14.254/29` (VLAN 14) | Interception HTTP, portail HTTPS et NAT WAN |
| **Contrôleur de domaine** | `adecocert.local.ecocert4.fr` | `172.16.54.1/24` | Annuaire AD DS / LDAPS (`TCP 636`), groupe `GG_Visiteurs` |
| **Client de test** | Poste client macOS | Dynamique (`192.168.4.96/27`) | Validation de la connexion Wi-Fi et du parcours captif |

<a id="4-controles-wi-fi-reseau-et-isolation-l3"></a>
## 4. Contrôles Wi-Fi, réseau et isolation L3

4.1. **Association Wi-Fi, bail DHCP et paramètres DNS.**
Connecter le poste client de test au SSID `VISITEURS-GP4` et relever la configuration réseau obtenue (exemple sous macOS) :

```bash title="Terminal (Client macOS - VLAN 81)"
ipconfig getifaddr en0
route -n get default
scutil --dns | grep 'nameserver\[[0-9]*\]'
```

- **Résultat constaté :** Attribution d'une adresse IP dans la plage `192.168.4.96/27`, passerelle par défaut `192.168.4.126` et serveurs DNS `172.16.54.51` (Unbound) et `1.1.1.1`.

4.2. **Contrôle du relais DHCP et de l'ACL sur le commutateur L3 `ec-sw-c1`.**
Vérifier la configuration de l'interface `Vlan81` et les compteurs de l'ACL étendue `ACL_WIFI_VISITEURS_IN` :

```cisco title="Console Cisco IOS (ec-sw-c1) - Vérification VLAN 81"
show running-config interface vlan 81
show access-lists ACL_WIFI_VISITEURS_IN
```

```text title="Console Cisco IOS (ec-sw-c1) - Résultat constaté"
ec-sw-c1#show access-lists ACL_WIFI_VISITEURS_IN
Extended IP access list ACL_WIFI_VISITEURS_IN
    10 permit udp any eq bootpc any eq bootps
    20 permit udp 192.168.4.96 0.0.0.31 host 172.16.54.1 eq domain
    25 permit udp 192.168.4.96 0.0.0.31 host 172.16.54.51 eq domain
    30 permit tcp 192.168.4.96 0.0.0.31 host 172.16.54.1 eq domain
    35 permit tcp 192.168.4.96 0.0.0.31 host 172.16.54.51 eq domain
    40 permit tcp 192.168.4.96 0.0.0.31 host 192.168.14.254 eq 443
    50 deny ip 192.168.4.96 0.0.0.31 10.0.0.0 0.255.255.255
    60 deny ip 192.168.4.96 0.0.0.31 172.16.0.0 0.15.255.255 (1196 matches)
    70 deny ip 192.168.4.96 0.0.0.31 192.168.0.0 0.0.255.255 (42 matches)
    80 permit ip 192.168.4.96 0.0.0.31 any
```

- **Relais DHCP :** `ip helper-address 172.16.54.2` présent sur `interface Vlan81`.
- **Autorisations pré-authentification :** Flux `bootpc`/`bootps` (DHCP), DNS UDP/TCP 53 vers `172.16.54.1` et `172.16.54.51`, et HTTPS TCP 443 vers `192.168.14.254`.
- **Isolation inter-VLAN :** Blocage actif de l'ensemble des plages privées RFC 1918 (`1196` paquets bloqués vers `172.16.0.0/12`, `42` paquets bloqués vers `192.168.0.0/16`).

4.3. **Résolution DNS externe avant authentification.**
Depuis le client visiteur non authentifié, contrôler la résolution via le résolveur Unbound `172.16.54.51` :

```bash title="Terminal (Client visiteur) - Test DNS"
nslookup neverssl.com 172.16.54.51
```

- **Résultat constaté :** Résolution DNS fonctionnelle après l'ajout des règles `25` et `35` autorisant le port 53 vers `172.16.54.51` dans `ACL_WIFI_VISITEURS_IN`.

4.4. **Isolation intra-VLAN et périmètre IPv6.**
L'ACL `ACL_WIFI_VISITEURS_IN` filtre exclusivement le trafic routé au niveau 3 sur la passerelle `ec-sw-c1`. L'isolation directe entre terminaux sans fil au sein du même VLAN 81 repose sur la fonction d'isolation client (*Client Isolation*) du contrôleur UniFi, et IPv6 n'est pas déployé sur ce segment.

<a id="5-validation-du-raccordement-ldaps-et-du-portail-stormshield"></a>
## 5. Validation du raccordement LDAPS et du portail Stormshield

5.1. **Importation du certificat racine AD CS (`ECOCERT-CA`).**
Sur Stormshield SNS 4.8.15 (**Configuration > Objets > Certificats et PKI**), le certificat public exporté en binaire DER a été converti au format PEM avant importation :

```bash title="Conversion DER vers PEM et vérification SHA-1"
openssl x509 -inform DER -in ECOCERT-CA-ADCS.cer -out ECOCERT-CA-ADCS.pem
openssl x509 -in ECOCERT-CA-ADCS.pem -noout -subject -issuer -fingerprint -sha1
```

- **Résultat constaté :** Empreinte SHA-1 vérifiée `DC:B6:6D:6E:01:AB:AF:7E:EA:14:21:B2:89:0C:30:31:11:68:AE:EF` et autorité déclarée comme autorité de confiance.

5.2. **Liaison de l'annuaire Active Directory en LDAPS (`TCP 636`).**
Dans **Configuration > Utilisateurs > Configuration des annuaires**, l'annuaire `local.ecocert4.fr` pointe vers `adecocert.local.ecocert4.fr` (`172.16.54.1`) en mode SSL avec vérification par `ECOCERT-CA` et Base DN `DC=local,DC=ecocert4,DC=fr`.

- **Résultat constaté :** Application et liaison LDAPS validées exclusivement avec le compte `Administrateur` de l'Active Directory au format **DN relatif** `CN=Administrateur,CN=Users` (le format complet provoquait l'erreur `200 Erreur d'authentification au LDAP`, et les essais avec un autre compte n'ont pas abouti sur Stormshield).

5.3. **Profil captif, certificat HTTPS du portail et conditions d'utilisation.**
- **Profil et interface :** Activation du portail captif et association sur l'interface recevant le trafic VLAN 81 dans **Configuration > Utilisateurs > Authentification > Portail captif**.
- **Conditions d'utilisation :** Affichage des conditions d'utilisation activé sur le portail captif.
- **Certificat serveur SSL :** Le certificat `stormshield.ecocert4.fr`, distinct de l’autorité `ECOCERT-CA`, a été importé avec sa clé et sélectionné pour le portail. La redirection utilise ce nom ; la confiance dans la CA doit aussi être établie sur chaque terminal.

<a id="6-recette-du-parcours-visiteur-et-du-filtrage-internet"></a>
## 6. Recette du parcours visiteur et du filtrage Internet

6.1. **Blocage pré-authentification et affichage automatique du portail.**
Avant ouverture de session, la politique Stormshield bloque tout accès Internet direct tout en permettant le DNS et l'accès au portail captif avant la règle générale.

- **Résultat constaté :** Lors de l'association sur macOS, la fenêtre système captive « Rejoindre un réseau » s'est ouverte automatiquement en affichant le portail Stormshield et les conditions d'utilisation.

6.2. **Authentification Active Directory et navigation Internet post-authentification.**
Après saisie des identifiants d'un compte autorisé (`GG_Visiteurs`) et validation des conditions :
- **Résultat constaté :** Accès Web établi avec succès (affichage de `http://neverssl.com`), translation d'adresse (NAT) active sur l'interface WAN et interruption configurée à l'expiration/déconnexion de session.
- **Contrôles complémentaires :** Vérifier explicitement le refus d'authentification pour un compte hors groupe `GG_Visiteurs`, un mot de passe erroné et l'accès ICMP (`ping -c 4 1.1.1.1`) selon la politique de filtrage active.

<a id="7-grille-de-conformite-et-recette-globale"></a>
## 7. Grille de conformité et recette globale

| Réf. | Point de contrôle | Équipement / Service | Résultat constaté / attendu | Statut |
| :--- | :--- | :--- | :--- | :--- |
| **REC-SP6-01** | Association Wi-Fi VLAN 81 | UniFi / `VISITEURS-GP4` | Association client réussie sur VLAN 81 | :lucide-check: **Conforme** |
| **REC-SP6-02** | Configuration IP et DNS | Kea DHCP / Client macOS | IP dans `192.168.4.96/27`, passerelle `.126`, DNS `172.16.54.51` et `1.1.1.1` | :lucide-check: **Conforme** |
| **REC-SP6-03** | Relais DHCP et ACL L3 | `ec-sw-c1` (`Vlan81`) | `ip helper-address 172.16.54.2` et `ACL_WIFI_VISITEURS_IN` actifs | :lucide-check: **Conforme** |
| **REC-SP6-04** | Résolution DNS pré-auth | Unbound (`172.16.54.51`) | Résolution `nslookup neverssl.com 172.16.54.51` fonctionnelle | :lucide-check: **Conforme** |
| **REC-SP6-05** | Isolation inter-VLAN | `ec-sw-c1` (`ACL_WIFI_VISITEURS_IN`) | Réseaux RFC 1918 bloqués (`1196` et `42` matches observés) | :lucide-check: **Conforme** |
| **REC-SP6-06** | Liaison LDAPS Stormshield | `ec-fw-c1` → `ADECOCERT` | Certificat `ECOCERT-CA` validé, bind `TCP 636` réussi (`CN=Administrateur,CN=Users`) | :lucide-check: **Conforme** |
| **REC-SP6-07** | Portail captif et CGU | `ec-fw-c1` / Client macOS | Fenêtre captive automatique et conditions d'utilisation affichées | :lucide-check: **Conforme** |
| **REC-SP6-08** | Authentification et navigation | `ec-fw-c1` / `GG_Visiteurs` | Authentification acceptée et accès Web (`neverssl.com`) fonctionnel | :lucide-check: **Conforme** |
| **REC-SP6-09** | Fin de session et déconnexion | `ec-fw-c1` | Option d’interruption configurée ; comportement réel à tester à l’expiration et à la déconnexion | :lucide-clock: **À tester** |
| **REC-SP6-10** | Certificat HTTPS du portail | `ec-fw-c1` | Certificat dédié et redirection DNS observés ; le Mac ne faisait pas confiance à `ECOCERT-CA` | :lucide-clock: **Partiel — confiance à vérifier** |

<a id="8-documents-associes"></a>
## 8. Documents associés

- [Recette complémentaire du certificat et de la redirection](recette-certificat-portail-visiteurs.md)

- [Configuration du portail captif Stormshield](../configuration-portail-captif-stormshield.md)
- [Configuration du commutateur cœur L3 (`ec-sw-c1.txt`)](../../../01-ressources/assets/configurations/ec-sw-c1.txt)
- [Configuration avancée du DHCP Kea](../../../03-debian/dhcp/configuration-avancee-kea.md)
- [Configuration du résolveur DNS Unbound](../../../03-debian/unbound/configuration-unbound.md)
- [Configuration et intégration AD CS aux services](../../../04-windows/adcs/configuration-adcs-services.md)
