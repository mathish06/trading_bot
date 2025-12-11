# 📈 Trading Bot - PoC x Ramify Hackathon

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Type](https://img.shields.io/badge/Projet-Extra--Scolaire-purple)

## 📄 Contexte

Ce projet est un algorithme de trading quantitatif développé en **Python**.

Il a été conçu lors du **Hackathon PoC x Ramify**
Ils démontre ma capacité à traduire une logique financière en code performant et à gérer des contraintes d'allocation de portefeuille.

## 🧠 Logique Algorithmique

Le cœur du bot repose sur une analyse technique comparative et une gestion stricte du cash. Le code implémente une stratégie personnalisée de type **"Channel Breakout"** (Cassure de Canal).

### 1. Analyse du Signal (Normalisation)
Pour chaque actif, l'algorithme calcule sa position relative au sein de ses récents extrêmes (High/Low) sur des fenêtres glissantes spécifiques :
* Le prix est normalisé entre 0 et 1 selon la formule :
    $$Position = \frac{Prix - Lowest}{Highest - Lowest}$$
* **Actif A :** Analyse sur une fenêtre longue (30 périodes) et courte (10 périodes).
* **Actif B :** Analyse plus agressive sur des fenêtres courtes (13 et 4 périodes).

### 2. Pondération et Allocation (Weighting)
L'algorithme transforme ces signaux bruts en décision d'allocation avec une priorisation des actifs :
* **Sensibilité :** Le signal de l'Actif B est amplifié (puissance 0.7) tandis que celui de l'Actif A est lissé (carré) pour filtrer le bruit.
* **Priorité d'allocation :** L'Actif B est servi en priorité dans le portefeuille.
* **Gestion du Cash :** L'Actif A comble l'allocation restante ("Remaining Cash"). Si aucun signal n'est fort, le bot reste liquide (Cash) pour minimiser le risque.

## 🛠️ Structure du Code

Le fichier principal contient la logique décisionnelle :
* `make_decision` : Fonction centrale appelée à chaque "epoch" (période).
* `get_channel_pos` : Fonction utilitaire calculant la force du signal technique.
* Gestion d'historique : Utilisation de listes dynamiques pour stocker les prix passés et calculer les métriques en temps réel.

## 👤 Auteur & Contact

**Mathis Haba**
*Étudiant en 2ème année à Epitech.*

Passionné par l'algorithmie et la finance, j'ai réalisé ce projet pour perfectionner ma gestion des structures de données et des logiques conditionnelles complexes.

Je suis actuellement à la recherche d'un **stage de 2ème année (4 à 6 mois)**. N'hésitez pas à parcourir le code pour évaluer la structure et la logique de mon travail.

* **Email :** [mathis1.haba@epitech.eu](mailto:mathis1.haba@epitech.eu)
