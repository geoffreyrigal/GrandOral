# Grand Oral – Stratégie d'arrêts aux stands en Formule 1

Scripts Python et données utilisés pour mon **Grand Oral du Baccalauréat**. Le projet étudie, avec des outils de statistiques et de probabilités, l'effet du **nombre d'arrêts aux stands** et de la **dégradation des pneus** sur le résultat d'une course de Formule 1.

## Questions étudiées

1. **Y a-t-il un lien entre le nombre d'arrêts aux stands du vainqueur et son temps de course ?**
   Étude des vainqueurs de Grand Prix entre 2010 et 2024 (253 courses).
2. **Comment les pneus se dégradent-ils au cours d'un relais ?**
   Étude tour par tour du Grand Prix d'Imola 2024 (Russell, Hamilton, Piastri, Gasly).

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `ObtentionDonnees.py` | Récupère, pour chaque course, le vainqueur, son temps et son nombre d'arrêts via l'API Ergast. **Ce script ne fonctionne plus** : l'API Ergast a été fermée. Les données obtenues sont conservées dans `données2010-2024.txt`. |
| `données2010-2024.txt` | Données collectées : nombre de victoires par nombre d'arrêts (`{'1': 97, '2': 112, '3': 44}`), puis pour chaque course le couple *(nombre d'arrêts, temps du vainqueur)*. Seules les courses gagnées avec 1 à 3 arrêts sont gardées. |
| `ExploitationDonnees.py` | Calcule la moyenne et la dispersion des temps et du nombre d'arrêts, puis le **coefficient de corrélation de Pearson** entre ces deux séries. Les données sont recopiées directement dans le script. |
| `degradation_pneux.py` | Analyse les temps au tour d'Imola 2024 : moyenne, variance, écart type, découpage en relais (un tour de plus de 90 s marque un arrêt), **régressions linéaire et exponentielle** sur chaque relais avec leur coefficient R², et courbe de l'écart de chaque tour au meilleur tour. |
| `1719258576796.jpg`, `1719258576801.jpg` | Photos de la méthode suivie : collecte des données, moyennes et variances, coefficient de corrélation de Pearson. |

## Méthode

Pour *n* courses, chaque observation est un couple (Tᵢ, Nᵢ) : le temps de course et le nombre d'arrêts.

- Moyennes : T̄ = (1/n) Σ Tᵢ et N̄ = (1/n) Σ Nᵢ
- Variance : σ²_T = (1/n) Σ (Tᵢ − T̄)²
- Corrélation de Pearson :

  r = Σ (Tᵢ − T̄)(Nᵢ − N̄) / ((n − 1) · σ_T · σ_N)

r va de −1 à 1 : 1 signifie une corrélation positive parfaite, −1 une corrélation négative parfaite et 0 aucune corrélation.

## Résultats

Sortie de `ExploitationDonnees.py` :

```
Le temps de course moyen est de : 5836.998 sec
Le nombre d'arret moyen est :  1.791
La correlation :  0.28108564597691343
```

- Un vainqueur s'arrête en moyenne **1,8 fois**, et 2 arrêts est la stratégie la plus fréquente chez les vainqueurs (112 victoires sur 253).
- La corrélation entre le nombre d'arrêts et le temps de course est **faible et positive** (r ≈ 0,28) : plus d'arrêts va un peu avec des courses plus longues, mais ce n'est pas un lien fort.

> Remarque : dans `ExploitationDonnees.py`, les variables `ecart_tps` et `ecart_stop` contiennent des **variances** et non des écarts types (la racine carrée est prise seulement dans le calcul de la corrélation). Les lignes « écart type » affichées sont donc en réalité des variances.

## Lancer les scripts

Python 3 est nécessaire, avec les bibliothèques suivantes :

```bash
pip install numpy pandas matplotlib requests
```

```bash
python3 ExploitationDonnees.py   # statistiques et corrélation (2010-2024)
python3 degradation_pneux.py     # dégradation des pneus à Imola 2024, avec un graphique
```

`degradation_pneux.py` analyse Russell et Hamilton par défaut. Pour Gasly ou Piastri, il suffit de décommenter la ligne `calcul_tt(...)` qui correspond, en bas du script.

`degradation_pneux.py` appelle `os.system("cls")`, une commande Windows : sous Linux ou macOS, elle affiche seulement une erreur sans effet sur le reste du script.

## Sources

- Temps au tour d'Imola 2024 : [chronof1.com](https://chronof1.com)
- Résultats et arrêts aux stands 2010-2024 : API Ergast (aujourd'hui fermée)
- Temps de passage aux stands à Imola : environ 28 s
