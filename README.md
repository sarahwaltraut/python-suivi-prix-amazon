# Suivi automatique du prix d'un article sur Amazon (Python)

Un script Python qui récupère automatiquement le titre et le prix d'un article sur Amazon, chaque jour, et les ajoute à un fichier CSV pour suivre l'évolution du prix.

## La question

Comment collecter automatiquement une donnée publiée sur un site web, quand aucun fichier n'est disponible ?

## La démarche

1. **Récupération de la page** avec `requests`, en envoyant un en-tête de navigateur.
2. **Extraction** du titre et du prix dans le HTML avec BeautifulSoup.
3. **Nettoyage** : suppression des espaces et du symbole monétaire.
4. **Historisation** : ajout d'une ligne datée à un fichier CSV à chaque exécution.
5. **Automatisation** : exécution une fois par jour, et envoi d'un e-mail d'alerte quand le prix passe sous un seuil.

## Outils

Python, requests, BeautifulSoup, csv, pandas, Jupyter

## Limites

La structure des pages Amazon change régulièrement, et le site limite les accès automatisés : ce script est un exercice d'apprentissage du web scraping, pas un outil de production. Pour un usage réel, on privilégierait une API officielle.

## Fichiers

- `Amazon Web Scraper Project.ipynb` : le notebook commenté

## À propos

Projet guidé, réalisé en suivant un tutoriel.
