# Abdellah ABOU-BAKRE — Data Engineer

Parcours Data Engineer chez OpenClassrooms, de l'analyse et du contrôle de données jusqu'à la conception d'un service RAG sourcé. Je construis des pipelines reproductibles et je distingue explicitement résultats mesurés, hypothèses et limites — des données métier jusqu'au budget.

Portfolio professionnel : les 13 projets du parcours (modules 1 à 5 et projets 6 à 13) et deux réalisations complémentaires, complété pour le dépôt final du Projet 13 (décembre 2026).

- **Dépôt GitHub :** https://github.com/AB-AbouBakre/portfolio-data-engineer
- **Page de présentation (GitHub Pages) :** https://ab-aboubakre.github.io/portfolio-data-engineer/
- **LinkedIn :** https://www.linkedin.com/in/abdellah-abou-bakre-6aa3674b/
- **Contact professionnel :** via LinkedIn ou le profil GitHub `AB-AbouBakre`

Les projets ci-dessous sont documentés à partir de dépôts réels, de rapports et de sorts d'exécution conservés. Les résultats sont donnés avec leur périmètre et leurs réserves : aucune mesure non reproduite n'est présentée comme une performance générale. Les dépôts marqués **privé** sont communiqués au jury sur demande (ajout comme collaborateur ou passage en public) ; aucun secret, identifiant ni donnée personnelle n'est publié ici.

## Index complet du parcours Data Engineer (13 projets)

Les projets 1 à 5 sont des modules et exercices validés sur la plateforme OpenClassrooms ; ils sont introduits dans la section « Modules et exercices » ci-dessous. Les projets 6 à 13 disposent d'une fiche détaillée avec outils, résultats et réserves.

