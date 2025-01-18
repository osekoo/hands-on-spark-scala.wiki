Ce tutoriel vous guide à travers les étapes pour configurer un projet Scala dans Visual Studio Code (VS Code), un IDE léger et flexible. Vous apprendrez à installer les extensions nécessaires, configurer un projet Scala avec SBT, et écrire et exécuter une application Scala simple.


## **Prérequis**

Avant de commencer, assurez-vous que les éléments suivants sont installés sur votre machine :
- **Java JDK** (version 8 ou supérieure).
- **SBT** (Scala Build Tool).
- **Scala** (version compatible, comme Scala 2.12 ou 2.13).
- **Visual Studio Code**.


## **Étape 1 : Installer les Extensions VS Code**

1. **Ouvrir le Gestionnaire d'Extensions :**
   - Cliquez sur l'icône des extensions dans la barre latérale gauche de VS Code ou appuyez sur `Ctrl+Shift+X`.

2. **Rechercher l'Extension Metals :**
   - Tapez « Metals » dans la barre de recherche.
   - Installez l'extension « Scala (Metals) », qui offre un support complet pour Scala, y compris la compilation, l’autocomplétion et la navigation dans le code.

3. **Installer l'Extension SBT** (facultatif) :
   - Recherchez et installez l'extension « SBT » pour exécuter des commandes directement depuis VS Code.


## **Étape 2 : Créer un Nouveau Projet Scala**

1. **Ouvrir le Terminal :**
   - Accédez à `View > Terminal` ou utilisez le raccourci `Ctrl+\``.

2. **Générer un Projet Scala avec SBT :**
   - Exécutez la commande suivante dans le terminal :
     ```bash
     sbt new scala/scala-seed.g8
     ```
   - Fournissez les informations requises, telles que le nom du projet (par exemple, `MyScalaProject`) et la version de Scala (par exemple, `2.12.18`).

3. **Ouvrir le Projet dans VS Code :**
   - Dans VS Code, cliquez sur « File > Open Folder ».
   - Sélectionnez le dossier du projet nouvellement généré.

## **Étape 3 : Comprendre la Structure du Projet**

Le projet généré comprend les dossiers et fichiers suivants :

```
MyScalaProject/
|-- src/
|   |-- main/
|   |   |-- scala/
|   |       |-- Main.scala
|   |-- test/
|-- build.sbt
|-- project/
|   |-- build.properties
|-- target/
```

### **Explication des Composants :**
- **`src/main/scala`** : Contient le code source principal.
- **`src/test/scala`** : Contient les tests unitaires.
- **`build.sbt`** : Fichier de configuration pour SBT, qui gère les dépendances et les paramètres du projet.
- **`project/build.properties`** : Spécifie la version de SBT à utiliser.


## **Étape 4 : Modifier le Fichier `build.sbt`**

Ajoutez des dépendances dans `build.sbt` si vous prévoyez d'utiliser des bibliothèques externes.

### **Exemple de Contenu :**
```scala
name := "MyScalaProject"

version := "0.1"

scalaVersion := "2.12.18"

libraryDependencies ++= Seq(
  // Ajoutez vos dépendances ici
)
```


## **Étape 5 : Créer une Classe Scala**

1. **Naviguer dans le Dossier `src/main/scala` :**
   - Faites un clic droit sur le dossier `scala` et sélectionnez « New File ».
   - Donnez-lui le nom `Main.scala`.

2. **Ajouter du Code Scala :**
   ```scala
   object Main {
     def main(args: Array[String]): Unit = {
       println("Hello, Scala World!")
     }
   }
   ```

3. **Sauvegarder le Fichier :**
   - Appuyez sur `Ctrl+S` (Windows/Linux) ou `Cmd+S` (macOS).


## **Étape 6 : Exécuter l’Application Scala**

1. **Compiler le Projet avec SBT :**
   - Dans le terminal, exécutez :
     ```bash
     sbt compile
     ```
   - Cela vérifie et compile tous les fichiers Scala du projet.

2. **Exécuter l’Application :**
   - Lancez la commande suivante :
     ```bash
     sbt run
     ```
   - Le résultat attendu dans la console est :
     ```
     Hello, Scala World!
     ```

## **Conclusion**

Ce tutoriel vous a montré comment configurer un projet Scala avec VS Code, ajouter des dépendances, et exécuter une application Scala simple. Cette configuration constitue une base solide pour développer des applications Scala plus complexes. Si vous avez des questions ou rencontrez des problèmes, n’hésitez pas à demander de l’aide !

