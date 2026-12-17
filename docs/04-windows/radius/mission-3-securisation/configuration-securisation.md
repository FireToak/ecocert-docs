---
description: Sécuriser les secrets, le certificat PEAP, les flux et les journaux NPS.
---

# Mission 3 — Sécurisation et journalisation NPS/RADIUS

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] Informations
> - Auteur : Amine KADA
> - Date : 14/12/2026
> - Domaine : Windows Server, Active Directory, RADIUS et Wi-Fi 802.1X

---

## 1. Objectif

Protéger l’authentification Wi-Fi contre l’usurpation de client et de serveur, limiter les flux RADIUS, conserver des journaux utiles et vérifier la comptabilité.

## 2. Protéger le secret partagé

Le secret RADIUS doit être aléatoire, confidentiel et identique dans NPS et UniFi. Il est distinct du mot de passe AD. Les secrets qui sont apparus dans des captures ou messages pendant le dépannage doivent rester invalidés. Ne pas inscrire la valeur active dans cette documentation.

**Pourquoi ?** Le secret permet à NPS de reconnaître les clients RADIUS ; sa divulgation permettrait à un tiers de tenter d’usurper un équipement autorisé.

## 3. Restreindre les clients et les flux

Déclarer uniquement les équipements qui envoient les demandes RADIUS. Le point d’accès observé AP-A1 utilise l’adresse source 172.16.54.31. Dans les pare-feu Windows et intermédiaires, autoriser UDP 1812 et, si la comptabilité est utilisée, UDP 1813 depuis les seuls clients déclarés.

**Pourquoi ?** La restriction de source réduit les équipements capables d’interroger le serveur NPS hébergé sur le contrôleur de domaine.

## 4. Vérifier le certificat PEAP

Le serveur NPS utilise le certificat ECOCERT-Serveurs-Radius émis par ECOCERT-CA, avec l’identité DNS adecocert.local.ecocert4.fr. Les terminaux doivent approuver ECOCERT-CA et vérifier le nom du serveur dans leur profil 802.1X.

Lors du test Mac, le certificat présenté était ADECOCERT.local.ecocert4.fr, émis par ECOCERT-CA. L’utilisateur a confirmé que la connexion a ensuite fonctionné. Le déploiement automatique de la CA sur l’ensemble des appareils reste à valider.

**Pourquoi ?** PEAP chiffre l’échange d’identifiants dans un tunnel TLS. Vérifier le certificat évite de transmettre les identifiants à un serveur imposteur.

## 5. Journaliser l’authentification et la comptabilité

Dans les propriétés NPS, activer les journaux d’authentification et, si nécessaire, de comptabilité. Définir un emplacement protégé, une rotation, une durée de conservation et les personnes autorisées à consulter les traces.

Dans l’Observateur d’événements, corréler l’heure, l’utilisateur, le client RADIUS et le résultat. Pendant le dépannage, les événements 14 et 18 ont signalé des authentificateurs invalides ; la connexion a réussi ensuite après correction de la saisie, selon l’utilisateur. Lire le détail de chaque événement et ne pas assimiler les erreurs de dépannage au test final réussi.

**Pourquoi ?** Les événements permettent de comprendre les acceptations, les refus et les requêtes rejetées. Un journal activé ne garantit pas à lui seul une conservation suffisante.

## 6. Comptabilité RADIUS UDP 1813

Le profil UniFi ADECOCERT est configuré pour envoyer la comptabilité sur UDP 1813. Vérifier côté NPS la réception et l’enregistrement des événements de début et de fin de session. Une option activée dans UniFi ne prouve pas à elle seule que NPS reçoit les demandes.

**État :** configuration UniFi présente ; validation de bout en bout à effectuer.

## 7. Sauvegarde et retour arrière

Après validation, exporter la configuration NPS et sauvegarder le contrôleur UniFi dans un espace protégé. Conserver un moyen d’administration ne dépendant pas du SSID technique.

En cas d’échec, restaurer le profil UniFi ou revenir temporairement à la configuration Wi-Fi précédente. Ne pas désinstaller AD DS, renommer le contrôleur de domaine ni supprimer les certificats de l’autorité pour revenir sur le réglage du SSID.

## 8. Résultat et contrôles restants

L’utilisateur a confirmé que la connexion Wi-Fi fonctionnait après correction de ses identifiants. Restent à démontrer : filtrage effectif des ports, événement final d’acceptation, refus contrôlé d’un compte non autorisé, réception de la comptabilité UDP 1813, politique de conservation et restauration des sauvegardes.

La [recette de la Mission 3](recette-securisation.md) consigne ces contrôles.
