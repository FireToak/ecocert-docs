# Recette — Mission 3 : sécurisation et journalisation

![Bannière ECOCERT](https://ecocert.bts.loutik.fr/assets/banniere_ecocert.png)

---

> [!note] Informations
> - Auteur : Amine KADA
> - Date : 14/12/2026
> - Domaine : Sécurité Windows, RADIUS et journalisation
> - Serveur : ADECOCERT — 172.16.54.1

## 1. Contexte du test

Cette recette vérifie la confidentialité du secret, le filtrage des flux, la confiance au certificat, l’exploitation des journaux, la comptabilité et le retour arrière.

## 2. Procédures de validation

| ID | Contrôle | Résultat attendu | Résultat observé | Statut |
| --- | --- | --- | --- | --- |
| SEC-01 | Confirmer que le secret actif a été renouvelé dans NPS et UniFi, sans le révéler. | Même secret actif des deux côtés ; anciennes valeurs invalidées ; aucune valeur dans les documents. | Renouvellement confirmé par l’utilisateur ; secret non consigné. | ☒ Renouvelé |
| SEC-02 | Examiner les règles pare-feu vers ADECOCERT pour UDP 1812 et 1813. | Flux limités aux clients RADIUS déclarés. | Aucune preuve de contrôle fournie. | ☐ À vérifier |
| SEC-03 | Contrôler la validation du certificat NPS par les terminaux. | ECOCERT-CA approuvée et identité du serveur vérifiée. | Mac a affiché le certificat ADECOCERT.local.ecocert4.fr émis par ECOCERT-CA ; connexion ensuite réussie. | ☒ Test Mac réussi |
| LOG-01 | Retrouver l’événement NPS correspondant à une authentification réussie. | Décision, compte et heure corrélables. | Connexion réussie confirmée, mais preuve de l’événement final non archivée. | ☐ À documenter |
| LOG-02 | Tester un compte autorisé avec un mauvais mot de passe contrôlé, puis lire le motif NPS. | Accès refusé, aucun accès réseau et motif exploitable. | À réaliser avec un compte de test pour éviter un verrouillage. | ☐ À exécuter |
| LOG-03 | Tester un compte valide absent de ECOCERT4\ServiceTech. | Accès refusé par la stratégie de groupe. | Essai et preuve non fournis. | ☐ À exécuter |
| LOG-04 | Vérifier la réception des demandes de comptabilité UDP 1813 dans NPS. | Enregistrements de début/fin de session corrélables. | Accounting Servers activé dans UniFi ; réception NPS non démontrée. | ☐ À vérifier |
| OPS-01 | Vérifier rotation, capacité, permissions et conservation des journaux. | Durée documentée et stockage protégé. | Non documentés. | ☐ À vérifier |
| OPS-02 | Vérifier export NPS et sauvegarde UniFi utilisables pour un retour arrière. | Sauvegardes protégées et restauration possible sans modifier AD DS/DNS. | Non documenté. | ☐ À vérifier |

Les événements 14 et 18 vus pendant le dépannage correspondaient aux essais en échec avant la correction. Ne pas les présenter comme le résultat de la connexion finale.

## 3. Décision

**Conforme avec réserves.** L’authentification fonctionne selon confirmation de l’utilisateur. Le filtrage pare-feu, les journaux finaux, les refus contrôlés, la comptabilité 1813, la conservation et le retour arrière restent à démontrer.

Procédure associée : [Sécurisation et journalisation de NPS/RADIUS](configuration-securisation.md).
