# Syllabus : La stack ELK

## 1. Fiche signalétique

| Rubrique | Valeur |
| --- | --- |
| Intitulé | La stack ELK |
| Titre visé | RNCP40573, "Expert en informatique et systèmes d'information", niveau 7, délivré par 3W ACADEMY |
| Bloc optionnel visé | Aucun |
| Durée | 3 jours, soit 21 h |
| Langue | Français |
| Public | Apprenants préparant le titre RNCP40573, sans bloc optionnel déclaré |
| Mode de déroulement | Mixte : présentiel, distanciel ou combinaison des deux |
| Encadrement | Formation animée par un formateur ou une formatrice |
| Version du cours | v1.1.3 |

## 2. Public visé

Le module s'adresse aux apprenants qui préparent le titre RNCP40573 "Expert en
informatique et systèmes d'information", niveau 7, délivré par 3W ACADEMY.
Aucun bloc optionnel n'est déclaré pour ce module : le public visé est celui du
titre, sans spécialisation optionnelle déclarée.

## 3. Prérequis

- Savoir écrire et exécuter des scripts **Python** (Python 3.10 minimum ; 3.12
  ou plus récent recommandé), avec un environnement virtuel `venv`.
- Maîtriser les bases de **Docker** et de **Docker Compose v2** : lancer une
  stack multi-services, lire les journaux, arrêter et recréer les conteneurs.
- Connaître les bases d'une base **NoSQL orientée document** (JSON, MongoDB) :
  document, collection, schéma optionnel.
- Disposer d'un compte **GitHub** et savoir créer un dépôt, committer et pousser.
- Pour le TP2 : avoir terminé le TP1 du module (stack Docker fonctionnelle et
  index `offres` créé avec son mapping strict).

## 4. Objectifs pédagogiques et contribution au titre

### 4.1 Objectifs pédagogiques

À la fin du module, l'apprenant sait :

1. Déployer Elasticsearch, Kibana et Logstash avec Docker Compose et dialoguer
   avec Elasticsearch par l'API REST.
2. Modéliser un index : mapping explicite, choix entre `text` et `keyword`,
   sous-champs, mode `dynamic: strict`.
3. Écrire des requêtes Query DSL (`match`, `term`, `bool`, `range`,
   `geo_distance`), comprendre le rôle des analyseurs et le score BM25.
4. Produire des agrégations (`terms`, `range`, `date_histogram`, métriques) et
   des requêtes ES|QL.
5. Ingérer des données en masse de façon idempotente, d'abord avec le client
   Python, puis avec Logstash.
6. Écrire et tester des pipelines Logstash (`file`, `grok`, `date`, `mutate`,
   `useragent`), au format ECS, vers un index ou un data stream.
7. Superviser et fiabiliser la stack et l'ingestion : santé du cluster, API de
   supervision, file persistée, *dead letter queue*, compte à moindres
   privilèges.
8. Explorer, enquêter et visualiser dans Kibana (Discover, KQL, ES|QL, Lens,
   tableaux de bord, Maps) pour analyser des logs et restituer un incident.

### 4.2 Contribution au titre RNCP40573

Le module travaille les compétences suivantes du titre :

| Bloc | Compétence travaillée |
| --- | --- |
| BC01 : Définir une stratégie de systèmes d'information | Comparer les types d'architectures, identifier leurs cas d'usage et schématiser leurs interactions |
| BC01 : Définir une stratégie de systèmes d'information | Analyser les composants d'une architecture, leurs fonctions et interactions, évaluer leurs performances et proposer des améliorations |

Le module couvre en outre des compétences de blocs optionnels non déclarés :

