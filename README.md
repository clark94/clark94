# Bonjour, je suis Clark 👋

**Data Scientist | Machine Learning & AI Engineer | Développeur de solutions Data & IA**

📍 Lyon, France — Mobile en France et à l’international  
🎓 Master 2 SISE — Université Lumière Lyon 2  
💼 Recherche de stage à partir du **15 mars 2027**, pour **4 à 6 mois**  
💻 [GitHub](https://github.com/clark94)

## À propos de moi

Passionné par la Data Science, le Machine Learning et l’intelligence artificielle, je conçois des solutions qui transforment les données en informations exploitables, en prédictions et en outils d’aide à la décision.

Actuellement étudiant en **Master 2 Statistique et Informatique pour la Science des Données — SISE** à l’Université Lumière Lyon 2, je développe des projets combinant modélisation statistique, apprentissage automatique, ingénierie des données, IA générative et développement d’applications.

Mon parcours international, notamment ma formation en Master 2 Intelligence Artificielle à **Tsinghua University, à Pékin**, m’a apporté une approche pluridisciplinaire et une capacité d’adaptation aux problématiques techniques.

Je m’intéresse particulièrement aux projets associant recherche appliquée, développement logiciel, automatisation et impact opérationnel.

**Ma démarche :** comprendre un problème concret, examiner les données disponibles, concevoir une solution, évaluer ses performances et proposer une interface utilisable.

## Mes domaines de compétences

| Domaine | Technologies et compétences |
|---|---|
| Machine Learning | Python, scikit-learn, Random Forest, régression, classification, clustering, évaluation de modèles |
| Deep Learning | Réseaux de neurones, optimisation, évaluation, utilisation de modèles pré-entraînés |
| Computer Vision | PyTorch, ResNet18, extraction de caractéristiques, détection et localisation d’anomalies, évaluation image et pixel |
| NLP et IA générative | LLM, API OpenAI, recherche documentaire, RAG, assistants IA, extraction documentaire |
| Data Engineering | Python, pandas, SQL, Apache Spark, Talend, Snowflake, ETL, Parquet, pipelines de données |
| Bases de données | PostgreSQL, SQL Server, SQLite, MongoDB, NoSQL |
| Business Intelligence | Power BI, Streamlit, Dash, Plotly, tableaux de bord, KPI |
| Développement | Python, C++, PHP, Laravel, Symfony, JavaScript, TypeScript, HTML, CSS, FastAPI |
| Cloud et DevOps | Docker, Git, GitHub Actions, Azure, AWS, Render, Railway, Vercel |
| Analyse statistique | R, Python, séries temporelles, visualisation et interprétation |
| Automatisation | Python, Excel, VBA, tests automatisés, workflows |

Ces compétences sont mobilisées à différents niveaux dans mes études, mes expériences et mes projets. Les descriptions ci-dessous précisent les réalisations et les limites de chaque projet.

---

## Mes projets Data Science & Intelligence Artificielle

### 01. Machine Learning, Computer Vision & Modélisation prédictive

#### ATLAS AD2 — Détection d’anomalies visuelles et assistant documentaire

**Python · PyTorch · ResNet18 · scikit-learn · Streamlit · Docker · NLP/RAG · OpenAI · Ollama**

Application d’inspection visuelle permettant d’importer une image de pièce métallique, de calculer un score d’anomalie et d’afficher une carte des zones à examiner.

Le projet utilise la catégorie **Sheet Metal de MVTec AD 2**. La méthode compare les caractéristiques des images à une mémoire de patches normaux extraite avec une **ResNet18 pré-entraînée dont les poids restent figés**.

**Réalisations :**

- Construction d’une mémoire de **12 000 patches** à partir de **137 images normales**.
- Évaluation sur **114 images publiques**, dont 24 normales et 90 présentant une anomalie.
- Obtention d’une **AUROC image de 0,591** et d’une **AUROC pixel de 0,775**, sur des images redimensionnées en 256 × 256 ; l’évaluation pixel utilise un sous-échantillonnage.
- Développement d’une interface d’import d’images, de consultation des scores et de visualisation des zones potentiellement anormales.
- Intégration d’un assistant documentaire avec recherche **TF-IDF**, affichage des passages sources et génération facultative via **OpenAI ou Ollama**.
- Conteneurisation Docker et déploiement sur **Streamlit Community Cloud**.

**Ce que fait l’application :** le module de vision analyse les images ; l’assistant documentaire explique le protocole, les métriques et leurs limites.

Ces résultats constituent une première référence à améliorer, sans validation industrielle et sans comparaison directe avec le benchmark officiel haute résolution.

Projet personnel indépendant, sans affiliation à Safran.AI ou à MVTec.

[Code source](https://github.com/clark94/atlas-ad2-vision-rag) · [Démonstration en ligne](https://atlas-ad2-vision-rag-y62jfyjabtzmxhrsccjevz.streamlit.app/)

#### GreenTech DPE — Analyse et prédiction de performance énergétique

**Python · scikit-learn · Random Forest · Dash · Flask · Plotly · Folium · Docker**

Application de Data Science consacrée à l’exploration des diagnostics de performance énergétique et à la prédiction de caractéristiques énergétiques des logements.

**Réalisations :**

- Préparation et exploration de **65 467 diagnostics ADEME**.
- Développement de modèles de classification des lettres **DPE A–G** et de régression de la consommation de chauffage.
- Comparaison des performances et présentation des métriques.
- Cartographie interactive et visualisation des caractéristiques énergétiques.
- Développement d’une API et déploiement d’une application web.
- Obtention d’un **R² de 0,541** pour la forêt aléatoire, contre **0,265** pour la régression linéaire, sur le jeu de test associé aux métriques.

Les estimations ne remplacent pas un DPE réglementaire.

[Code source](https://github.com/clark94/m2_enedis) · [Démonstration](https://m2-enedis-z6dh.onrender.com/)

#### PERG-AI — Machine Learning et explicabilité des prédictions

**Python · scikit-learn · Random Forest · Régression logistique · SHAP · Streamlit**

Prototype de recherche appliquant le Machine Learning à l’analyse de signaux électrophysiologiques.

**Réalisations :**

- Préparation des données et entraînement de modèles de classification.
- Comparaison des performances à l’aide de métriques telles que l’accuracy et l’AUC.
- Utilisation de SHAP pour interpréter les prédictions.
- Création d’une application interactive permettant d’explorer les résultats.

🏅 **2e place « Best Pitch » — Hackathon IA Santé, Lyon 2026.**

Le prototype est expérimental et ne constitue pas un dispositif médical validé.

[Démonstration](https://perg-ai-v3-production.up.railway.app/)

---

### 02. Data Engineering, SQL & Business Intelligence

#### RetailScope — Plateforme Data Engineering & Business Intelligence

**Python · SQL · Snowflake · Streamlit**

Projet de traitement et d’analyse de données commerciales, conçu pour produire des indicateurs fiables et faciliter la prise de décision.

**Réalisations :**

- Développement d’un pipeline de préparation des données.
- Nettoyage, dédoublonnage et contrôles de cohérence.
- Modélisation SQL et création de requêtes analytiques.
- Analyse des ventes, marges, stocks et indicateurs de performance.
- Création de tableaux de bord interactifs.

[Code source](https://github.com/clark94/retailscope-snowflake)

#### HexaRoute — Analyse des accidents routiers en France

**Python · SQL · Snowflake · Parquet · Streamlit · Leaflet**

Plateforme d’analyse des accidents corporels routiers à partir des données ouvertes BAAC.

**Réalisations :**

- Construction d’un pipeline de préparation et de chargement des données.
- Intégration de **55 093 accidents et 126 376 enregistrements d’usagers** dans Snowflake.
- Contrôles des agrégations afin d’éviter les doubles comptages.
- Création de vues SQL pour les analyses nationales, mensuelles et départementales.
- Développement d’un tableau de bord avec filtres, cartographie et exports.

Les indicateurs décrivent des volumes d’accidents observés et ne constituent pas des taux de risque rapportés au trafic.

[Code source](https://github.com/clark94/hexaroute-france-baac) · [Démonstration](https://hexaroute-france-baac-d9dv4klugsq9l2cbuedx4w.streamlit.app/)

#### CrimeScope — Exploration et cartographie de données de criminalité

**Python · pandas · Streamlit · Plotly · Folium / Leaflet**

Application interactive dédiée à l’exploration de données de criminalité.

**Réalisations :**

- Préparation et analyse des données.
- Visualisations statistiques et géographiques.
- Tableaux de bord interactifs.
- Filtres et exports pour faciliter l’exploration des résultats.

[Code source](https://github.com/clark94/crimescope)

---

### 03. IA générative, LLM & Agents intelligents

#### Agent Studio — Environnement d’expérimentation d’agents IA

**TypeScript · JavaScript · API compatible OpenAI · Docker**

Plateforme web permettant d’expérimenter des workflows d’agents outillés et d’observer leur fonctionnement.

**Réalisations :**

- Développement d’une interface web interactive.
- Implémentation d’outils et de scénarios d’exécution.
- Visualisation des traces et des étapes de traitement.
- Export des résultats au format JSON.
- Configuration d’une intégration avec des API compatibles OpenAI.

Les fonctionnalités expérimentales et les intégrations LLM non validées sont distinguées des composants opérationnels.

[Code source](https://github.com/clark94/agent-studio) · [Démonstration](https://agent-studio-rcn0.onrender.com/)

#### MCP Eval Studio — Évaluation de workflows MCP

**Python · FastAPI · MCP · Pytest · Docker · GitHub Actions**

Environnement de développement et d’évaluation consacré à la fiabilité des workflows utilisant le protocole MCP.

**Réalisations :**

- Développement d’une API FastAPI.
- Mise en place de scénarios de tests automatisés.
- Vérification des réponses et traçabilité des exécutions.
- Génération de rapports.
- Intégration de Docker et de tests en CI.

[Code source](https://github.com/clark94/mcp-eval-studio)

#### DiploIA Congo — Assistant d’analyse documentaire

**Python · Streamlit · API OpenAI · LLM**

Prototype d’intelligence artificielle générative conçu pour faciliter l’analyse de documents administratifs et l’aide à la décision.

**Réalisations :**

- Analyse de documents PDF, Word et Excel.
- Génération de synthèses.
- Classification des informations selon leur urgence.
- Production de notes décisionnelles.
- Création d’un tableau de bord interactif.

Ce prototype explore les possibilités de l’IA générative dans les processus administratifs. Les documents générés nécessitent une relecture.

[Démonstration](https://diploiacongo-gh2mesrpubqwo4nw6fk8xu.streamlit.app/)

#### OncoSignal — Veille scientifique et recherche documentaire

**Python · FastAPI · MCP · SQLite · Docker**

Prototype de veille scientifique consacré à la recherche et à l’organisation d’informations issues de sources publiques en oncologie.

**Réalisations :**

- Collecte d’informations scientifiques.
- Organisation et traçabilité des sources.
- Recherche documentaire avec citations.
- Développement d’outils MCP.
- Contrôles qualité et tests automatisés.

[Code source](https://github.com/clark94/oncosignal)

#### Kabyle Research Agents — Recherche documentaire et architecture RAG

**Python · FastAPI · BM25 · Recherche d’information**

Prototype expérimental de recherche documentaire orienté vers les ressources linguistiques kabyles.

**Réalisations :**

- Conception d’un moteur de recherche lexical BM25.
- Développement d’une API FastAPI.
- Structuration d’un catalogue documentaire expérimental.
- Étude d’une architecture RAG et de mécanismes de provenance.

Le projet distingue les fonctions implémentées des évolutions envisagées, notamment la recherche hybride et les intégrations Web3.

---

### 04. Analyse scientifique, santé & environnement

#### Sentinelle Environnement — Analyse environnementale et cartographie

**Python · SQLite · Leaflet · API OpenAI · Docker · Azure**

Prototype de recherche environnementale associant exploration de données, cartographie et extraction d’informations documentaires.

**Réalisations :**

- Exploration de données d’émissions industrielles.
- Cartographie d’établissements synthétiques.
- Extraction et structuration d’observations documentaires.
- Intégration d’une étape de validation humaine.
- Développement d’une interface d’analyse.
- Déploiement sur Azure Container Apps.

Le prototype utilise des données fictives et ne calcule aucun risque médical.

[Démonstration](https://sentinelle-web.nicestone-c147b55a.francecentral.azurecontainerapps.io/)

#### ClinicalFiguresR — Visualisation de données d’essais cliniques

**R · Analyse statistique · Visualisation scientifique**

Projet de création de graphiques destinés à l’analyse et à la présentation de données d’essais cliniques.

**Réalisations :**

- Visualisation des événements indésirables.
- Graphiques de suivi de paramètres biologiques.
- Forest plots.
- Courbes de survie de Kaplan-Meier.
- Production de figures scientifiques reproductibles.

---

### 05. Applications métier & Transformation numérique

#### SIGRHE — Système intelligent de gestion des ressources humaines

Prototype d’application métier consacré à la digitalisation de la gestion des agents publics.

**Fonctionnalités :**

- Gestion des dossiers et carrières des agents.
- Suivi des congés.
- Simulation de solde et de retraite.
- Tableaux de bord RH.
- Contrôles de cohérence et signalement d’anomalies.
- Assistant RH.

Le prototype repose sur des données fictives.

#### Bomengo — Plateforme de gestion immobilière et patrimoniale

Application de démonstration consacrée à la gestion du patrimoine immobilier.

**Fonctionnalités :**

- Gestion administrative et juridique.
- Suivi des travaux.
- Parcours acheteur.
- Simulation de financement.
- Tableaux de bord financiers.

#### Congo Terminal — Analyse et pilotage de performance opérationnelle

Contribution à la conception d’une solution Data & BI pour le suivi des opérations d’un terminal portuaire, en collaboration à distance avec un interlocuteur Data & IT.

**Périmètre étudié :**

- Suivi des performances par shift et des indicateurs opérationnels.
- Analyse des interruptions et anomalies.
- Automatisation de rapports.
- Architecture associant SQL, Python, Power Apps et Power BI.
- Cadrage de prévisions de productivité, de fin d’escale et de risques de congestion.
- Conception de modules complémentaires NLP, RAG et Computer Vision, selon les données disponibles et les autorisations.

Projet interne : code et données non publiés. Les modules prévus sont distingués des fonctionnalités effectivement réalisées.

#### Archer Congo — Assistant de gestion administrative

Prototype d’assistant métier destiné à faciliter le travail administratif et le suivi des activités.

**Fonctionnalités étudiées :**

- Organisation des tâches.
- Suivi des actions.
- Préparation de comptes rendus.
- Assistance à la rédaction de documents.
- Centralisation des informations de travail.

---

## Ma démarche d’ingénierie

Au-delà des technologies, j’accorde une importance particulière à la qualité et à la fiabilité des solutions développées.

- **Comprendre :** identifier le problème métier, les besoins des utilisateurs et les contraintes.
- **Construire :** préparer les données, développer les modèles, les API et les interfaces.
- **Évaluer :** mesurer les performances, contrôler la qualité et documenter les limites.
- **Déployer :** rendre les prototypes accessibles et faciliter leur utilisation.
- **Améliorer :** intégrer les retours utilisateurs et faire évoluer les solutions.

Je veille à distinguer les démonstrateurs, les prototypes expérimentaux et les fonctionnalités validées.

## Ce que je peux apporter à une entreprise

Je souhaite contribuer à des projets associant :

- **Machine Learning :** modèles prédictifs, scoring, classification et régression.
- **Data Engineering :** pipelines, qualité des données, SQL et automatisation.
- **Computer Vision :** extraction de caractéristiques, détection d’anomalies et évaluation.
- **IA générative :** assistants documentaires, intégration de LLM et agents outillés.
- **Business Intelligence :** tableaux de bord, KPI et aide à la décision.
- **Développement logiciel et web :** applications Python, PHP/Laravel, API et interfaces HTML/CSS/JavaScript.
- **Recherche appliquée :** expérimentation, évaluation et documentation des résultats.

Mon objectif est de participer au développement de solutions fiables, compréhensibles et utiles aux équipes métier.

## Recherche de stage — 2027

Je recherche un **stage de fin d’études en Data Science, Machine Learning, Data Engineering ou Intelligence Artificielle**, à partir du **15 mars 2027**, pour une durée de **4 à 6 mois**.

Je suis particulièrement intéressé par les environnements où je peux contribuer à l’ensemble du cycle de vie d’un projet : compréhension des besoins, préparation des données, modélisation, développement, évaluation et déploiement.

**Domaines d’intérêt :** industrie, santé, énergie, finance, environnement, transport et transformation numérique.

Basé à Lyon, je suis ouvert aux opportunités dans d’autres villes françaises ainsi qu’à la mobilité internationale.

Une perspective de collaboration durable à l’issue du stage représente un intérêt particulier pour moi.

## Langues

- 🇫🇷 **Français** — Langue maternelle
- 🇬🇧 **Anglais** — B2
- 🇨🇳 **Chinois** — HSK4

## Contact et réalisations

- **GitHub :** [github.com/clark94](https://github.com/clark94)
- **Email :** [chancy-loicfranlly.mampouyaclark@univ-lyon2.fr](mailto:chancy-loicfranlly.mampouyaclark@univ-lyon2.fr)
- **Localisation :** Lyon, France — Mobile en France et à l’international
- **Disponibilité :** à partir du 15 mars 2027

---

*Des données aux modèles, des modèles aux applications, des applications aux décisions.*
