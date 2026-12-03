# Syllabus — La stack ELK

## 1. Fiche signalétique

| Rubrique | Valeur |
| --- | --- |
| Intitulé | La stack ELK |
| Titre visé | RNCP40573 — Expert en informatique et systèmes d'information |
| Bloc optionnel visé | Aucun |
| Durée | 3 jours, soit 21 h |
| Langue | Français |
| Public | Parcours EISI Data |
| Version du cours | v1.1.0 |
| Dépôt du cours | <https://github.com/DiginamicAcademy/ELK-ElasticSearch-Logstash-Kibana> |

## 2. Public visé

Le module s'adresse aux apprenants du parcours EISI Data qui préparent le titre
RNCP40573 « Expert en informatique et systèmes d'information ». Aucun bloc
optionnel n'est déclaré pour ce module : le public visé est celui du titre, sans
spécialisation optionnelle déclarée.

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
7. Superviser et fiabiliser une ingestion : API de supervision, file persistée,
   *dead letter queue*, compte à moindres privilèges.
8. Explorer, enquêter et visualiser dans Kibana (Discover, KQL, ES|QL, Lens,
   tableaux de bord, Maps) pour analyser des logs et restituer un incident.

### 4.2 Contribution au titre RNCP40573

Le module travaille les compétences suivantes du titre, portées dans
`RNCP.yaml` :

| Bloc | Compétence travaillée |
| --- | --- |
| BC01 — Définir une stratégie de systèmes d'information | Comparer les types d'architectures, identifier leurs cas d'usage et schématiser leurs interactions |
| BC01 — Définir une stratégie de systèmes d'information | Analyser les composants d'une architecture, leurs fonctions et interactions, évaluer leurs performances et proposer des améliorations |

Le module couvre en outre des compétences de blocs optionnels **non déclarés**
dans `config.yaml`, consignées dans `over_coverage` de `RNCP.yaml` :

| Bloc | Compétence travaillée |
| --- | --- |
| BC04 — (Option) Manager la cybersécurité des systèmes, applications et bases de données | Mener une analyse d'incident à partir des preuves pour en déterminer l'origine et l'impact |
| BC04 — (Option) Manager la cybersécurité des systèmes, applications et bases de données | Identifier et alimenter des indicateurs d'activité pour le pilotage |
| BC05 — (Option) Construire et implémenter des modèles de big data et d'IA | Analyser volume, vélocité et variété des données pour définir une stratégie d'analyse |
| BC05 — (Option) Construire et implémenter des modèles de big data et d'IA | Extraire, transformer et charger des données, en évaluer la qualité et la pertinence |
| BC05 — (Option) Construire et implémenter des modèles de big data et d'IA | Concevoir une base de données adaptée aux traitements analytiques |
| BC06 — (Option) Concevoir et déployer des infrastructures DevOps automatisées | Mettre en œuvre une stratégie de monitoring et d'observabilité pour anticiper les incidents |

## 5. Programme

Le module se déroule sur trois journées de 7 h. Il suit l'ordre du support : le
TP1, puis le cours, puis le TP2. Les renvois « TP1, ex. x.y » et « TP2, ex. x.y »
du support désignent les exercices de chaque TP.

### Jour 1 — TP1 : introduction à Elasticsearch (7 h)

| Créneau | Contenu |
| --- | --- |
| Matin (3 h 30) | Mise en place de la stack Elasticsearch et Kibana en Docker, exercice 0 (accès au cluster), partie 1 — concepts, CRUD et mapping |
| Après-midi (3 h 30) | Parties 2 à 4 — ingestion en Python, recherche et analyseurs, agrégations — puis mini-défi et restitution |

Le TP1 se conclut par le mini-défi « un moteur de recherche en ligne de
commande » et la remise du dépôt GitHub personnel.

### Jour 2 — Cours : reprise et approfondissement (7 h)

| Créneau | Contenu |
| --- | --- |
| Matin (3 h 30) | Remise à plat des notions du TP1 : document, index, mapping, analyseurs, recherche, agrégations, ingestion en masse. Sous le capot : nœuds, shards, répliques, chemin d'une écriture et d'une recherche. ES\|QL. |
| Après-midi (3 h 30) | Des offres aux logs : entités et événements, volume et vélocité. Logstash : pipeline, filtres, ECS, index ou data stream, fiabilité. Kibana : Discover, KQL, Lens, tableaux de bord. Préparation du TP2. |

### Jour 3 — TP2 : ingestion et analyse de logs avec Logstash (7 h)

| Horaire | Séquence |
| --- | --- |
| 09:00–09:45 | Mise en place : compte Logstash, premier pipeline (exercice 0) |
| 09:45–10:45 | Partie 1 — Recharger les offres avec Logstash |
| 10:45–11:00 | Pause |
| 11:00–12:30 | Partie 2 — Superviser et fiabiliser |
| 12:30–13:30 | Pause déjeuner |
| 13:30–15:00 | Partie 3 — Transformer les logs d'accès |
| 15:00–15:15 | Pause |
| 15:15–16:15 | Partie 4 — Enquête dans Kibana |
| 16:15–17:00 | Partie 5 — Tableau de bord et restitution |