| Bloc | Compétence travaillée |
| --- | --- |
| BC04 (option) : Manager la cybersécurité des systèmes, applications et bases de données | Mener une analyse d'incident à partir des preuves pour en déterminer l'origine et l'impact |
| BC04 (option) : Manager la cybersécurité des systèmes, applications et bases de données | Identifier et alimenter des indicateurs d'activité pour le pilotage |
| BC05 (option) : Construire et implémenter des modèles de big data et d'IA | Analyser volume, vélocité et variété des données pour définir une stratégie d'analyse |
| BC05 (option) : Construire et implémenter des modèles de big data et d'IA | Extraire, transformer et charger des données, en évaluer la qualité et la pertinence |
| BC05 (option) : Construire et implémenter des modèles de big data et d'IA | Concevoir une base de données adaptée aux traitements analytiques |
| BC06 (option) : Concevoir et déployer des infrastructures DevOps automatisées | Mettre en œuvre une stratégie de monitoring et d'observabilité pour anticiper les incidents |

## 5. Programme

Le module se déroule sur trois journées de 7 h, de 9 h 00 à 12 h 30 et de
13 h 30 à 17 h 00. Il suit l'ordre du support : le TP1, puis le cours, puis le
TP2. Les renvois "TP1, ex. x.y" et "TP2, ex. x.y" du support désignent les
exercices de chaque TP.

### Jour 1 : TP1, introduction à Elasticsearch (7 h)

| Horaire | Phase |
| --- | --- |
| 09:00-12:30 | Mise en place de la stack Elasticsearch et Kibana en Docker, exercice 0, partie 1 : concepts, CRUD et mapping |
| 12:30-13:30 | Pause déjeuner |
| 13:30-17:00 | Parties 2 à 4 : ingestion en Python, recherche et analyseurs, agrégations ; mini-défi et restitution |

Le TP1 se conclut par le mini-défi "un moteur de recherche en ligne de
commande" et la remise du dépôt GitHub personnel.

### Jour 2 : cours, reprise et approfondissement (7 h)

| Horaire | Phase |
| --- | --- |
| 09:00-12:30 | Chapitres 1 à 11 : stack ELK, modèle de données, API REST, cluster, écriture, analyseurs, mapping, ingestion en masse, recherche, agrégations, ES\|QL |
| 12:30-13:30 | Pause déjeuner |
| 13:30-17:00 | Chapitres 12 à 16 : Kibana, des offres aux logs, Logstash, index ou data stream, exploitation de la stack ; préparation du TP2 |

### Jour 3 : TP2, ingestion et analyse de logs avec Logstash (7 h)

| Horaire | Séquence |
| --- | --- |
| 09:00-09:45 | Mise en place : compte Logstash, premier pipeline (exercice 0) |
| 09:45-10:45 | Partie 1 : recharger les offres avec Logstash |
| 10:45-11:00 | Pause |
| 11:00-12:30 | Partie 2 : superviser et fiabiliser |
| 12:30-13:30 | Pause déjeuner |
| 13:30-15:00 | Partie 3 : transformer les logs d'accès |
| 15:00-15:15 | Pause |
| 15:15-16:15 | Partie 4 : enquête dans Kibana |
| 16:15-17:00 | Partie 5 : tableau de bord et restitution |

La journée se termine par la restitution du tableau de bord et du rapport
d'incident.

## 6. Méthodes pédagogiques

- **Animation par un formateur ou une formatrice** : la formation est animée
  par un formateur ou une formatrice, en présentiel, à distance ou en mode
  mixte selon le déroulement retenu.
- **Alternance d'apports courts et de mise en pratique** : chaque notion du
  cours est reliée à un exercice du TP1 ou du TP2.
- **Cas fil rouge** : un site de recrutement, d'abord étudié à travers ses
  offres d'emploi (TP1), puis à travers ses logs d'accès (TP2). L'enquête porte
  sur un incident d'exploitation et une activité suspecte.
- **Travail en autonomie guidée** : les apprenants complètent des squelettes
  fournis (`ingest.py`, `search.py`, `offres.conf`, `web.conf`) et vérifient
  chaque étape par des requêtes et des commandes.
- **Dépôt GitHub personnel** : commits réguliers après chaque partie, dépôt
  transmis au formateur en fin de TP.
- **Restitution** : présentation du tableau de bord et du rapport d'incident à
  l'oral, en binôme ou à titre individuel.
- **Auto-évaluation** : questions du support de cours avec corrigé.

## 7. Moyens

