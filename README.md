# Calculateur risk arb

Rendement espéré d'un deal de merger arbitrage (cash, titres ou mixte), à partir de trois scénarios pondérés :

- **Rupture** : x %, le cours revient à un prix donné
- **Surenchère** : y %, l'offre monte de Y %
- **Central** : z = 100 − x − y, au prix de l'offre

La page en déduit la probabilité de closing, le rendement espéré net et annualisé, le point mort, le prix d'achat maximum et une table de sensibilité.

Tout tient dans `index.html`, sans build : ouvrez le fichier dans un navigateur. Les saisies restent dans le navigateur.

Les chiffres de départ sont fictifs. Outil de calcul, pas un conseil en investissement.