La journée se termine par la restitution du tableau de bord et du rapport
d'incident.

## 6. Méthodes pédagogiques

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
- Les kits de TP : fichiers Docker Compose, générateurs de données, squelettes
  Python et Logstash.
- Les supports : support de cours, diapositives, énoncés du TP1 et du TP2,
  accessibles depuis le dépôt du cours.

## 8. Modalités d'évaluation

L'évaluation est continue et s'appuie sur les deux TP. Chaque TP est noté sur
20 selon le barème de son énoncé. Une pénalité de −2 points s'applique en cas de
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

### TP1 — Introduction à Elasticsearch

| Critère | Points |
| --- | --- |
| Partie 1 : requêtes et réponses (CRUD, mapping dynamique) | 3 |
| Mapping `offres` : types, sous-champs `brut` et `texte`, `dynamic: strict` | 3 |
| `ingest.py` : générateur, `_id` stable, `--reset`, erreurs affichées | 4 |
| Partie 3 : `match`/`term` expliqués, `bool` correcte, géo, surlignage | 4 |
| Partie 4 : agrégations imbriquées, `date_histogram`, `range` | 3 |
| `search.py` : filtres, facettes, pagination | 3 |
| Pénalité : secret versionné dans Git | −2 |

### TP2 — Ingestion et analyse de logs avec Logstash

| Critère | Points |
| --- | --- |
| Mise en place : rôle à moindres privilèges, secret hors du code | 2 |
| `offres.conf` : entrée `file` sûre, `_id` métier, champs parasites supprimés ; idempotence expliquée | 4 |
| Partie 2 : supervision, DLQ mise en œuvre et expliquée, rôle de `pipelines.yml` | 3 |
| `web.conf` : `grok`, `date`, `useragent`, identifiant d'offre, data stream ; vérifications de l'exercice 3.4 | 5 |
| Partie 4 : incident et activité suspecte correctement caractérisés, requêtes fournies | 4 |
| Partie 5 : tableau de bord complet et restitution | 2 |
| Pénalité : secret versionné dans Git | −2 |

### Auto-évaluation

Le support de cours propose onze questions d'auto-évaluation avec leur corrigé.
Cette auto-évaluation n'est pas notée.

## 9. Accessibilité

Les supports sont fournis en **Markdown** : ils sont textuels, structurés par
titres et lisibles par un lecteur d'écran. Les consignes, les commandes et les
sorties attendues sont également textuelles. Les TP se déroulent sur un poste
de travail avec Docker et un navigateur ; ils demandent la lecture de documents,
la saisie de commandes et l'usage d'une interface web. Les aménagements
individuels sont organisés avec l'organisme de formation.

## 10. Ressources

### Supports du cours

- [Support de cours](https://github.com/DiginamicAcademy/ELK-ElasticSearch-Logstash-Kibana/blob/v1.1.0/Readme.md)
- [Diapositives](https://github.com/DiginamicAcademy/ELK-ElasticSearch-Logstash-Kibana/blob/v1.1.0/slides.md)
- [TP1 — Introduction à Elasticsearch](https://github.com/DiginamicAcademy/ELK-ElasticSearch-Logstash-Kibana/blob/v1.1.0/TP1%20-%20Introduction/Readme.md)
- [TP2 — Ingestion et analyse de logs avec Logstash](https://github.com/DiginamicAcademy/ELK-ElasticSearch-Logstash-Kibana/blob/v1.1.0/TP2%20-%20Logstash/Readme.md)

### Documentation

- [Documentation Elastic](https://www.elastic.co/docs) et [notes de version](https://www.elastic.co/docs/release-notes)
- [Query DSL](https://www.elastic.co/docs/reference/query-languages/querydsl) et [ES|QL](https://www.elastic.co/docs/reference/query-languages/esql)
- [Logstash : configuration sous Docker](https://www.elastic.co/docs/reference/logstash/docker-config) et [sécurisation de la connexion](https://www.elastic.co/docs/reference/logstash/secure-connection)
- [ECS — Elastic Common Schema](https://www.elastic.co/docs/reference/ecs)
- [Data streams de logs et mode logsdb](https://www.elastic.co/docs/manage-data/data-store/data-streams/logs-data-stream)

### Versions de référence

Stack Elastic 9.5.4 (Elasticsearch, Kibana, Logstash), client Python
`elasticsearch` 9.5.1, Python 3.12 ou plus récent.

## 11. Mise à jour

Ce syllabus a été généré le **3 décembre 2026** à partir de `config.yaml` et du
contenu du dépôt du cours extrait sur la version **v1.1.0**. Il est régénéré à
chaque version publiée du cours ; `RNCP.yaml` et `syllabus.md` forment les
documents de référence de la partie pédagogique.