- Un poste de travail par apprenant avec **Docker** et **Docker Compose v2**,
  au moins **4 Go de RAM** disponibles et les ports **9200**, **5601** et
  **9600** libres.
- **Python 3.12 ou plus récent**, un environnement virtuel `venv` et les
  dépendances du kit (`requirements.txt`).
- **Git** et un compte **GitHub** pour le dépôt personnel de livrables.
- Un navigateur web pour Kibana.
- La stack **Elastic 9.5.4** : Elasticsearch, Kibana et Logstash, dans la même
  version.
- Les kits de TP : fichiers Docker Compose, jeux de données, squelettes Python
  et Logstash.
- Les supports : support de cours, diapositives, énoncés du TP1 et du TP2.
- Le mode de déroulement est **mixte** : la formation peut se tenir en
  présentiel, à distance ou en combinaison des deux. Un formateur ou une
  formatrice accompagne les apprenants ; selon le mode, il ou elle intervient
  sur place ou à distance.

## 8. Modalités d'évaluation

L'évaluation est continue et s'appuie sur les deux TP. Chaque TP est noté sur
20 selon le barème de son énoncé. Une pénalité de -2 points s'applique en cas de
secret versionné dans Git.

### Livrables

- **TP1**, dans le dépôt GitHub personnel : `requetes/partie1.txt`,
  `requetes/partie3.txt`, `requetes/partie4.txt`, `ingest.py`, `search.py` et
  `REPONSES.md`. Le fichier `.env` ne doit pas être versionné.
- **TP2**, dans le même dépôt : `docker-compose.override.yml`,
  `logstash/config/pipelines.yml`, `logstash/pipeline/offres.conf`,
  `logstash/pipeline/web.conf`, `requetes/logstash.txt`,
  `requetes/enquete.txt`, `REPONSES.md` et
  `captures/tableau-de-bord.png`. Les fichiers `.env` et `data/access.log` ne
  doivent pas être versionnés.

### TP1 : Introduction à Elasticsearch

| Critère | Points |
| --- | --- |
| Partie 1 : requêtes et réponses (CRUD, mapping dynamique) | 3 |
| Mapping `offres` : types, sous-champs `brut` et `texte`, `dynamic: strict` | 3 |
| `ingest.py` : lecture en flux, `_id` stable, `--reset`, erreurs affichées | 4 |
| Partie 3 : `match`/`term` expliqués, `bool` correcte, géo, surlignage | 4 |
| Partie 4 : agrégations imbriquées, `date_histogram`, `range` | 3 |
| `search.py` : filtres, facettes, pagination | 3 |
| Pénalité : secret versionné dans Git | -2 |

### TP2 : Ingestion et analyse de logs avec Logstash

| Critère | Points |
| --- | --- |
| Mise en place : rôle à moindres privilèges, secret hors du code | 2 |
| `offres.conf` : entrée `file` sûre, `_id` métier, champs parasites supprimés ; idempotence expliquée | 4 |
| Partie 2 : supervision, DLQ mise en œuvre et expliquée, rôle de `pipelines.yml` | 3 |
| `web.conf` : `grok`, `date`, `useragent`, identifiant d'offre, data stream ; vérifications de l'exercice 3.4 | 5 |
| Partie 4 : incident et activité suspecte correctement caractérisés, requêtes fournies | 4 |
| Partie 5 : tableau de bord complet et restitution | 2 |
| Pénalité : secret versionné dans Git | -2 |

### Auto-évaluation

Le support de cours propose onze questions d'auto-évaluation avec leur corrigé.
Cette auto-évaluation n'est pas notée.

## 9. Accessibilité

Les supports sont fournis en **Markdown** : ils sont textuels, structurés par
titres et lisibles par un lecteur d'écran. Les consignes, les commandes et les
sorties attendues sont également textuelles. Les TP se déroulent sur un poste
de travail avec Docker et un navigateur ; ils demandent la lecture de documents,
la saisie de commandes et l'usage d'une interface web.

