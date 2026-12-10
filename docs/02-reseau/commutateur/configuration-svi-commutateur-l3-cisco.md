---
description: Procédure générique de configuration d'une passerelle (SVI), du routage inter-VLAN et de la route par défaut sur commutateur Cisco L3.
---

# Configuration d'une passerelle sur commutateur Cisco L3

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
- [3. Prérequis et activation du routage IP](#3-prerequis-et-activation-du-routage-ip)
- [4. Création du VLAN et de l'interface SVI (Passerelle)](#4-creation-du-vlan-et-de-linterface-svi-passerelle)
- [5. Configuration de la route par défaut](#5-configuration-de-la-route-par-defaut)
- [6. Vérification et sauvegarde](#6-verification-et-sauvegarde)

## 2. Contexte

Dans l'infrastructure CUB, le commutateur de niveau 3 (L3) joue le rôle de **passerelle par défaut** pour les différents sous-réseaux (VLANs) via des interfaces virtuelles appelées **SVI (Switched Virtual Interfaces)**.

Cette procédure standardise l'activation du routage matériel, la création d'une passerelle pour un VLAN donné, le relais DHCP éventuel et le routage par défaut vers le pare-feu ou routeur de bordure.

## 3. Prérequis et activation du routage IP {#3-prerequis-et-activation-du-routage-ip}

3.1. **Activer la fonction de routage IP sur le commutateur.** Par défaut, certains commutateurs Cisco L3 opèrent uniquement en niveau 2.

```cisco
configure terminal
ip routing
```

- `configure terminal` : Passe en mode de configuration globale.
- `ip routing` : Active la table de routage IPv4 et le routage inter-VLAN sur le commutateur.

> [!note] Différence `ip routing` vs `ip default-gateway`
> La commande `ip default-gateway` ne s'utilise que sur un commutateur **L2** (sans routage). Dès que `ip routing` est actif, le commutateur utilise exclusivement sa table de routage (`ip route`).

## 4. Création du VLAN et de l'interface SVI (Passerelle) {#4-creation-du-vlan-et-de-linterface-svi-passerelle}

4.1. **Déclarer le VLAN dans la base locale.** Une SVI ne peut pas passer à l'état `up/up` si le VLAN correspondant n'existe pas ou n'est assigné à aucun port actif (accès ou trunk).

```cisco title="Création du VLAN"
vlan <ID>
 name <NOM_VLAN>
exit
```

- `vlan <ID>` : Crée le VLAN identifié par son numéro (ex: `85`).
- `name <NOM_VLAN>` : Attribue un nom explicite au VLAN (ex: `BASTION`).

4.2. **Configurer l'interface SVI servant de passerelle.** L'adresse IP configurée ici sera la passerelle par défaut renseignée sur les postes et serveurs du VLAN.

```cisco title="Configuration de la SVI" hl_lines="3 5"
interface Vlan<ID>
 description PASSERELLE VLAN <ID> - <ROLE>
 ip address <IP_PASSERELLE> <MASQUE>
 ip helper-address <IP_SERVEUR_DHCP>
 no shutdown
exit
```

- `interface Vlan<ID>` : Crée et ouvre le contexte de configuration de l'interface virtuelle du VLAN.
- `description <TEXTE>` : Documente le rôle de l'interface.
- `ip address <IP_PASSERELLE> <MASQUE>` : Assigne l'adresse IP de passerelle et son masque de sous-réseau (ex: `10.0.85.254 255.255.255.0`).
- `ip helper-address <IP_SERVEUR_DHCP>` : *(Optionnel)* Convertit les requêtes broadcast DHCP du VLAN en unicast vers un serveur DHCP situé dans un autre réseau.
- `no shutdown` : Active administrativement l'interface SVI.

## 5. Configuration de la route par défaut {#5-configuration-de-la-route-par-defaut}

5.1. **Définir la passerelle de dernier recours du commutateur.** Permet d'acheminer tout trafic destiné à un réseau inconnu (ex: Internet) vers le pare-feu ou routeur principal.

```cisco title="Route statique par défaut"
ip route 0.0.0.0 0.0.0.0 <IP_NEXT_HOP>
```

- `ip route` : Déclare une route statique dans la table de routage.
- `0.0.0.0 0.0.0.0` : Désigne n'importe quel réseau de destination (route par défaut).
- `<IP_NEXT_HOP>` : Adresse IP du routeur ou pare-feu suivant, joignable sur un réseau directement connecté au commutateur.

## 6. Vérification et sauvegarde {#6-verification-et-sauvegarde}

6.1. **Contrôler l'état de la SVI et de la table de routage.**

```cisco title="Commandes de vérification"
show ip interface brief | include Vlan
show ip route
ping <IP_NEXT_HOP>
```

- `show ip interface brief` : Vérifie que `Vlan<ID>` affiche bien l'IP configurée ainsi que le statut `up` et le protocole `up`.
- `show ip route` : Confirme la présence du réseau directement connecté (`C`), de l'IP locale (`L`) et de la route par défaut (`S*`).
- `ping <IP_NEXT_HOP>` : Valide la connectivité L3 vers le routeur ou pare-feu de bordure.

> [!warning] État `up/down` sur une SVI
> Si la SVI reste en état `up/down` malgré le `no shutdown`, vérifiez qu'au moins un port physique appartenant à ce VLAN (en mode `access` ou `trunk` autorisant ce VLAN) est connecté et à l'état `up`.

6.2. **Sauvegarder la configuration en mémoire persistante.**

```cisco
copy running-config startup-config
```

- `copy running-config startup-config` : Enregistre la configuration active (RAM) dans la NVRAM pour survivre à un redémarrage.
