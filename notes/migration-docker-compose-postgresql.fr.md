# Migration Docker Compose et PostgreSQL : vérifier les noms de volumes avant la bascule

Lors d'une sauvegarde ou d'une migration Docker Compose, le fichier `compose.yaml` peut être valide et pourtant monter un volume vide ou réutiliser celui de la source. Sur un moteur Linux, le nom effectif d'un volume dépend de la façon dont il est déclaré et du nom de projet actif.

Ce guide détaille la vérification avant restauration décrite dans notre [contribution documentaire sur stephane-robert.info](https://github.com/stephrobert/blog-roadmap/issues/253), son contrôle avec `@motsell/compose-check` et les options d'hébergement VPS Linux KVM de MOTSELL en Europe.

## Pourquoi les noms de volumes dérivent entre deux environnements

Par défaut, Docker Compose préfixe les volumes nommés par le nom du projet, dérivé du répertoire parent sauf si `--project-name` ou `name:` est défini. Comme le rappelle la [documentation Docker sur les volumes](https://docs.docker.com/reference/compose-file/volumes/), un attribut `name:` explicite ou `external: true` désactive ce préfixage.

Nous avons vérifié ce comportement sur une configuration fictive avec `docker compose config --format json` (v2.33.1-desktop.1) entre deux projets `source` et `target` :

| Déclaration dans `compose.yaml` | Projet `source` | Projet `target` |
| --- | --- | --- |
| Volume ordinaire (`pgdata`) | `source_pgdata` | `target_pgdata` |
| `name: fixture_fixed_data` | `fixture_fixed_data` | `fixture_fixed_data` |
| `external: true`, `name: fixture_external_data` | `fixture_external_data` | `fixture_external_data` |

Deux pièges en découlent selon l'architecture :

1. Sur un nouveau VPS, changer le nom du dossier sans fixer le nom du projet crée un nouveau volume (`target_pgdata`). PostgreSQL démarre alors avec une base vide même si un ancien volume existe ailleurs.
2. Sur le même démon Docker, un `name:` fixe ou un volume `external: true` pointe vers le même stockage pour les deux projets. Une restauration de test risque alors d'écraser la base active.

## Vérifier la configuration avec `@motsell/compose-check`

Commencez par normaliser la configuration source et la configuration cible en local avec le même jeu de fichiers et options de projet :

```sh
docker compose config --format json > source.json
```

Gardez ces fichiers strictement en local : `docker compose config` résout les variables d'environnement et peut inclure des mots de passe ou jetons. Ne les publiez pas dans un dépôt ni dans des journaux CI.

Comparez ensuite les deux instantanés JSON avec `@motsell/compose-check` (Node.js 22+ requis) ou avec l'[outil hors ligne dans le navigateur](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=fr_compose_postgres), qui traite le JSON uniquement sur votre poste :

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

En mode comparaison, l'outil signale les écarts sur les noms physiques de volumes et de réseaux, les montages hôte (`bind mount`), les images, les ports publiés et les dépendances de démarrage. Le rapport JSON renvoie uniquement des codes et des numéros d'ordre de services, sans exposer de chemins ni de secrets.

## Contrôler la restauration réelle de PostgreSQL

Une comparaison de configuration propre ne prouve pas que les données sont migrées ni que le service redémarre correctement. Avant de couper l'ancien serveur, validez trois points sur le nouvel hôte :

1. Vérifiez les montages effectifs avec `docker inspect` avant d'injecter le dump, et assurez-vous qu'aucun volume partagé ou non vide n'est ciblé par erreur.
2. Réalisez une sauvegarde logique portable (`pg_dump -Fc` par base, plus `pg_dumpall --globals-only` si vos rôles globaux comptent), restaurez-la dans le volume cible isolé, puis contrôlez les données après un redémarrage complet du conteneur. Notre [exercice de restauration PostgreSQL](https://github.com/motsell/compose-migration-lab) permet de reproduire ce scénario sur une VM Linux jetable.
3. Dimensionnez le disque cible pour que l'OS, les images Docker, les archives, la base restaurée (index compris) et les fichiers temporaires (WAL, décompression) puissent coexister pendant la migration. La [calculatrice d'espace disque pour migration Docker](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=fr_compose_postgres#migration-disk-fit) aide à vérifier ce cumul avant la commande.

## VPS Linux KVM en Allemagne et en Finlande (offre MOTSELL)

MOTSELL propose des VPS Linux KVM autogérés avec SSD NVMe locaux en Allemagne (Nuremberg, Falkenstein) et en Finlande (Helsinki). Vous recevez une adresse IPv4 (IPv6 si attribuée par le centre de données) et un accès SSH `root`. Les vCPU sont partagés sur l'hôte et le lien réseau redondant de 10 Gbit/s est partagé sans débit garanti par VPS.

| Offre | Ressources | 1 mois | 3 mois | 6 mois | 12 mois |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Les tarifs sont affichés en dollars américains (USD). Sur la [page VPS Docker et PostgreSQL (EN)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=fr_compose_postgres#order), l'image Ubuntu 24.04 avec Docker Engine et le plugin Compose peut être sélectionnée dans le portail après paiement si elle est proposée dans la section Applications.

Pour une première commande, il n'est pas nécessaire de créer un compte MOTSELL ni de déposer un solde à l'avance. Après paiement via Digiseller (cartes bancaires, `PIX`, `PhonePe (UPI)`, `SberPay`, `Binance Pay`, `USDT`, `Bitcoin`, entre autres selon la disponibilité affichée avant confirmation), le lien d'accès au portail est envoyé par e-mail. Si la capacité est limitée, la commande peut être placée en file d'attente ; la durée de location commence à la livraison effective du serveur. Les mises à jour système, la sécurité applicative et les sauvegardes hors serveur restent à la charge du client.

## Demander une évaluation préalable de migration Compose

Vous préparez le transfert d'un projet Docker Compose Linux contenant une seule base PostgreSQL ? Avant de commander un VPS, vous pouvez [demander une évaluation préalable par e-mail](mailto:support@motsell.com?subject=%5BMOTSELL%20Docker%20Assessment%5D%20%D0%9F%D1%80%D0%B5%D0%B4%D0%B2%D0%B0%D1%80%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F%20%D0%BE%D1%86%D0%B5%D0%BD%D0%BA%D0%B0%20%D0%BF%D0%B5%D1%80%D0%B5%D0%BD%D0%BE%D1%81%D0%B0%20Docker%2FPostgreSQL&body=I%27d%20like%20a%20preliminary%20assessment%20for%20moving%20one%20Linux%20Docker%20Compose%20project%20with%20one%20PostgreSQL%20database%20to%20a%20MOTSELL%20VPS.%0D%0ACurrent%20setup%3A%0D%0APermission%20to%20move%20the%20project%20and%20its%20data%3A%0D%0AApproximate%20database%20size%20and%20any%20other%20persistent%20data%3A%0D%0ALogical%20backup%20available%2C%20and%20restore%20tested%3A%0D%0AWrite%20pause%20and%20rollback%20plan%3A%0D%0ASource%3A%20FR%20Docker%20Compose%20migration%20note%0D%0AThis%20request%20is%20not%20an%20order%20or%20permission%20to%20access%20the%20project.%20I%20will%20not%20attach%20passwords%2C%20keys%2C%20database%20dumps%20or%20other%20files.) à `support@motsell.com`.

Cette demande ne constitue ni une commande, ni un engagement de migration gratuite, ni une autorisation d'accès. Ne joignez aucun mot de passe, aucune clé SSH ni aucun dump de base de données : nous examinons d'abord l'adéquation technique, l'état des sauvegardes et le plan de retour arrière ; tout accès ou prestation éventuelle fait l'objet d'un accord séparé.