Le module peut se dérouler en présentiel, à distance ou en mode mixte. En
présentiel, les apprenants disposent d'un poste de travail ; à distance, les
mêmes travaux pratiques se font sur leur poste avec Docker et un navigateur,
accompagnés par le formateur ou la formatrice. Les aménagements individuels sont
organisés avec l'organisme de formation.

## 10. Ressources

### Chapitres du support de cours

| Chapitre | Résumé | Portée pédagogique |
| --- | --- | --- |
| 1. La stack ELK | Présente Elasticsearch, Logstash et Kibana, leur rôle, leur histoire, leurs licences et leurs usages adaptés ou non. Il situe la stack par rapport à un besoin de recherche métier ou d'analyse d'événements. | Objectif 1 : donne la vue d'ensemble des trois briques et de leurs interactions, préalable au déploiement ; fournit aussi la comparaison d'architectures travaillée par le bloc BC01. |
| 2. Le modèle de données d'Elasticsearch | Définit le document, le champ et l'index, ainsi que les métadonnées d'un document, et compare le modèle à MongoDB et à SQL. Il montre aussi les index système. | Objectif 2 : fournit les notions de document, de champ et de métadonnées qui fondent la modélisation d'un index. |
| 3. Dialoguer avec Elasticsearch : l'API REST | Décrit l'anatomie d'une requête HTTP, les codes de réponse et les outils disponibles : Dev Tools, curl, client HTTP et client Python. | Objectif 1 : apprend à formuler et à lire une requête HTTP, base de tous les exercices des deux TP. |
| 4. Le cluster : nœuds, shards, répliques | Explique les nœuds, les shards, les répliques, les rôles et les états de santé du cluster, puis le diagnostic d'allocation. | Objectifs 1 et 7 : relie le déploiement à la santé du cluster et au diagnostic des shards ; sert l'analyse des composants du bloc BC01. |
| 5. Écrire : du document au segment | Suit le chemin d'une écriture, du nœud coordinateur au segment Lucene, et explique le refresh, le flush, le merge, les versions et la concurrence. | Objectifs 2 et 5 : explique le refresh et l'idempotence, nécessaires pour comprendre la visibilité et la stabilité des données ingérées. |
| 6. Indexer du texte : analyseurs et index inversé | Montre l'index inversé, les étapes d'un analyseur et l'effet des analyseurs standard, french et keyword à l'indexation comme à la recherche. | Objectif 3 : montre comment l'analyseur construit les termes, ce qui éclaire le choix des requêtes et l'interprétation de leurs résultats. |
| 7. Le mapping | Décrit les types de champs, le mapping dynamique et explicite, le mode strict, les sous-champs et la procédure de changement de mapping. | Objectif 2 : donne les types et les règles pour concevoir un mapping explicite et strict, puis le faire évoluer. |
| 8. Ingérer en masse | Présente l'API `_bulk`, l'idempotence par identifiant métier, la lecture en flux et les limites d'un script d'ingestion. | Objectif 5 : fournit les mécanismes de l'ingestion en masse et de l'idempotence, réutilisés avec Logstash. |
| 9. Rechercher | Détaille les contextes requête et filtre, les familles de requêtes, la requête `bool`, le score BM25, la tolérance aux fautes, la géographie et la pagination. | Objectif 3 : outille l'écriture des requêtes et l'interprétation du score dans les exercices de recherche. |
| 10. Agréger | Explique les agrégations de regroupement et de métrique, leur imbrication et les règles pratiques sur les champs et les volumes. | Objectif 4 : fournit les regroupements et les métriques utilisés dans les analyses et les tableaux de bord. |
| 11. ES\|QL | Introduit le langage à tubes, ses commandes et son usage dans Discover et Lens, en comparaison de Query DSL et de KQL. | Objectif 4 : ajoute un langage d'analyse et de transformation pour les enquêtes et les restitutions. |
| 12. Kibana | Présente les écrans de Kibana, les data views, KQL, Lens et les tableaux de bord, avec les précautions de période et de fuseau horaire. | Objectif 8 : outille l'exploration, la visualisation et la restitution d'une analyse. |
| 13. Des offres aux logs : un autre problème d'ingestion | Compare entités et événements, montre le format des logs d'accès et explique pourquoi un outil d'ingestion est nécessaire. | Objectifs 5 et 6 : fait passer de l'entité à l'événement et justifie l'usage de Logstash pour les logs. |
| 14. Logstash | Décrit le pipeline input, filter, output, les principaux filtres, ECS, l'écriture dans Elasticsearch, la fiabilité, les pipelines multiples et la sécurité. | Objectifs 6 et 7 : fournit les pipelines, les filtres, ECS et les mécanismes de fiabilité et de supervision. |
| 15. Index ou data stream | Compare index et data stream, explique le rollover, le nommage, les modèles ECS et le mode logsdb. | Objectif 6 : aide à choisir le mode de stockage adapté aux entités ou aux événements horodatés. |
| 16. Pour aller plus loin : exploiter la stack | Aborde le cycle de vie, les sauvegardes, le dimensionnement des shards, la mémoire, la sécurité, la supervision et les alternatives. | Objectif 7 : complète la supervision, la sécurité et le dimensionnement ; sert l'analyse des performances et les propositions d'amélioration du bloc BC01. |
| 17. Glossaire complémentaire | Rassemble les termes nouveaux du support : backing index, codec, data stream, dead letter queue, ECS, ES\|QL, etc. | Objectifs 2, 3 et 6 : fixe le vocabulaire technique employé dans les TP, les requêtes et les pipelines. |
| 18. Auto-évaluation | Propose onze questions avec leur corrigé sur l'ensemble des notions du support. | Objectifs 1 à 8 : permet de vérifier la compréhension de chaque notion avant de conclure le module. |
| 19. Sources | Réunit la documentation Elastic, Logstash et ECS utilisée pour le support. | Objectifs 3, 4 et 6 : fournit les références pour approfondir les requêtes, les agrégations et Logstash. |

