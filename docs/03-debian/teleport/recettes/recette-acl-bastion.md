# Fiche recette - Vérification des ACL du réseau Bastion (VLAN 85)

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] "Informations"
>
> - **Auteur :** Louis MEDO
> - **Date :** 10/12/2026
> - **Domaine :** Sécurité Réseau

---

## 1. Contexte du test

Cette fiche vise à valider le filtrage réseau appliqué en entrée du VLAN 85 (réseau Bastion `10.0.85.0/24`) via l'ACL étendue `ACL-VLAN85-BASTION-IN`. Les tests doivent être exécutés depuis un hôte du VLAN 85 afin de vérifier la conformité des flux (couches 3 et 4 du modèle OSI) :

| Flux | Destination | Protocole / Port | Action attendue |
| :--- | :--- | :--- | :--- |
| PKI (Web) | `10.0.84.0/24` | TCP 80, 443 | :lucide-check: Autorisé |
| DNS (Prod) | `172.16.54.0/24` | UDP 53 | :lucide-check: Autorisé |
| RDP (Prod) | `172.16.54.0/24` | TCP/UDP 3389 | :lucide-check: Autorisé |
| RDP (PKI Windows) | `10.0.84.2` (`MACHINES_PKI_WINDOWS`) | TCP/UDP 3389 | :lucide-check: Autorisé |
| Réseaux privés | `RFC1918` (autres flux) | IP (tout) | :lucide-x: Bloqué |
| Internet | `any` (hors RFC1918) | IP (tout) | :lucide-check: Autorisé |

> [!tip] Prérequis
> L'option `-Pn` est indispensable avec `nmap` dans ce contexte : l'ICMP étant bloqué par la règle 80, `nmap` considérerait autrement les hôtes comme injoignables et n'exécuterait pas le scan de ports.

## 2. Procédures de validation

### 2.1. Accès HTTPS vers les serveurs PKI

**Objectif :** Vérifier que le VLAN 85 peut joindre le serveur PKI (`10.0.84.1`) sur le port TCP 443.

**Commande utilisée :**

```bash title="Scan TCP 443 vers PKI avec Nmap"
nmap -Pn -n -p 443 10.0.84.1
```

