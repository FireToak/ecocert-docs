---
description: Procédure générique de déploiement, filtrage inter-VLAN et sécurisation par ACL étendues sur commutateur Cisco de niveau 3.
---

# Configuration des ACL sur commutateur Cisco L3

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] "Informations"
>
> - **Auteur :** Louis MEDO
> - **Date :** 30/11/2026
> - **Domaine :** Réseau

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Concepts clés des ACL sur commutateur L3](#3-concepts-cles-des-acl-sur-commutateur-l3)
- [4. Définition des groupes d'objets (Object-Groups)](#4-definition-des-groupes-dobjets-object-groups)
- [5. Création de l'ACL étendue](#5-creation-de-lacl-etendue)
- [6. Application sur l'interface SVI](#6-application-sur-linterface-svi)
- [7. Vérification, exploitation et sauvegarde](#7-verification-exploitation-et-sauvegarde)

## 2. Contexte

Dans l'infrastructure CUB, le commutateur de niveau 3 (L3) assure le routage inter-VLAN via des interfaces virtuelles (**SVI**). Par défaut, tout trafic routé entre les VLANs est autorisé.

Le déploiement d'**ACL étendues (Access Control Lists)** permet d'appliquer le principe de moindre privilège en filtrant les flux aux couches 3 (IP) et 4 (TCP/UDP). Cette procédure définit un standard générique et réutilisable pour isoler les VLANs, contrôler l'accès aux services centraux (DNS, PKI, etc.) et encadrer la sortie Internet.

## 3. Concepts clés des ACL sur commutateur L3 {#3-concepts-cles-des-acl-sur-commutateur-l3}

Avant toute mise en production, les principes suivants doivent être maîtrisés :

| Notion | Description | Bonne pratique |
| :--- | :--- | :--- |
| **ACL Étendue** | Filtre sur IP source/destination, protocole et ports. | Toujours privilégier les ACL nommées étendues. |
| **Masque générique (Wildcard)** | Inverse du masque de sous-réseau (`0` = bit fixe, `255` = bit ignoré). | Ex: `/24` (`255.255.255.0`) $\rightarrow$ `0.0.0.255`. |
| **Sens `in` vs `out`** | `in` filtre le trafic entrant dans la SVI (avant routage) ; `out` filtre le trafic sortant. | Appliquer au plus près de la source (sens `in`). |
| **Implicit Deny** | Règle invisible `deny ip any any` présente à la fin de chaque ACL. | Tout ce qui n'est pas explicitement autorisé est bloqué. |
| **Filtrage Stateless** | Le commutateur L3 ne suit pas l'état des connexions (contrairement à un pare-feu). | Utiliser le mot-clé `established` pour les retours TCP. |

> [!warning] Ordre d'évaluation séquentiel
> Les règles (ACE) sont lues de haut en bas (par numéro de séquence). Dès qu'un paquet correspond à une règle, l'évaluation s'arrête. Placez toujours les règles les plus spécifiques en haut et les plus générales en bas.

## 4. Définition des groupes d'objets (Object-Groups) {#4-definition-des-groupes-dobjets-object-groups}

4.1. **Créer un groupe réseau pour les plages privées (RFC 1918).** L'utilisation d'`object-group` factorise la configuration et simplifie l'isolation inter-VLAN.

```cisco
configure terminal
object-group network RFC1918
 description PLAGES IP PRIVEES
 10.0.0.0 255.0.0.0
 172.16.0.0 255.240.0.0
 192.168.0.0 255.255.0.0
exit
```

- `object-group network <NOM>` : Crée un conteneur logique regroupant plusieurs réseaux ou hôtes.
- `description` : Ajoute un commentaire de documentation interne à l'objet.
- `<IP> <MASQUE>` : Définit les sous-réseaux inclus. Attention : dans un `object-group`, Cisco utilise le **masque de sous-réseau classique** (et non le masque générique).

## 5. Création de l'ACL étendue {#5-creation-de-lacl-etendue}

5.1. **Définir l'ACL nommée avec numéros de séquence.** Respecter la convention de nommage `ACL-VLAN<ID>-<ROLE>-<SENS>` et espacer les séquences de 10 en 10 pour permettre des insertions ultérieures sans recréer l'ACL.

```cisco
ip access-list extended ACL-VLAN<ID>-<ROLE>-IN
 10 remark [ RETOUR SESSIONS TCP ETABLIES ]
 10 permit tcp <RESEAU_SRC> <WILDCARD_SRC> any established
 20 remark [ ACCES SERVICES INTERNES (EX: HTTP / HTTPS) ]
 20 permit tcp <RESEAU_SRC> <WILDCARD_SRC> <RESEAU_DST> <WILDCARD_DST> eq www
 30 permit tcp <RESEAU_SRC> <WILDCARD_SRC> <RESEAU_DST> <WILDCARD_DST> eq 443
 40 remark [ ACCES SERVICES INFRASTRUCTURE (EX: DNS) ]
 40 permit udp <RESEAU_SRC> <WILDCARD_SRC> <RESEAU_DNS> <WILDCARD_DNS> eq domain
 50 remark [ BLOQUER RESEAUX PRIVES (Isolation Inter-VLAN) ]
 50 deny ip <RESEAU_SRC> <WILDCARD_SRC> object-group RFC1918
 60 remark [ ACCES INTERNET ]
 60 permit ip <RESEAU_SRC> <WILDCARD_SRC> any
exit
```

- `ip access-list extended <NOM>` : Crée ou édite une ACL étendue nommée.
- `<NUM> remark <TEXTE>` : Documente le rôle de la règle suivante (indispensable en production).
- `permit` / `deny` : Action appliquée au paquet correspondant.
- `tcp` / `udp` / `ip` : Protocole filtré (`ip` englobe TCP, UDP, ICMP, etc.).
- `established` : Autorise uniquement les paquets TCP portant les drapeaux `ACK` ou `RST` (réponses à une session déjà initiée).
- `eq <PORT>` : Filtre sur le port de destination (`www` = 80, `443` = HTTPS, `domain` = 53).
- `object-group RFC1918` : Appelle le groupe d'objets créé à l'étape 4 pour bloquer tout autre flux vers les réseaux privés.
- `any` : Correspond à n'importe quelle adresse IP (`0.0.0.0 255.255.255.255`).

> [!tip] Exemple concret (VLAN 85 - Bastion)
> Pour un VLAN 85 (`10.0.85.0/24`) accédant à une PKI (`10.0.84.0/24`) et un DNS (`172.16.54.0/24`) :
>
> - `<RESEAU_SRC> <WILDCARD_SRC>` => `10.0.85.0 0.0.0.255`
> - `<RESEAU_DST> <WILDCARD_DST>` => `10.0.84.0 0.0.0.255`
> - `<RESEAU_DNS> <WILDCARD_DNS>` => `172.16.54.0 0.0.0.255`

## 6. Application sur l'interface SVI

6.1. **Associer l'ACL à l'interface virtuelle du VLAN.** Une ACL créée n'a aucun effet tant qu'elle n'est pas liée à une interface.

```cisco
interface Vlan<ID>
 ip access-group ACL-VLAN<ID>-<ROLE>-IN in
exit
```

- `interface Vlan<ID>` : Entre dans le contexte de configuration de la SVI (ex: `interface Vlan85`).
- `ip access-group <NOM_ACL> in` : Applique l'ACL sur le trafic entrant dans la SVI (depuis les hôtes du VLAN vers le moteur de routage).

> [!warning] Vigilance sur le nommage et la perte d'accès
>
> - Le nom renseigné dans `ip access-group` doit correspondre **au caractère près** à celui de l'ACL (sensible à la casse). Si l'ACL n'existe pas, le filtrage est inactif.
> - Assurez-vous que votre flux d'administration (SSH/HTTPS) est autorisé avant d'appliquer une ACL sur un VLAN de management.

## 7. Vérification, exploitation et sauvegarde {#7-verification-exploitation-et-sauvegarde}

7.1. **Contrôler l'application et les compteurs de correspondance (hits).**

```cisco
show access-lists ACL-VLAN<ID>-<ROLE>-IN
show ip interface Vlan<ID> | include access list
```

- `show access-lists <NOM>` : Affiche les règles, leur numéro de séquence et le nombre de paquets ayant déclenché chaque ligne (`matches`).
- `show ip interface Vlan<ID>` : Confirme que l'ACL est bien attachée dans le bon sens (`Inbound access list is ...`).

7.2. **Sauvegarder la configuration en mémoire persistante.**

```cisco
copy running-config startup-config
```

- `copy running-config startup-config` : Écrit la configuration active (RAM) dans la mémoire non volatile (NVRAM) pour qu'elle persiste après un redémarrage.

> [!tip] Procédure de Rollback (Retour arrière)
> En cas d'incident en production, détachez immédiatement l'ACL sans la supprimer pour restaurer le trafic :
> `interface Vlan<ID>` => `no ip access-group ACL-VLAN<ID>-<ROLE>-IN in`