### Travaux pratiques

| TP | Résumé | Portée pédagogique |
| --- | --- | --- |
| TP1 : Introduction à Elasticsearch | Déploie Elasticsearch et Kibana en Docker, indexe 5 000 offres d'emploi, écrit des recherches et des agrégations, puis livre un moteur de recherche en Python. | Objectifs 1 à 5 : met en pratique le déploiement, le mapping, la recherche, l'ingestion et les agrégations ; objectif 8 pour Discover et Lens. |
| TP2 : Ingestion et analyse de logs avec Logstash | Ajoute Logstash à la stack, recharge les offres, transforme des logs d'accès en événements ECS, enquête dans Kibana et construit un tableau de bord. | Objectifs 5 à 8 : applique l'ingestion, les pipelines, la supervision et l'enquête dans Kibana. |

### Supports

Le support de cours, les diapositives et les énoncés des deux TP sont mis à
disposition des apprenants. Les diapositives suivent le même plan que le support
et servent de fil conducteur pour les apports du jour 2.

### Documentation

- [Documentation Elastic](https://www.elastic.co/docs) et [notes de version](https://www.elastic.co/docs/release-notes)
- [Query DSL](https://www.elastic.co/docs/reference/query-languages/querydsl) et [ES|QL](https://www.elastic.co/docs/reference/query-languages/esql)
- [Logstash : configuration sous Docker](https://www.elastic.co/docs/reference/logstash/docker-config) et [sécurisation de la connexion](https://www.elastic.co/docs/reference/logstash/secure-connection)
- [ECS : Elastic Common Schema](https://www.elastic.co/docs/reference/ecs)
- [Data streams de logs et mode logsdb](https://www.elastic.co/docs/manage-data/data-store/data-streams/logs-data-stream)

### Versions de référence

Stack Elastic 9.5.4 (Elasticsearch, Kibana, Logstash), client Python
`elasticsearch` 9.5.1, Python 3.12 ou plus récent.

## 11. Mise à jour

- Dernière mise à jour du syllabus : 7 décembre 2026.
- Version du cours : v1.1.3.
- Référentiel RNCP consulté le 7 décembre 2026 : [fiche RNCP40573](https://www.francecompetences.fr/recherche/rncp/40573/).