- `nmap` : Outil d'exploration réseau et de scan de ports.
- `-Pn` : Désactive la découverte d'hôte (ping) et force le scan du port même sans réponse ICMP.
- `-n` : Désactive la résolution DNS inverse (accélère l'exécution).
- `-p 443` : Cible uniquement le port TCP 443 (HTTPS).
- `10.0.84.1` : Adresse IP du serveur PKI cible.

**Résultat attendu :**

```bash
PORT    STATE SERVICE
443/tcp open  https
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.2. Résolution DNS vers la zone Production

**Objectif :** Vérifier que les requêtes DNS en UDP (port 53) vers la zone Production (`172.16.54.0/24`) sont autorisées.

**Commande utilisée :**

```bash title="Requête DNS UDP vers Production"
dig @172.16.54.51 bastion.ecocert4.fr +short +time=3
```

- `dig` : Outil d'interrogation de serveurs DNS.
- `@172.16.54.51` : Spécifie l'adresse IP du serveur DNS cible dans la zone Production.
- `bastion.ecocert4.fr` : Nom de domaine à résoudre.
- `+short` : Affiche uniquement la réponse (adresse IP) sans les en-têtes complets.
- `+time=3` : Fixe le délai d'attente de la requête à 3 secondes.

**Résultat attendu :**

```bash
10.0.85.1
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.3. Accès RDP vers la zone Production (Règles 50 et 51)

**Objectif :** Valider l'ouverture du port 3389 (TCP et UDP) depuis le Bastion vers un serveur de la zone Production (`172.16.54.1`).

**Commande utilisée :**

```bash title="Scan RDP (TCP et UDP) vers Production"
sudo nmap -Pn -n -sT -sU -p 3389 172.16.54.1
```

- `sudo` : Privilèges administrateur requis par `nmap` pour effectuer un scan UDP (`-sU`).
- `-Pn` : Ignore la phase de ping (découverte d'hôte).
- `-n` : Désactive la résolution DNS.
- `-sT` : Effectue un scan TCP Connect (handshake complet).
- `-sU` : Effectue un scan UDP.
- `-p 3389` : Cible uniquement le port 3389 (RDP).

**Résultat attendu :**

```bash
PORT     STATE         SERVICE
3389/tcp open          ms-wbt-server
3389/udp open|filtered ms-wbt-server
```

> [!info] État `open|filtered` en UDP
> L'UDP étant sans connexion, `nmap` affiche `open|filtered` lorsqu'il ne reçoit ni réponse applicative ni rejet ICMP. La validation finale du flux UDP se confirme via les compteurs de l'ACL (section 2.7).

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.4. Accès RDP restreint au serveur PKI Windows (Règles 60, 61 et 80)

**Objectif :** Confirmer que le RDP (TCP 3389) est autorisé vers `10.0.84.2` (`MACHINES_PKI_WINDOWS`), mais bloqué (`filtered`) vers un autre hôte du même sous-réseau PKI (ex. `10.0.84.3`).

**Commande utilisée :**

```bash title="Scan RDP autorisé (10.0.84.2) et bloqué (10.0.84.3)"
nmap -Pn -n -p 3389 10.0.84.2 10.0.84.3
```

- `nmap` : Scanner de ports.
- `-Pn -n` : Force le scan sans ping et sans résolution DNS.
- `-p 3389` : Cible le port TCP 3389.
- `10.0.84.2 10.0.84.3` : Scanne successivement l'hôte autorisé et l'hôte non autorisé.

**Résultat attendu :**

```bash
Nmap scan report for 10.0.84.2
PORT     STATE SERVICE
3389/tcp open  ms-wbt-server

Nmap scan report for 10.0.84.3
PORT     STATE    SERVICE
3389/tcp filtered ms-wbt-server
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.5. Isolation Inter-VLAN / Blocage RFC1918 (Règle 80)

**Objectif :** Vérifier que tout flux non explicitement autorisé vers les réseaux privés (RFC1918) est bloqué (ex. ICMP et SSH vers la zone Production).

**Commande utilisée :**

```bash title="Test de blocage ICMP et SSH vers RFC1918"
ping -c 3 -W 2 172.16.54.10
nmap -Pn -n -p 22 172.16.54.10
```

- `ping -c 3 -W 2` : Envoie 3 requêtes ICMP avec un timeout de 2 secondes par paquet.
- `nmap -Pn -n -p 22` : Scanne le port TCP 22 (SSH) sans ping préalable ni résolution DNS.

**Résultat attendu :**

```bash
3 packets transmitted, 0 received, 100% packet loss, time 2045ms

PORT   STATE    SERVICE
22/tcp filtered ssh
```

> [!warning] Comportement du filtrage
> L'état `filtered` dans `nmap` confirme qu'un équipement réseau (ici l'ACL du routeur) bloque les paquets et empêche d'atteindre le port cible.

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.6. Accès Internet (Règle 90)

**Objectif :** Valider que le trafic à destination d'Internet (hors plages RFC1918) est autorisé.

**Commande utilisée :**

```bash title="Test de connectivité Internet"
ping -c 4 1.1.1.1
```

- `ping` : Teste la joignabilité IP de bout en bout.
- `-c 4` : Envoie exactement 4 paquets ICMP.
- `1.1.1.1` : Adresse IP publique (Cloudflare DNS) située hors des plages RFC1918.

**Résultat attendu :**

```bash
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.7. Vérification des compteurs ACL sur l'équipement réseau (Routeur / Switch L3)

**Objectif :** Confirmer côté équipement réseau que les règles de l'ACL `ACL-VLAN85-BASTION-IN` (y compris la règle `deny`) ont bien intercepté les flux de test.

**Commande utilisée :**

```bash title="Affichage des compteurs de correspondance (Cisco IOS)"
show access-lists ACL-VLAN85-BASTION-IN
```

- `show access-lists` : Affiche la configuration active des listes de contrôle d'accès et le nombre de paquets correspondants (*matches*).
- `ACL-VLAN85-BASTION-IN` : Filtre l'affichage uniquement sur l'ACL du VLAN 85.

**Résultat attendu :**

```bash
Extended IP access list ACL-VLAN85-BASTION-IN
    10 permit tcp 10.0.85.0 0.0.0.255 any established (X matches)
    20 permit tcp 10.0.85.0 0.0.0.255 10.0.84.0 0.0.0.255 eq www (X matches)
    30 permit tcp 10.0.85.0 0.0.0.255 10.0.84.0 0.0.0.255 eq 443 (X matches)
    40 permit udp 10.0.85.0 0.0.0.255 172.16.54.0 0.0.0.255 eq domain (X matches)
    50 permit tcp 10.0.85.0 0.0.0.255 172.16.54.0 0.0.0.255 eq 3389 (X matches)
    51 permit udp 10.0.85.0 0.0.0.255 172.16.54.0 0.0.0.255 eq 3389 (X matches)
    60 permit tcp 10.0.85.0 0.0.0.255 object-group MACHINES_PKI_WINDOWS eq 3389 (X matches)
    61 permit udp 10.0.85.0 0.0.0.255 object-group MACHINES_PKI_WINDOWS eq 3389 (X matches)
    62 permit udp 10.0.85.0 0.0.0.255 object-group MACHINES_AD_WINDOWS eq 636 (X matches)
    63 permit tcp 10.0.85.0 0.0.0.255 object-group MACHINES_AD_WINDOWS eq 636 (X matches)
    80 deny ip 10.0.85.0 0.0.0.255 object-group RFC1918 (X matches)
    90 permit ip 10.0.85.0 0.0.0.255 any (X matches)
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................
