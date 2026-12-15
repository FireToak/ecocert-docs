---
description: Mission 1 — Installation et configuration du serveur NPS.
---

# Mission 1 — Installation et configuration du serveur NPS

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] Informations
> - Auteur : Amine KADA
> - Date : 14/12/2026
> - Domaine : Windows Server, Active Directory, RADIUS et Wi-Fi 802.1X

---

## 1. Contexte et objectif

NPS (Network Policy Server) est le serveur RADIUS Microsoft. Pour le Wi-Fi 802.1X, le point d’accès transmet la demande d’authentification à NPS. NPS contrôle les identifiants dans Active Directory, vérifie les conditions de la stratégie réseau et renvoie une autorisation ou un refus.

Dans ce laboratoire SP7, NPS est installé sur le contrôleur de domaine existant **ADECOCERT**. Le SSID technique UniFi existant utilise une authentification WPA2-Enterprise et le groupe AD dédié `ECOCERT4\ServiceTech`.

**Pourquoi cette configuration ?** Chaque utilisateur utilise son compte AD individuel. L’équipe peut retirer l’accès en modifiant l’appartenance au groupe, sans partager une clé Wi-Fi commune.

## 2. Architecture et paramètres retenus

| Élément | Valeur constatée |
| --- | --- |
| Serveur NPS et contrôleur de domaine | `ADECOCERT` — `adecocert.local.ecocert4.fr` |
| Adresse du serveur RADIUS configurée dans UniFi | `172.16.54.1` |
| Domaine AD | `local.ecocert4.fr` ; préfixe NetBIOS utilisé dans la stratégie : `ECOCERT4` |
| Autorité de certification | `ECOCERT-CA` |
| Client RADIUS / point d’accès | `AP-A1` — source observée `172.16.54.31` |
| Port RADIUS d’authentification | UDP `1812` |
| Port RADIUS de comptabilité | UDP `1813`, configuré dans UniFi |
| SSID technique existant | `TECHNIQUES-GP4` |
| Réseau UniFi associé | `TECHNIQUE`, VLAN `71` |
| Sécurité du SSID | WPA2-Enterprise, serveur RADIUS externe |
| Stratégie NPS | `WiFi - Service Technique - AD` |
| Groupe d’autorisation AD | `ECOCERT4\ServiceTech` |
| Méthode EAP | PEAP avec EAP-MSCHAPv2 |

Le réseau visiteurs `VISITEURS-GP4` (VLAN 81) est indépendant et n’est pas modifié par cette procédure.

## 3. Prérequis et précautions

Avant l’intervention :

1. Vérifier l’adresse IP et le nom DNS du serveur ADECOCERT ainsi que l’adresse source utilisée par les points d’accès.
2. Confirmer le fonctionnement d’AD DS, du DNS, de l’autorité de certification et du DHCP du VLAN technique.
3. Utiliser un compte administrateur autorisé et disposer d’une sauvegarde récente du contrôleur de domaine.
4. Générer un secret partagé aléatoire, distinct des mots de passe AD. Saisir exactement la même valeur dans NPS et UniFi.
5. Ne jamais enregistrer ce secret, un mot de passe utilisateur ou une capture qui le révèle dans la documentation ou le dépôt Git.
6. Prévoir un moyen d’administration qui ne dépend pas du SSID en cours de modification.

> [!warning] NPS sur le contrôleur de domaine
> Cette cohabitation a été retenue pour le laboratoire. En production, séparer NPS du contrôleur de domaine limite l’exposition et l’impact d’une panne. Restreindre les clients RADIUS et les règles de pare-feu aux équipements nécessaires.

## 4. Installation et autorisation de NPS dans Active Directory

### 5.1 Installer le rôle

Sur ADECOCERT, ouvrir **Gestionnaire de serveur > Gérer > Ajouter des rôles et fonctionnalités**. Choisir une installation basée sur un rôle, sélectionner le serveur local, puis ajouter **Services de stratégie et d’accès réseau > Serveur NPS** et les outils d’administration. Terminer l’assistant et ouvrir la console **Serveur de stratégie réseau**.

**Pourquoi ?** Le rôle fournit le service RADIUS et la console qui permet de définir les clients et les stratégies.

**État :** le rôle et la console NPS sont installés sur ADECOCERT.

