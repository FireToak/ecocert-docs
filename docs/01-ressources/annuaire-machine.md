# Annuaire machines

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] "Informations"
>
> - **Auteur :** Louis MEDO
> - **Date :** 23/09/2026
> - **Domaine :** Réseau

---

## Machines physiques

| Nom machine   | FQDN                            | Adresse IP                               |
| ---           | ---                             | ---                                      |
| AD            | ad.ecocert4.fr            | 172.16.54.1/24                                 |
| DHCP          | dhcp.ecocert4.fr          | 172.16.54.2/24                                 |
| ADCS          | adcs.ecocert4.fr          | 10.0.84.2/24                                   |
| WDS           | wds.ecocert4.fr           | 172.16.54.4/24                                 |
| PKI           | pki.ecocert4.fr           | 10.0.84.1/24                                   |
| BASTION       | bastion.ecocert4.fr       | 10.0.85.1/24                                   |
| GLPI          | glpi.ecocert4.fr          | 172.16.54.40/24                                |
| NAS           | nas.ecocert4.fr           | 172.16.54.20/24                                |
| STORMSHIELD   | stormshield.ecocert4.fr   | 192.168.14.254/29 (LAN), 172.16.32.14/24 (WAN) |
| WIFI          | wifi.ecocert4.fr          | 172.16.54.30/24                                |
| AP-A1         | ap-a1.ecocert4.fr         | 172.16.54.31/24                                |
| NS01          | ns01.ecocert4.fr          | 172.16.54.50/24                                |
| DNS01         | dns01.ecocert4.fr         | 172.16.54.51/24                                |

## Services

Les libellés ci-dessous reprennent les noms présents dans les liens documentés. Les résolutions de `glpi.ecocert4.fr` et `stormshield.ecocert4.fr` ont été observées ; vérifier séparément les noms et URL du NAS, du contrôleur UniFi et du bastion avant utilisation. Les noms AD internes en `local.ecocert4.fr` peuvent différer des noms de services.

| Nom services       | FQDN                                                                       | Adresse IP + Port                               |
| ---                | ---                                                                        | ---                                              |
| GLPI               | [glpi.ecocert4.fr](https://glpi.ecocert4.fr)            | [172.16.54.40](https://172.16.54.40)             |
| NAS                | [nas.ecocert4.fr](https://nas.ecocert4.fr)              | [172.16.54.20](https://172.16.54.20)             |
| STORMSHIELD      | [stormshield.ecocert4.fr](https://stormshield.ecocert4.fr/admin) | [192.168.14.254](https://192.168.14.254)         |
| Contrôleur Unifi   | [wifi.ecocert4.fr](https://wifi.ecocert4.fr:11443/login)            | [172.16.54.30:11443](https://172.16.54.30:11443) |
| BASTION   | [bastion.ecocert4.fr](https://bastion.ecocert4.fr/)            | [10.0.85.1](https://10.0.85.1/) |
