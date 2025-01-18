# 1. Introduction à Spark

## **Historique et Contexte**

### **MapReduce (Google)**

- En 2004, Google a publié un article introduisant **MapReduce**, un modèle de programmation conçu pour le traitement distribué de données massives.
- **Concepts clés de MapReduce** :
  - Divise les données en petites unités pour les traiter en parallèle.
  - Phases principales :
    - **Map** : Transformation des données (par ex., extraire des mots d'un texte).
    - **Reduce** : Agrégation des résultats (par ex., compter les mots).
- Limites de MapReduce :
  - Traitement par lots uniquement (inefficace pour les calculs interactifs ou en streaming).
  - Latence élevée due à l'écriture des données intermédiaires sur disque (**GFS**).

### **Hadoop (Yahoo!)**

- En 2006, Yahoo! a développé **Hadoop**, un projet open source basé sur le modèle MapReduce de Google.
- Composants principaux :
  - **HDFS** : Système de fichiers distribué pour stocker les données.
  - **MapReduce** : Moteur de calcul distribué.
  - **YARN** : Gestionnaire de ressources pour orchestrer les jobs.
- Succès et adoption massive dans l'industrie, mais les limitations de MapReduce étaient toujours présentes.

### **Spark (UC Berkeley)**

- En 2009, le projet **Apache Spark** a été initié par l'équipe AMPLab de l'UC Berkeley.
- Objectifs de Spark :
  - Réduire la latence des calculs. Les données distribuées sont stockées en mémoire (**RDD**).
  - Offrir un cadre unifié pour le traitement par lots, le streaming, et l'apprentissage automatique.
- Spark est devenu open source en 2010 et a été adopté par Apache en 2013.

---

## **Concepts de Traitement Distribué et Parallèle**

### **Traitement Distribué**

- Répartir les données et les tâches sur plusieurs machines (nœuds) pour paralléliser les calculs.
- Avantages :
  - Traitement rapide des grands ensembles de données.
  - Résilience : En cas de panne d'un nœud, les données sont récupérées depuis d'autres nœuds ou recalculées à partir des informations sauvegardées.

### **Traitement Parallèle**

- Diviser une tâche en sous-tâches exécutées simultanément sur différents threads ou processeurs.
- Utilisation combinée avec le traitement distribué dans Spark :
  - Parallélisation sur chaque machine pour optimiser l'utilisation des ressources (CPU, mémoire).

---

## **Avantages de Spark par Rapport à MapReduce**

1. **Vitesse** :

   - Utilisation de la mémoire (RAM) pour stocker les données intermédiaires au lieu du disque.
   - Calcul jusqu'à **100 fois plus rapide** pour certains workloads.

2. **API Simple et Unifiée** :

   - Langages supportés : Scala, Python, Java, R.
   - Une seule API pour le traitement par lots, le streaming, et l'apprentissage automatique.

3. **Traitement Polyvalent** :

   - **Streaming** : Données en temps réel.
   - **SQL** : Interrogation de données structurées.
   - **MLlib** : Algorithmes d'apprentissage automatique distribué.
   - **GraphX** : Analyse de graphes.

4. **Tolérance aux pannes** :

   - Utilisation des RDD (Resilient Distributed Datasets) pour garantir la résilience des données.

---

## **Architecture Spark**

### **Composants Clés**

1. **Master** :

   - Coordonne les ressources et les tâches entre les Workers.

2. **Workers** :

   - Exécutent les tâches assignées par le Master.
   - Contiennent les Executors.

3. **Executors** :

   - Processus responsables de l'exécution des tâches sur les Workers.
   - Gèrent les calculs et le stockage des données en mémoire.

4. **Driver** :

   - Point d'entrée d'une application Spark.
   - Transforme les opérations logiques en tâches physiques.

5. **Resource Manager** :

   - Gestionnaire de ressources pour le cluster.
   - Types : YARN, Mesos, Kubernetes.

---

### **Composants Logiciels**

1. **Spark Core** :

   - Module principal pour les RDD et le traitement distribué.

2. **Spark SQL** :

   - Exécution de requêtes SQL sur des données structurées via les DataFrames.

3. **Spark Streaming** :

   - Traitement des flux de données en temps réel.

4. **MLlib** :

   - Algorithmes de machine learning distribué (clustering, régression, etc.).

5. **GraphX** :

   - API pour l'analyse de graphes.

---

## **Modes de Déploiement de Spark**

1. **Local** :

   - Exécution sur une seule machine pour les tests ou le développement.

2. **Standalone** :

   - Mode de cluster indépendant où Spark gère ses propres ressources.

3. **YARN (Hadoop)** :

   - Spark s'exécute comme un framework sur Hadoop.

4. **Mesos** :

   - Gestionnaire de cluster pour exécuter plusieurs frameworks (Spark, Kafka, etc.).

5. **Kubernetes** :

   - Orchestration des conteneurs pour déployer et gérer Spark dans des environnements cloud-native.

---

## **Conclusion**

Cette introduction pose les bases pour comprendre Spark, son architecture, et ses avantages dans le traitement distribué. Les prochains chapitres approfondiront l'installation de Spark, les structures de données, et les cas d'utilisation pratiques.