### 5.2 Autoriser NPS à lire Active Directory

Dans la console NPS, faire un clic droit sur **NPS (local)**, choisir **Inscrire le serveur dans Active Directory**, puis confirmer. Vérifier que l’action est réussie.

**Pourquoi ?** Cette autorisation permet à NPS de récupérer les propriétés de compte et les appartenances aux groupes AD nécessaires à l’évaluation de la stratégie.

**État :** NPS évalue la condition de groupe AD et l’authentification Wi-Fi a abouti. Conserver la confirmation d’inscription dans les preuves du projet si elle est demandée.

### 5.3 Groupe d’accès

La stratégie autorise le groupe de sécurité `ECOCERT4\ServiceTech`. Ajouter uniquement les personnes autorisées à utiliser le Wi-Fi technique. Vérifier qu’un compte de test autorisé appartient au groupe et qu’un compte non membre est refusé.

**Pourquoi ?** Le groupe fournit un contrôle d’accès centralisé et révocable. Éviter d’autoriser tous les utilisateurs du domaine si le Wi-Fi est réservé à un service.

## 5. Certificat serveur NPS

Un modèle dédié `ECOCERT-Serveurs-Radius` a été créé à partir du modèle serveur existant puis publié par `ECOCERT-CA`. Le certificat a été inscrit sur ADECOCERT et sélectionné dans les propriétés PEAP de la stratégie NPS.

Paramètres documentés du modèle :

- usage prévu : **Authentification du serveur** ;
- sujet construit à partir des informations Active Directory, avec nom DNS dans le SAN ;
- clé RSA d’au moins 2048 bits ; clé privée non exportable ;
- compte ordinateur ADECOCERT autorisé à lire et inscrire le modèle ;
- durée configurée : 6 mois ; renouvellement configuré : 6 semaines.

Le terminal doit faire confiance à l’autorité émettrice `ECOCERT-CA` et vérifier l’identité du serveur NPS. Lors du test Mac, le certificat présenté portait le nom `ADECOCERT.local.ecocert4.fr`, était émis par `ECOCERT-CA` et a été approuvé pour le réseau de test.

**Pourquoi ?** PEAP établit un tunnel TLS entre le terminal et NPS avant l’authentification du compte. Le certificat permet au terminal de vérifier qu’il parle au bon serveur. Ne pas ignorer une alerte si le nom ou l’autorité ne correspondent pas.

## 6. Déclaration du point d’accès comme client RADIUS

Dans **Clients et serveurs RADIUS > Clients RADIUS**, déclarer chaque équipement qui envoie les requêtes vers NPS.

Pour le point d’accès observé :

- nom convivial : `AP-A1` ;
- adresse source RADIUS observée : `172.16.54.31` ;
- fabricant : **RADIUS Standard** ;
- état : **Activé** ;
- secret : secret aléatoire configuré des deux côtés, non consigné ici.

Utiliser l’adresse IP source réellement vue par NPS. Si plusieurs AP envoient directement des requêtes, déclarer chacun avec son adresse source exacte.

**Pourquoi ?** NPS ne traite que les requêtes de clients déclarés. Le secret partagé authentifie les échanges entre le point d’accès et NPS ; il ne s’agit pas du mot de passe de l’utilisateur.

## 7. Stratégie réseau NPS

La stratégie `WiFi - Service Technique - AD` est activée et placée avant les stratégies générales de refus. Elle contient les éléments suivants :

| Paramètre | Valeur |
| --- | --- |
| Condition de groupe | `ECOCERT4\ServiceTech` |
| Type d’accès | Accorder l’accès |
| Type de port NAS | Sans fil — IEEE 802.11 |
| Méthode EAP | Microsoft PEAP |
| Méthode interne | Mot de passe sécurisé — EAP-MSCHAPv2 |
| Certificat PEAP | Certificat serveur dédié NPS |

Dans **Stratégies > Stratégies réseau**, vérifier également l’ordre de traitement. Les méthodes faibles ou non nécessaires ne doivent pas être activées.

**Pourquoi ?** La stratégie relie le type de connexion, le groupe AD autorisé et la méthode d’authentification attendue. Un compte doit avoir un mot de passe valide et satisfaire la condition de groupe.
