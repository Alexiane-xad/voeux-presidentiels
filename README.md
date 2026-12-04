# Les vœux présidentiels de la Ve République (1959–2025) — analyse textuelle

Projet de statistique textuelle réalisé en Licence Sciences du langage (Université Sorbonne Nouvelle, 2024-2025) par **Alexiane Arphexad**, **Dongun Kim** et **Vincent Lacoste**.

**Question de recherche :** le ton et la forme des vœux de fin d'année des présidents de la Ve République varient-ils selon des critères propres à chaque président (bord politique, génération, contexte historique) ?

## Corpus

67 discours de vœux, de Charles de Gaulle (vœux pour 1959) à Emmanuel Macron (vœux pour 2025), collectés sur plusieurs sources dont [vie-publique.fr](https://www.vie-publique.fr/) pour les discours à partir de François Mitterrand. Les textes ont été nettoyés à la main (erreurs typographiques, passages en majuscules).

| Président | Discours |
|---|---|
| Charles de Gaulle | 11 |
| Georges Pompidou | 5 |
| Valéry Giscard d'Estaing | 7 |
| François Mitterrand | 14 |
| Jacques Chirac | 12 |
| Nicolas Sarkozy | 5 |
| François Hollande | 5 |
| Emmanuel Macron | 8 |

## Méthodes

- Prétraitement : tokenisation NLTK, suppression de la ponctuation et des mots vides français
- Mots les plus fréquents (TF) et pondération TF-IDF (scikit-learn) par discours
- Nuage de mots sur l'ensemble du corpus (wordcloud)
- Polarité de chaque discours avec TextBlob et son extension française `textblob_fr`
- Comparaison du premier et du dernier discours de chaque président
- Longueur des discours et richesse lexicale (rapport mots uniques / mots totaux)

## Principaux résultats

- Un socle lexical stable (« France », « Français », « année ») et des termes liés à l'actualité : l'Algérie chez de Gaulle, le Koweït en pleine guerre du Golfe, la crise en 2009, « espoir » dans les vœux pour 2021.
- La formule « Mes chers compatriotes » apparaît avec François Mitterrand puis devient la norme.
- La polarité moyenne se situe entre 0,10 et 0,15. Valéry Giscard d'Estaing est le plus positif en moyenne (0,17) et Nicolas Sarkozy le moins positif (0,09).
- Les discours s'allongent au fil des présidences : environ 620 mots en moyenne pour Georges Pompidou contre plus de 2 300 pour Emmanuel Macron.

## Limites et pistes

- **Richesse lexicale :** le rapport mots uniques / mots totaux baisse mécaniquement quand le texte s'allonge. Recalculée sur les 500 premiers mots de chaque discours, la richesse d'Emmanuel Macron rejoint celle de ses prédécesseurs (0,53) et seul Valéry Giscard d'Estaing reste nettement en dessous (0,47). Une mesure indépendante de la longueur comme le MATTR serait plus adaptée.
- **Polarité :** `textblob_fr` repose sur un lexique et n'a pas été comparé à une annotation manuelle. Les écarts entre présidents sont faibles et les seuils positif / neutre / négatif (0,10 et 0,15) sont arbitraires.
- **Pistes :** classification du président à partir d'un extrait (TF-IDF + régression logistique puis CamemBERT) et comparaison avec un modèle de sentiment français pré-entraîné.

## Structure du dépôt

```
data/
  corpus.csv        # les 67 discours (colonnes title, text)
  txt/              # un fichier .txt par discours (Président_Année.txt)
notebooks/
  analyse_voeux_presidentiels.ipynb
docs/
  rapport.pdf       # rapport d'analyse (14 pages)
requirements.txt
```

## Lancer l'analyse

```bash
pip install -r requirements.txt
jupyter notebook notebooks/analyse_voeux_presidentiels.ipynb
```

Le notebook télécharge lui-même les ressources NLTK nécessaires au premier lancement.
