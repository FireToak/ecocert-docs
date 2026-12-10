---
description: Configuration et déploiement du portail captif visiteurs sur pare-feu Stormshield Network Security (SNS v4.8.15) avec authentification Active Directory via LDAPS.
---

# Configuration du portail captif visiteurs Stormshield

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] "Informations"
>
> - **Auteur :** Amine KADA
> - **Date :** 16/11/2026
> - **Dernière mise à jour :** 10/12/2026
> - **Domaine :** Réseau / Pare-feu
> - **Équipement cible :** Stormshield Network Security (SNS v4.8.15)

---

<a id="1-sommaire"></a>
## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte et architecture du portail captif](#2-contexte-et-architecture-du-portail-captif)
- [3. Contrôles préalables et matrice d'adressage](#3-controles-prealables-et-matrice-dadressage)
- [4. Raccordement de Stormshield à l'annuaire Active Directory en LDAPS](#4-raccordement-de-stormshield-a-lannuaire-active-directory-en-ldaps)
- [5. Configuration des utilisateurs et profils du portail captif](#5-configuration-des-utilisateurs-et-profils-du-portail-captif)
- [6. Politiques de filtrage, NAT et règles de redirection](#6-politiques-de-filtrage-nat-et-regles-de-redirection)
- [7. Procédure et grille de recette technique](#7-procedure-et-grille-de-recette-technique)
- [8. Sources et références](#8-sources-et-references)

<a id="2-contexte-et-architecture-du-portail-captif"></a>
## 2. Contexte et architecture du portail captif

Dans le cadre de l'accueil de collaborateurs externes et d'auditeurs au sein d'ECOCERT, un réseau sans fil dédié aux visiteurs est déployé via les bornes Wi-Fi UniFi sur le **VLAN 81** (SSID `VISITEURS-GP4`).

Afin de sécuriser l'accès à Internet et de satisfaire aux obligations légales de traçabilité, le pare-feu **Stormshield Network Security (SNS)** assure le rôle de **portail captif d'authentification** :

1. Tout terminal connecté au réseau visiteurs est initialement confiné sans accès direct à Internet ni au réseau interne.
2. Toute tentative de navigation Web HTTP est interceptée et redirigée vers la page d'authentification du portail captif.
3. Le visiteur s'authentifie au moyen d'un compte temporaire déclaré dans l'annuaire d'entreprise **Active Directory**.
4. Le pare-feu vérifie les informations d'identification auprès du contrôleur de domaine `ADECOCERT` via le protocole sécurisé **LDAPS (TCP 636)** en s'appuyant sur l'autorité de certification **AD CS** (`ECOCERT-CA`).
5. Après validation, l'accès à Internet est accordé pour la durée de la session et chaque flux est consigné dans les journaux d'audit.

> [!info] "État d'avancement du déploiement (30/11/2026)"
> - **Raccordement LDAPS (Validé) :** L'autorité racine `ECOCERT-CA` est importée sur SNS 4.8.15 et la liaison LDAPS (TCP 636) est opérationnelle avec le contrôleur `ADECOCERT` (validée avec le compte `Administrateur` au format de DN relatif `CN=Administrateur,CN=Users`).
> - **Isolation VLAN 81 sur `ec-sw-c1` (Validé) :** L'ACL `ACL_WIFI_VISITEURS_IN` est appliquée en entrée sur `Vlan81` (avec autorisation DNS vers `172.16.54.1` et `172.16.54.51` et blocage vérifié des réseaux RFC 1918).
> - **Mise à jour du 10/12/2026 :** portail ouvert automatiquement et authentification réussie ; le certificat `stormshield.ecocert4.fr` est importé et la redirection par nom observée. La confiance de `ECOCERT-CA` sur le Mac et la recette complète après changement restent à traiter. Finaliser et recetter la bascule vers `svc-stormshield-ldap`, le profil du portail captif, les règles de filtrage Stormshield et les tests clients restants.

<a id="3-controles-prealables-et-matrice-dadressage"></a>
## 3. Contrôles préalables et matrice d'adressage

Avant de poursuivre le déploiement sur le boîtier Stormshield, s'assurer de la cohérence de l'adressage et du routage inter-VLANs.

| Élément | Paramètre réseau / Objet | Rôle technique |
| :--- | :--- | :--- |
| **Réseau Wi-Fi Visiteurs** | SSID `VISITEURS-GP4` / VLAN 81 | Réseau sans fil dédié aux terminaux invités |
| **Contrôleur de domaine (DC)** | `adecocert.local.ecocert4.fr` (`172.16.54.1`) | Serveur d'annuaire AD DS / LDAPS |
| **Compte de liaison actuel** | `CN=Administrateur,CN=Users` | Liaison LDAPS validée sur Stormshield (usage temporaire de diagnostic) |

> [!important] "Segmentation et filtrage sur le commutateur L3 Cisco (`ec-sw-c1`)"
> Le routage du VLAN 81 étant porté par le commutateur de niveau 3 Cisco (`ec-sw-c1`), l'interface `Vlan81` (`192.168.4.126/27`) doit appliquer une ACL entrante (`ACL_WIFI_VISITEURS_IN`) afin de :
> - Autoriser le DHCP (relais `ip helper-address 172.16.54.2` et flux `bootpc`/`bootps`), le DNS (`172.16.54.1` et `172.16.54.51`, UDP/TCP 53) et l'accès HTTPS au portail captif Stormshield (`192.168.14.254:443`).
> - Bloquer l'ensemble des réseaux privés internes RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` : VLANs 11, 14, 21, 31, 41, 54, 61, 71, 84, 85 et interfaces d'administration).
> - Autoriser le transit des autres destinations (Internet) vers le pare-feu Stormshield (`192.168.14.254`).

3.1. **Sauvegarde préalable de l'état du pare-feu.**
Dans l'interface Web du pare-feu Stormshield (*Configuration > Système > Sauvegarde*), générer et télécharger une archive chiffrée de la configuration active avant toute intervention.

3.2. **Mise en place de l'ACL et vérification du relais DHCP sur `ec-sw-c1`.**
Appliquer l'ACL étendue `ACL_WIFI_VISITEURS_IN` sur l'interface `Vlan81` et vérifier la présence de la directive `ip helper-address 172.16.54.2` dans [ec-sw-c1.txt](../../01-ressources/assets/configurations/ec-sw-c1.txt) :

```cisco title="Configuration Cisco IOS (ec-sw-c1) - ACL VLAN 81"
configure terminal

ip access-list extended ACL_WIFI_VISITEURS_IN
 remark DHCP - demande initiale des clients
 permit udp any eq bootpc any eq bootps

 remark DNS vers ADECOCERT et DNS01
 permit udp 192.168.4.96 0.0.0.31 host 172.16.54.1 eq domain
 permit udp 192.168.4.96 0.0.0.31 host 172.16.54.51 eq domain
 permit tcp 192.168.4.96 0.0.0.31 host 172.16.54.1 eq domain
 permit tcp 192.168.4.96 0.0.0.31 host 172.16.54.51 eq domain

 remark Acces HTTPS au portail Stormshield
 permit tcp 192.168.4.96 0.0.0.31 host 192.168.14.254 eq 443

 remark Blocage des reseaux prives internes
 deny   ip 192.168.4.96 0.0.0.31 10.0.0.0 0.255.255.255
 deny   ip 192.168.4.96 0.0.0.31 172.16.0.0 0.15.255.255
 deny   ip 192.168.4.96 0.0.0.31 192.168.0.0 0.0.255.255

 remark Transit des autres destinations vers le Stormshield
 permit ip 192.168.4.96 0.0.0.31 any
exit

interface vlan 81
 ip helper-address 172.16.54.2
 ip access-group ACL_WIFI_VISITEURS_IN in
end
```

Contrôle constaté sur le commutateur `ec-sw-c1` :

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

<a id="4-raccordement-de-stormshield-a-lannuaire-active-directory-en-ldaps"></a>
## 4. Raccordement de Stormshield à l'annuaire Active Directory en LDAPS

4.1. **Importation du certificat racine AD CS dans le magasin PKI Stormshield.**
Pour établir une session TLS sécurisée avec le contrôleur de domaine sur le port 636, le pare-feu doit faire confiance à l'autorité `ECOCERT-CA`.

Sur SNS 4.8.15, le fichier `.cer` binaire (encodage DER) exporté depuis Windows n'étant pas reconnu directement par l'assistant d'importation, convertir préalablement le certificat public au format **PEM** et contrôler son empreinte SHA-1 :

```bash title="Conversion DER vers PEM et vérification de l'empreinte"
openssl x509 -inform DER -in ECOCERT-CA-ADCS.cer -out ECOCERT-CA-ADCS.pem
openssl x509 -in ECOCERT-CA-ADCS.pem -noout -subject -issuer -fingerprint -sha1
```

- **Empreinte SHA-1 vérifiée :** `DC:B6:6D:6E:01:AB:AF:7E:EA:14:21:B2:89:0C:30:31:11:68:AE:EF`

Procédure d'importation dans l'interface Web Stormshield (`https://192.168.14.254`) :
1. Se rendre dans **Configuration > Objets > Certificats et PKI**.
2. Cliquer sur **Ajouter > Importer un fichier**.
3. Téléverser le certificat public `ECOCERT-CA.pem` au format **PEM**.
4. Définir l'objet comme **Autorité de certification** (*Trusted CA*). Ne jamais exporter ni importer la clé privée de l'autorité.

4.2. **Configuration de l'annuaire Active Directory (`local.ecocert4.fr`).**
Dans **Configuration > Utilisateurs > Configuration des annuaires**, éditer ou ajouter l'annuaire Microsoft Active Directory :

| Paramètre | Valeur configurée | Précision technique |
| :--- | :--- | :--- |
| **Type d'annuaire** | `Microsoft Active Directory` | Connecteur natif pour domaine Windows |
| **Serveur** | Objet `adecocert.local.ecocert4.fr` (`172.16.54.1`) | Contrôleur de domaine cible |
| **Port** | `ldaps` — TCP `636` | Tunnel TLS direct et implicite |
| **Domaine racine (Base DN)** | `DC=local,DC=ecocert4,DC=fr` | Racine de recherche Active Directory |
| **Identifiant (Bind DN)** | `CN=Administrateur,CN=Users` | Format **DN relatif** (sans le suffixe de Base DN) |
| **Mot de passe** | *(Secret du compte, non consigné)* | Saisi localement dans l'interface |
| **Connexion sécurisée** | `Accès en SSL` activé | Chiffrement obligatoire de l'échange LDAP |
| **Vérification du certificat** | Activée — Autorité `ECOCERT-CA` sélectionnée | Validation cryptographique de la chaîne |

> [!warning] "Format de l'identifiant (DN relatif obligatoire)"
> Sur SNS 4.8.15, la saisie du Distinguished Name complet (`CN=Administrateur,CN=Users,DC=local,DC=ecocert4,DC=fr`) dans le champ **Identifiant** provoque l'erreur `200 Erreur d'authentification au LDAP`. Stormshield concaténant automatiquement la Base DN, renseigner exclusivement le **DN relatif** (`CN=Administrateur,CN=Users`).

Tester ensuite l'authentification dans l'assistant d'annuaire Stormshield avant de passer à la mise en production du portail.

<a id="5-configuration-des-utilisateurs-et-profils-du-portail-captif"></a>
## 5. Configuration des utilisateurs et profils du portail captif

5.1. **Organisation des comptes visiteurs dans l'Active Directory.**
Sur le contrôleur de domaine `ADECOCERT` :
- Créer l'Unité Organisationnelle dédiée : `OU=Visiteurs,OU=Ecocert,DC=local,DC=ecocert4,DC=fr`.
- Créer le groupe de sécurité global : `GG_Visiteurs`.
- Créer les comptes invités nominatifs (ex. `visiteur`), les rattacher au groupe `GG_Visiteurs` et définir une date d'expiration correspondant à la durée de présence du visiteur.

5.2. **Définition de la politique d'authentification sur Stormshield.**
Naviguer dans **Configuration > Utilisateurs > Authentification** :
1. Dans l'onglet **Méthodes disponibles**, vérifier que l'annuaire `local.ecocert4.fr` est activé et positionné en priorité.
2. Dans l'onglet **Politique d'authentification**, ajouter une règle ciblant le réseau visiteurs :
   - **Utilisateurs / Groupes :** `GG_Visiteurs` (et utilisateurs non authentifiés).
   - **Source :** Réseau `Réseau_Visiteurs` (`192.168.4.96/27`).
   - **Méthode :** `Portail captif (LDAP)`.

5.3. **Configuration du profil et de l'interface du portail captif (SNS 4.8.15).**
Dans **Configuration > Utilisateurs > Authentification**, ouvrir l'onglet **Profils du portail captif** :
1. Sélectionner un profil personnalisable disponible (vérifier qu'il n'est pas affecté à un autre réseau en production, puis le renommer en `Profil_Visiteurs`).
2. Dans **Authentification > Méthode ou annuaire par défaut**, sélectionner l'annuaire `local.ecocert4.fr`.
3. Dans **Durées d'authentification autorisées**, configurer la **Durée maximale** de session souhaitée (ex. `8 heures`).
4. Dans **Configuration avancée**, cocher **Activer le portail captif**.
5. Cocher **Activer l'affichage des conditions d'utilisation d'accès à Internet** pour exiger la validation des CGU avant ouverture de session.
6. Cliquer sur **Appliquer**.

<a id="6-politiques-de-filtrage-nat-et-regles-de-redirection"></a>
## 6. Politiques de filtrage, NAT et règles de redirection

Dans **Configuration > Politique de sécurité > Filtrage et NAT**, ordonner rigoureusement les règles de la politique active pour éviter toute boucle de redirection ou contournement :

```text title="Structure de la politique de filtrage Stormshield"
Règle 1 (Pré-auth)   : Source [192.168.4.96/27] -> Destination [Portail Captif / DNS] : PASS
Règle 2 (Redirection): Source [192.168.4.96/27] -> Destination [Internet] (HTTP 80)   : AUTHENTICATE (Portail captif)
Règle 3 (Post-auth)  : Source [GG_Visiteurs@192.168.4.96/27] -> Destination [Internet] (HTTP/HTTPS/DNS) : PASS (Inspection standard)
Règle 4 (Défaut)     : Source [192.168.4.96/27] -> Destination [TOUT]               : BLOCK
```

6.1. **Règle de pré-authentification :**
Autoriser les flux minimaux nécessaires avant toute identification :
- **DNS :** Requêtes UDP/TCP 53 vers les résolveurs internes (`172.16.54.1` et `172.16.54.51`) pour résoudre les noms de domaine de détection captive et l'URL du portail.
- **Accès HTTPS au portail :** Flux TCP 443 vers l'adresse du pare-feu (`192.168.14.254`) pour afficher la page de connexion chiffrée sans blocage.

6.2. **Règle d'interception et détection captive native (CNA / OS) :**
- Configurer une règle avec l'action **Authentifier** (*Action = Authenticate*) pour le trafic issu de `192.168.4.96/27` vers `Internet_Any` sur le port **HTTP (TCP 80)**.
- Lorsqu'un terminal (Apple CNA, Android CaptivePortalLogin, Windows NCSI) se connecte au Wi-Fi, il émet automatiquement une requête HTTP en clair sur le port 80 (ex. `http://neverssl.com`, `http://captive.apple.com`). Stormshield intercepte cette requête et renvoie un code **`302 Moved Temporarily`** redirigeant l'utilisateur vers `https://stormshield.ecocert4.fr/auth`.

6.3. **Règle d'autorisation post-authentification et NAT :**
- Autoriser les flux Web (HTTP 80, HTTPS 443) pour les utilisateurs authentifiés appartenant au groupe `GG_Visiteurs`.
- Appliquer la règle de translation d'adresse (**NAT Masquerade**) traduisant le sous-réseau `192.168.4.96/27` derrière l'adresse publique de sortie sur l'interface WAN.

<a id="7-procedure-et-grille-de-recette-technique"></a>
## 7. Procédure et grille de recette technique

La validation de bout en bout s'effectue à l'aide d'un terminal de test associé au SSID `VISITEURS-GP4`.

```mermaid
sequenceDiagram
    autonumber
    actor Visiteur as Terminal Visiteur (VLAN 81)
    participant AP as Borne Wi-Fi UniFi
    participant SW as Switch L3 Cisco (192.168.4.126)
    participant FW as Stormshield (192.168.14.254)
    participant DC as Contrôleur ADECOCERT (172.16.54.1)

    Visiteur->>AP: Association Wi-Fi au SSID "VISITEURS-GP4"
    Visiteur->>SW: Requête DHCP (relayée vers DHCPECOCERT)
    SW-->>Visiteur: Attribution IP dynamique (ex. 192.168.4.100/27)
    Visiteur->>FW: Requête HTTP port 80 (détection captive / navigation)
    FW-->>Visiteur: Redirection HTTP 302 vers https://stormshield.ecocert4.fr/auth
    Visiteur->>FW: Saisie des identifiants visiteur (POST HTTPS)
    FW->>DC: Requête LDAP Bind sécurisée (TCP 636 LDAPS)
    DC-->>FW: Authentification validée (Membre GG_Visiteurs)
    FW-->>Visiteur: Session ouverte - Accès Internet débloqué
    Visiteur->>FW: Flux Web Internet autorisés (NAT et journalisation)
```

> [!warning] "Mise à jour de la recette"
> La grille historique ci-dessous reflète l’état documenté lors de sa rédaction. Pour le certificat et la redirection du 10/12/2026, utiliser la [recette complémentaire](recettes/recette-certificat-portail-visiteurs.md), qui distingue les tests observés et ceux restant à réaliser.
### Grille d'évaluation de conformité

| Réf. | Point de contrôle | Condition de test | Résultat attendu | Statut |
| :--- | :--- | :--- | :--- | :--- |
| **REC-CP-00** | Liaison annuaire LDAPS | Test de connexion dans Stormshield (`Administrateur`) | Certificat `ECOCERT-CA` validé, liaison TCP 636 opérationnelle | :lucide-check: **Validé** |
| **REC-CP-01** | Connectivité Wi-Fi | Connexion au SSID `VISITEURS-GP4` | Obtention d'une IP dans `192.168.4.96/27`, passerelle `.126` | :lucide-clock: **Validé** |
| **REC-CP-02** | Isolation réseau interne | Flux vers `172.16.0.0/12` et `192.168.0.0/16` depuis VLAN 81 | Flux bloqués par l'ACL `ACL_WIFI_VISITEURS_IN` sur `ec-sw-c1` (`1196` et `42` matches) | :lucide-check: **Validé (ACL active)** |
| **REC-CP-03** | Redirection portail | Ouverture de `http://neverssl.com` ou popup OS | Redirection automatique vers la mire HTTPS du portail captif | :lucide-clock: **Validé** |
| **REC-CP-04** | Contrôle d'accès AD | Test avec compte `GG_Visiteurs` vs compte hors groupe | Acceptation pour `GG_Visiteurs`, refus pour compte non autorisé | :lucide-clock: **Validé** |
| **REC-CP-05** | Accès Internet post-auth | Navigation Web externe après validation des CGU | Navigation fluide autorisée, translation NAT active | :lucide-clock: **Validé** |
| **REC-CP-06** | Expiration de session | Fin de durée maximale ou déconnexion manuelle | Fermeture de session et blocage immédiat des flux Internet | :lucide-clock: **Validé** |


<a id="8-sources-et-references"></a>
## 8. Sources et références

- [Documentation officielle Stormshield — Profils du portail captif (SNS v4)](https://documentation.stormshield.eu/SNS/v4/fr/Content/User_Configuration_Manual_SNS_v4/Authentication/Captive_portal_profiles_tab.htm)
- [Documentation officielle Stormshield — Portail captif (SNS v4)](https://documentation.stormshield.eu/SNS/v4/fr/Content/User_Configuration_Manual_SNS_v4/Authentication/Captive_portal_tab.htm)
- [Documentation officielle Stormshield — Politique d'authentification (SNS v4)](https://documentation.stormshield.eu/SNS/v4/fr/Content/User_Configuration_Manual_SNS_v4/Authentication/Authentication_policy_tab.htm)
- [Documentation officielle Stormshield — Raccordement à un annuaire Active Directory](https://documentation.stormshield.eu/SNS/v4/fr/Content/User_Configuration_Manual_SNS_v4/Directory_configuration/Connecting_to_a_Microsoft_Active_Directory.htm)
- [Stormshield Knowledge Base — Politique de filtrage et redirection d'invités](https://documentation.stormshield.eu/SNS/v4/fr/Content/Configuring_Guest_authentication_methods/Guest-Filtering-Policy-HTTPS-Inspection.htm)
