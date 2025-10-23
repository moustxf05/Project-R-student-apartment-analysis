# Analyse de Données d'Appartements Étudiants (R) 🎓🏠

Ce projet analyse des données concernant les appartements étudiants, probablement dans le cadre d'une SAE (Situation d'Apprentissage et d'Évaluation). Il comprend le **nettoyage** de données brutes et potentiellement l'**analyse exploratoire** ou la **modélisation** à l'aide de scripts en **langage R**.

---

## Objectif du Projet

L'objectif principal est de traiter et d'analyser des données sur les appartements étudiants (`Appartement_Etudiant_Promo.csv`) pour en extraire des informations pertinentes, possiblement liées aux prix, caractéristiques, ou localisations.

---

## Processus et Méthodologie ⚙️

1.  **Chargement des Données Brutes :**
    * Les données initiales sont chargées depuis `Appartement_Etudiant_Promo.csv`.
    * Le fichier `donne.csv` semble être un autre jeu de données utilisé ou généré durant le processus.
2.  **Nettoyage et Transformation (R) :**
    * Le script `SAE.r` contient le code R utilisé pour nettoyer, transformer et potentiellement analyser les données. Les opérations peuvent inclure la gestion des valeurs manquantes, la correction de types, la création de nouvelles variables, etc.
    * Le résultat du nettoyage est sauvegardé dans `Appartement_Etudiant_Promo_nettoye.csv`.
3.  **Analyse (R) :**
    * Le script `SAE.r` effectue probablement aussi des analyses statistiques ou des visualisations sur les données nettoyées. Les détails spécifiques de l'analyse sont documentés dans le rapport.
4.  **Documentation :**
    * Le fichier `projet_appartement.pdf` contient le rapport complet du projet, détaillant la démarche, les analyses effectuées et les conclusions.

---

## Technologies et Outils Utilisés 🛠️

* **Langage :** R
* **Bibliothèques R possibles :** `dplyr`, `readr`, `ggplot2`, `tidyr` (supposé, basé sur les tâches typiques de nettoyage et d'analyse en R)
* **Format de données :** CSV

---

## Structure du Dépôt 🗂️

* `Appartement_Etudiant_Promo.csv`: Données brutes initiales.
* `SAE.r`: Script R contenant le code de nettoyage et d'analyse.
* `Appartement_Etudiant_Promo_nettoye.csv`: Données après nettoyage.
* `donne.csv`: Fichier de données additionnel ou intermédiaire.
* `projet_appartement.pdf`: Rapport détaillé du projet.

---

## Comment Utiliser ▶️

1.  **Prérequis :** Avoir R et RStudio (ou un autre IDE R) installés, ainsi que les bibliothèques R nécessaires mentionnées ou importées dans `SAE.r`.
2.  **Exécution :** Ouvrir et exécuter le script `SAE.r` dans un environnement R. Assurez-vous que les fichiers CSV (`Appartement_Etudiant_Promo.csv` et potentiellement `donne.csv`) sont dans le répertoire de travail défini par le script ou ajustez les chemins dans le code.
3.  **Sortie :** Le script générera le fichier `Appartement_Etudiant_Promo_nettoye.csv` et effectuera les analyses/visualisations définies.
4.  **Consulter le Rapport :** Lire `projet_appartement.pdf` pour une compréhension complète de la démarche et des résultats.