| N° | Intitulé officiel OpenClassrooms | Volume | État | Détail / dépôt |
|---:|---|---:|---|---|
| 1 | Découvrez votre formation de Data Engineer | 13 h | Approuvé | Travaux sur la plateforme |
| 2 | Analysez les données de systèmes éducatifs | 30 h | Approuvé | Travaux sur la plateforme |
| 3 | Entraînez-vous avec SQL et créez votre BDD | 30 h | Approuvé | Travaux sur la plateforme |
| 4 | Auditez un environnement de données | 40 h | Approuvé | Travaux sur la plateforme |
| 5 | Maintenez et documentez un système de stockage des données sécurisé et performant | 40 h | Approuvé | Travaux sur la plateforme |
| 6 | Anticipez les besoins en consommation de bâtiments | 50 h | Réalisé | Fiche ci-dessous · [Dépôt public](https://github.com/AB-AbouBakre/oc-projet6-building-energy) |
| 7 | Concevez et analysez une base de données NoSQL | 50 h | Réalisé | Fiche ci-dessous · [Dépôt public](https://github.com/AB-AbouBakre/Projet7-MongoDB-NoSQL) |
| 8 | Construisez et testez une infrastructure de données | 50 h | Réalisé | Fiche ci-dessous · [Dépôt public](https://github.com/AB-AbouBakre/projet8-greencoop-weather-data-infra) |
| 9 | Modélisez une infrastructure dans le cloud | 60 h | Réalisé | Fiche ci-dessous · [Dépôt public](https://github.com/AB-AbouBakre/projet-cloud-indutechdata) |
| 10 | Mettez en place un pipeline d'orchestration des flux | 70 h | Réalisé | Fiche ci-dessous · Dépôt privé sur demande |
| 11 | Concevez et déployez un système RAG | 50 h | Réalisé | Fiche ci-dessous · Dépôt privé sur demande |
| 12 | Gérez un projet d'infrastructure | 70 h | Réalisé | Fiche ci-dessous · Dépôt privé sur demande |
| 13 | Passez votre système IA du POC au MVP et réalisez votre portfolio de Data Engineer | 50 h | Livrables remis, soutenance programmée | Fiche ci-dessous · [Portfolio](https://github.com/AB-AbouBakre/portfolio-data-engineer) |

Mission NoSQL santé (« Migrez des données médicales à l'aide du NoSQL ») et deux réalisations complémentaires sont documentées en complément de cet index, avec leurs dépôts publics.

## Modules et exercices (projets 1 à 5)

Ces cinq modules valident les fondamentaux du parcours avant les projets de mise en pratique. Aucun dépôt GitHub ni résultat chiffré n'y est associé : ils sont présentés par leur intitulé officiel et les compétences attendues, sans chiffre attribué.

1. **Découvrez votre formation de Data Engineer** (13 h) — cadrage du parcours, du rôle de Data Engineer et des compétences à acquérir.
2. **Analysez les données de systèmes éducatifs** (30 h) — exploration et analyse de jeux de données de systèmes éducatifs, lecture critique et restitution.
3. **Entraînez-vous avec SQL et créez votre BDD** (30 h) — requêtage SQL, conception et création d'une base de données relationnelle.
4. **Auditez un environnement de données** (40 h) — recensement des sources, des flux et des contrôles d'un environnement de données existant.
5. **Maintenez et documentez un système de stockage des données sécurisé et performant** (40 h) — maintenance, documentation, sécurité et performance d'un stockage de données.

## Projets en un coup d'œil

| Projet | Besoin métier | Résultat vérifié | Visibilité |
|---|---|---|---|
| 6 — Bâtiments | Prédire énergie et GES de 1 653 bâtiments de Seattle | R² test 0,665069 (énergie) / 0,713933 (GES) | Public |
| NoSQL santé | Migrer 55 500 lignes médicales vers MongoDB | 55 500 documents, 0 valeur manquante, requêtes < 25 ms | Public |
| 7 — NosCités | Analyser les locations courte durée et concevoir MongoDB distribué | 95 885 documents Paris, 76 747 disponibles (80,04 %) | Public |
| 8 — GreenAndCoop | Centraliser et contrôler des données météo multi-sources | 1 719 observations, `dbt test` 18 PASS / 0 ERROR | Public |
| 9 — InduTechData | Modéliser un SI hybride et démontrer un flux temps réel | 20 tickets, 10 points de checklist sur 11 validés | Public |
| 10 — BottleNeck | Rapprocher ERP/Web et détecter les vins premium | 714 produits, 70 568,60 €, 30 premium / 684 ordinaires | Privé |
| 11 — Puls-Events | Recommander des événements culturels sourcés en Bretagne | 4 678 événements, 7 525 vecteurs, 172 tests réussis | Privé |
| 12 — Sport Data | Contrôler les pratiques sportives et estimer leur coût | 161 salariés, 3 517 activités, 9 tests réussis | Privé |
| 13 — POC → MVP | Concevoir le passage à l'échelle et outiller le pilotage | Étude AWS, backlog, budget paramétrable (non déployé) | Livrables |
| SciEvent Manager | Gérer des manifestations scientifiques multi-institutions | 300 assertions RLS, 24 tests locaux | Privé |
| Reproductibilité | Reproduire une étude épidémiologique synthétique | 48 directions de perturbation, `identity_defect = 0,0` | Public |

Chaque résultat est donné avec sa réserve dans les fiches détaillées ci-dessous.

## Synthèse des compétences démontrées

| Compétence | Projets illustrant la compétence |
|---|---|
| Collecte, ingestion et qualité de données | Projet 6, Projet 8, Projet 10, Projet 11, Projet 12 |
| Modélisation relationnelle et NoSQL | Projet 6, Projet 7, NoSQL santé, Projet 8, SciEvent Manager |
| Orchestration et pipelines reproductibles | Projet 8 (Airbyte/dbt), Projet 10 (Kestra), Projet 11 (CI GitHub Actions) |
| NLP, recherche sémantique et RAG | Projet 11, Projet 13 (conception MVP) |
| Traitement en temps réel et streaming | InduTechData (Redpanda / PySpark) |
| Déploiement cloud, conteneurs et API | Projet 6 (BentoML / Cloud Run), InduTechData, SciEvent Manager, Projet 13 (cible AWS) |
| Tests, contrôles, sécurité et documentation | Projet 10, Projet 11, Projet 12, SciEvent Manager, Projet 13 |

---

## Parcours OpenClassrooms

### Projet 6 — Anticipez les besoins en consommation de bâtiments
**Besoin :** estimer la consommation énergétique et les émissions GES de 1 653 bâtiments non résidentiels de Seattle à partir de caractéristiques structurelles, puis exposer la prédiction par API.  
**Travail et outils :** analyse exploratoire, 13 features, comparaison de 7 régresseurs avec validation croisée 5 folds, modèle `GradientBoosting` avec transformation `log1p`, API BentoML/Pydantic, Docker, Google Cloud Run.  
**Résultats observés :** sur le jeu de test (331 bâtiments), R² énergie **0,665069** (MAE 3 500 933 kBtu), R² GES **0,713933** (MAE 92,08) ; variable dominante `PropertyGFATotal` (importance 0,4998 énergie).  
**Réserves :** `GridSearchCV` dégrade le modèle énergie en test (R² −0,49161) et n'est pas retenu ; le déploiement Cloud Run est documenté sans log archivé ; `requirements.txt` est vide, les dépendances figurent dans `bentofile.yaml`.  
**Compétences :** modélisation supervisée, feature engineering, packaging d'un modèle, API de prédiction.  
**Dépôt :** [oc-projet6-building-energy](https://github.com/AB-AbouBakre/oc-projet6-building-energy) — public.

### Mission NoSQL — Migration de données médicales vers MongoDB
**Besoin :** migrer 55 500 lignes d'un CSV médical vers une base MongoDB dockerisée, contrôler la qualité et sécuriser l'accès.  
**Travail et outils :** Python/pandas/pymongo, Docker Compose, MongoDB 6.0, 9 index, authentification par rôles (`init-users.js`), contrôles `EXPLAIN`.  
**Résultats documentés :** 55 500 lignes → 55 500 documents, 0 valeur manquante, 10 index avec `_id`, requêtes indexées inférieures à 25 ms sans `COLLSCAN`, environ 5 500 doublons potentiels signalés (~10 %).  
**Réserves :** les temps de requêtes proviennent du README sans log brut archivé ; les doublons métier sont identifiés mais non résolus.  
**Compétences :** migration NoSQL, indexation, contrôle qualité, sécurité de base de données.  
**Dépôt :** [oc-nosql-healthcare-mongodb](https://github.com/AB-AbouBakre/oc-nosql-healthcare-mongodb) — public.

### Projet 7 — Conception et analyse d'une base de données NoSQL (NosCités)
**Besoin :** analyser l'impact des locations de courte durée sur l'offre de logements à Paris et Lyon et concevoir une base MongoDB distribuée.  
**Travail et outils :** MongoDB Server, `mongosh`, Compass, PyMongo, Polars, BI Connector, Tableau ; cluster local avec réplication et sharding, clé `{city:1,_id:1}`.  
**Résultats observés :** 95 885 documents importés pour Paris, dont 76 747 disponibles (80,04 %) ; 89,41 % de logements entiers ; 25 hôtes avec plus de 100 annonces ; exports BI produits.  
**Réserves :** les analyses chiffrées et exports portent sur Paris uniquement ; le volume « 105 858 documents » est une estimation attendue pour Paris+Lyon, pas un comptage observé ; la partie réplication/sharding est documentée en trames de commandes sans sorties archivées.  
**Compétences :** modélisation NoSQL, analyse de données, distribution et connexion BI.  
**Dépôt :** [Projet7-MongoDB-NoSQL](https://github.com/AB-AbouBakre/Projet7-MongoDB-NoSQL) — public.

### Projet 8 — Construisez et testez une infrastructure de données : GreenAndCoop
**Besoin :** centraliser, transformer et contrôler des données météo multi-sources pour alimenter les modèles de prévision de consommation électrique.  
**Travail et outils :** Airbyte, PostgreSQL (`raw`, `analytics`), dbt Core (staging / intermediate / marts), DBT Docs, Docker.  
**Résultats documentés :** 3 sources (InfoClimat, Weather Underground Ichtegem et La Madeleine), 6 stations dimensionnelles, 1 719 observations standardisées, `dbt test` : **18 PASS / 0 WARN / 0 ERROR**.  
**Réserves :** résultats consignés dans des notes Markdown sans log brut `dbt run/test` archivé ; README partiellement inachevé.  
**Compétences :** architecture ELT, ingestion multi-sources, modélisation dbt, tests de données.  
**Dépôt :** [projet8-greencoop-weather-data-infra](https://github.com/AB-AbouBakre/projet8-greencoop-weather-data-infra) — public.

### Projet 9 — Modélisez une infrastructure dans le cloud : InduTechData
**Besoin :** moderniser le système d'information d'InduTechData tout en conservant l'on-premise et démontrer un traitement de tickets clients en temps réel.  
**Travail et outils :** modélisation hybride on-premise / AWS (S3, Redshift, CDC, VPN, IAM, KMS) ; POC Docker Compose avec producteur Python, Redpanda (topic `client_tickets`), PySpark Structured Streaming, export Parquet Snappy.  
**Résultats documentés :** 20 tickets générés par exécution du producteur, 1 broker / 1 partition, 10 points de la checklist exercice 2 validés sur 11 (vidéo de soutenance non réalisée).  
**Réserves :** POC local uniquement, sans TLS ni authentification, sans débit ni latence mesurés ; le volume « 50 Go/mois » est une hypothèse de l'énoncé, pas une mesure ; aucun déploiement AWS effectué.  
**Compétences :** architecture cloud hybride, streaming, conteneurisation, documentation d'architecture.  
**Dépôt :** [projet-cloud-indutechdata](https://github.com/AB-AbouBakre/projet-cloud-indutechdata) — public.

### Projet 10 — Mettez en place un pipeline d'orchestration des flux : BottleNeck
**Besoin :** rapprocher les exports ERP, liaison et Web d'un marchand de vin, calculer son chiffre d'affaires et produire les extractions de vins premium et ordinaires avec contrôles bloquants.  
**Travail et outils :** Kestra (3 branches parallèles en DuckDB), Python, SQL, z-score (`ddof=0`, seuil > 2), Docker, alertes webhook.  
**Résultats vérifiés :** 714 produits rapprochés, compteur de ventes **70 568,60 €**, 30 vins premium, 684 vins ordinaires ; exécution séquentielle 17 tâches / 2 min 13,29 s, parallèle 30 tâches / 2 min 43,87 s avec exports identiques ; test d'échec par doublon ERP bloquant la publication ; rejoué en local avec les mêmes volumes.  
**Réserves :** durées observées sur un poste, pas un benchmark contrôlé ; la parallélisation est plus lente sur ce petit jeu (intérêt = séparation des dépendances) ; le montant est le compteur de ventes fourni, pas un CA mensuel ; `data/raw` non versionné.  
**Compétences :** orchestration, parallelisation, contrôles qualité bloquants, reproductibilité.  
**Dépôt :** [bottleneck-kestra-pipeline](https://github.com/AB-AbouBakre/bottleneck-kestra-pipeline) — privé (accès sur demande).

### Projet 11 — Puls-Events : assistant culturel en Bretagne (RAG)
**Besoin :** recommander des événements culturels bretons avec des sources consultables et des filtres de ville, période et type.  
**Travail et outils :** collecte OpenAgenda, nettoyage et dédoublonnage, découpage LangChain, embeddings Mistral (`mistral-embed`, 1 024 dimensions), FAISS `IndexFlatIP` sur vecteurs normalisés, génération Mistral, Streamlit, `unittest`, GitHub Actions.  
**Résultats vérifiés :** 18 937 fiches candidates → **4 678 événements** et **7 525 blocs/vecteurs** ; **172 tests unitaires réussis** (contrôle rejoué le 01/01/2027 sur le dépôt GitHub, sans appel Mistral) ; 20 questions annotées (3 développement, 17 évaluation) ; rapport technique 8 pages et présentation 12 diapositives.  
**Réserves :** exécutions v4 (17/17 sans erreur) et 5 retests v5 conservées comme archives avec relecture qualitative partielle (12 satisfaisants / 5 partiels en v4) ; aucune mesure présentée comme un score global de la version actuelle ; 53 séances à la borne anniversaire du 11/12/2025 relèvent d'une fenêtre inclusive assumée ; dépôt privé, fonctionnement vérifié en local, installation sur machine vierge non vérifiée.  
**Compétences :** ingestion, qualité, vectorisation, recherche filtrée, génération sourcée, tests et audit de conformité.  
**Valeur :** faciliter la découverte de sorties culturelles avec des réponses vérifiables ; gain de temps utilisateur non mesuré.  
**Dépôt :** [projet11-puls-events-rag](https://github.com/AB-AbouBakre/projet11-puls-events-rag) — privé (accès sur demande).

### Projet 12 — Gérez un projet d'infrastructure : Sport Data Solution (option B)
**Besoin :** simuler, contrôler et valoriser les pratiques sportives des salariés dans le cadre des avantages sportifs.  
**Travail et outils :** Python (`sport_poc`), PostgreSQL, Jupyter, Google Routes API, Slack webhooks, Streamlit, exports Power BI, worker planifié, `unittest`.  
**Résultats documentés (recette locale du 30/12/2026) :** 161 salariés / 161 déclarations, 0 ID orphelin, 9 tests unitaires réussis ; 158 nouveaux contrôles de distance et 0 erreur API sur les salariés examinés ; 3 517 activités comptabilisées ; scenarios de coût de 68 480,50 € (DEMO 5 %) à 241 475,50 € (GOOGLE_MAPS 7 %).  
**Réserves :** activités simulées y compris en mode `GOOGLE_MAPS` ; coût bien-être indicatif, pas un coût marginal ; fichiers RH et secrets absents du dépôt.  
**Compétences :** modélisation PostgreSQL, contrôle qualité, intégration d'API externes, automatisation, reporting.  
**Dépôt :** [sport-data-solution-option-b](https://github.com/AB-AbouBakre/sport-data-solution-option-b) — privé (accès sur demande).

### Projet 13 — Passez votre système IA du POC au MVP et réalisez votre portfolio de Data Engineer
**Besoin :** faire évoluer le POC RAG vers un service multi-utilisateur avec mémoire conversationnelle, contexte géographique, recherche web et monitoring.  
**Travail et livrables :** analyse des besoins et des utilisateurs, architecture cible AWS Paris (ECS/Fargate, ALB, Cognito, RDS PostgreSQL/pgvector/PostGIS, S3, EventBridge, CloudWatch), macro backlog priorisé, plan sur 10 semaines, estimation build/OPEX paramétrable, registre de risques, grille de recette, support de soutenance.  
**Résultat :** étude de design et outils de pilotage livrés ; déploiement, mesures de performance et recette du MVP restent à réaliser avec Jérémy. Les hypothèses de budget et de charge sont rendues modifiables dans le classeur de pilotage.  
**Compétences :** cadrage, conception cloud, estimation des coûts, gestion des risques et préparation de recette.  
**Dépôt du projet :** livrables remis sur la plateforme OpenClassrooms ; ce portfolio en présente la synthèse.

---

## Réalisations complémentaires

### SciEvent Manager — gestion de manifestations scientifiques
**Besoin :** gérer en français et en anglais les inscriptions, paiements, reçus, attestations et présences de manifestations scientifiques avec isolation par institution.  
**Outils :** React, TypeScript, Vite, Supabase (Auth, PostgreSQL, RLS), Cloudflare Pages, Docker/nginx, PGlite pour les tests.  
**Résultats vérifiés :** 300 assertions RLS réussies sur PostgreSQL Supabase hébergé, 24 tests locaux `npm test`, 16 tables sous RLS sans privilèges `anon`, 3 migrations SQL, 6 rôles ; page de connexion publique vérifiée sur https://scievent-manager.pages.dev/.  
**Réserves :** dépôt privé, données ICNMA2026 privées dans Supabase ; mode démo en `localStorage` non sécurisé (données fictives) ; recette navigateur Auth/PostgREST de bout en bout et restauration de sauvegarde restent à valider.  
**Dépôt :** [scievent-manager](https://github.com/AB-AbouBakre/scievent-manager) — privé (accès sur demande).

### Reproductibilité d'une étude épidémiologique
**Besoin :** fournir des données synthétiques et des scripts reproduisant une étude d'identifiabilité et de stabilité de reconstruction dans un modèle épidémique à deux groupes.  
**Outils :** Python 3.13, scripts `reproduction/multitime.py` et `reproduction/diagnostics.py`, paramètres et diagnostics JSON.  
**Résultats :** 48 directions de perturbation, graine `20261031`, `rho_reconstructed = 0,6`, `identity_defect = 0,0`, erreur affine maximale `8,92e-12`.  
**Réserves :** simulation numérique synthétique de recherche, pas un indicateur métier Data Engineering ; scripts distribués dans une archive ZIP, reproduction non relancée lors de la rédaction de ce portfolio.  
**Dépôt :** [epidemic-detection-reproducibility](https://github.com/AB-AbouBakre/epidemic-detection-reproducibility) — public.

---

## Valeur ajoutée et accès aux dépôts

La démarche suivie sur l'ensemble du parcours privilégie des pipelines reproductibles, des contrôles de qualité explicites et une distinction claire entre résultats mesurés et hypothèses : chaque projet documente ses sources, ses critères d'acceptation et les limites de ses mesures. Cette rigueur s'applique autant aux données métier qu'aux estimations budgétaires du Projet 13.

**Accès au jury :** les dépôts publics sont directement consultables ; pour les quatre dépôts privés (`bottleneck-kestra-pipeline`, `projet11-puls-events-rag`, `sport-data-solution-option-b`, `scievent-manager`) et les livrables du Projet 13, l'accès est accordé sur demande par ajout comme collaborateur sur le compte GitHub `AB-AbouBakre`. Aucun secret ni jeu de données personnel n'est inclus dans ce portfolio.

## Formations

- **[Data Engineer](https://openclassrooms.com/fr/paths/1039-data-engineer)** — formation en ligne OpenClassrooms, 2026 : 13 projets, modules 1 à 5 validés, projets 6 à 13 réalisés, soutenance du Projet 13 programmée.
- **Démarche et outils** : Python, SQL, MongoDB, PostgreSQL, Airbyte, dbt, Kestra, Docker, AWS, Mistral, FAISS et tests automatisés.

## Contact

- **Profil GitHub :** https://github.com/AB-AbouBakre
- **Dépôt du portfolio :** https://github.com/AB-AbouBakre/portfolio-data-engineer
- **Version Web :** https://ab-aboubakre.github.io/portfolio-data-engineer/
- Les dépôts privés et les livrables du Projet 13 sont partagés sur demande par ajout comme collaborateur sur `AB-AbouBakre`.

## Références utiles

- [Documentation OpenClassrooms — mission Projet 13](https://openclassrooms.com/)
- [Documentation AWS — RDS PostgreSQL et extensions](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-extensions.html)
- [Documentation Mistral — tarification](https://docs.mistral.ai/inference/pricing?currency=usd)
