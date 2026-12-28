# Brain Manifold Learning

L'objectif est de distinguer des patients schizophrènes de sujets contrôles à partir de leur connectivité cérébrale, mesurée en IRM fonctionnelle.

Pour chaque sujet, la matrice de connectivité fonctionnelle contient les corrélations entre les signaux de plusieurs régions cérébrales. Ces matrices sont symétriques définies positives (SPD) : elles ne vivent pas dans un espace linéaire/euclidien mais sur une variété riemannienne.

Tenir compte de cette géométrie améliore-t-il l'analyse et la classification par rapport à une approche euclidienne ?

La même démarche s'applique à de nombreuses autres données SPD : covariances EEG pour les interfaces cerveau-machine, tenseurs de diffusion en IRM, descripteurs de covariance en vision par ordinateur, etc.

## Données

Le jeu de données contient N = 86 sujets (46 contrôles, label 0 ; 40 patients, label 1). Chaque sujet est décrit par une matrice de corrélation 28 × 28. Les données proviennent du challenge MLSP 2014 Schizophrenia Classification et sont fournies par geomstats :

Pour commencer, vous devez :

1. Charger les données et vérifier le type et les dimensions de `data`, `patient_ids` et `labels`.
2. Étudier l'équilibre des classes et discuter son impact sur le choix des métriques d'évaluation.
3. Visualiser quelques matrices (heatmaps) de chaque classe, ainsi que la moyenne arithmétique de chaque groupe.
4. Examiner le spectre des matrices : valeurs propres minimale et maximale, conditionnement. Que remarquez-vous ? Quelles conséquences numériques peut-on anticiper ?

**Remarque :** si l'import de `geomstats` échoue (incompatibilité de versions avec NumPy), reconstruisez les matrices à partir des fichiers `train_FNC.csv` (378 corrélations = triangle supérieur) et `train_labels.csv` du dossier `geomstats/datasets/data/connectomes/`.

## **Cadre géométrique**

Les données appartiennent à la variété

$$ SPD(n) = \left\{ \Sigma \in \mathbb{R}^{n \times n} \mid \Sigma^\top = \Sigma,\\; x^\top \Sigma x > 0 \quad \forall x \ne 0 \right\}, \qquad n = 28. $$

C'est un **cône ouvert** de l'espace des matrices symétriques, de dimension

$$ \frac{n(n+1)}{2} = 406. $$

Contrairement à d'autres variétés, la géométrie n'est pas imposée : plusieurs métriques riemanniennes peuvent y être définies, chacune donnant des géodésiques, des moyennes et des distances différentes. Vous comparerez au moins :

| Métrique          | Distance                                                                            | Propriété clé                                               |
| ----------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Euclidienne       | $\|\Sigma_1-\Sigma_2\|_F$                                                  | Naïve, effet de « gonflement », sort du cône                |
| Affine-invariante | $\left\|\log\left(\Sigma_1^{-1/2}\Sigma_2\Sigma_1^{-1/2}\right)\right\|_F$ | Invariante par congruence, courbure négative                |
| Log-euclidienne   | $\|\log\Sigma_1-\log\Sigma_2\|_F$                                          | Plate (espace vectoriel via le logarithme), calculs rapides |
| Bures-Wasserstein | Transport optimal entre gaussiennes centrées                                        | Liée au transport optimal                                   |

Voir `geomstats.geometry.spd_matrices` (`SPDMatrices`, `SPDAffineMetric`, `SPDLogEuclideanMetric`, `SPDBuresWassersteinMetric`).

## **Objectifs**

Ce projet est libre : vous êtes encouragés à explorer, tester, analyser et poser vos propres questions. Les points ci-dessous constituent un fil directeur, mais vous n'êtes pas limités à ces questions : vous devez les modifier, les compléter et/ou les approfondir selon vos idées et votre créativité. À chaque étape, **comparez systématiquement l'approche euclidienne et au moins deux métriques riemanniennes.**

### **1. Vérification de la structure des données**

- Vérifier que toutes les matrices appartiennent bien à SPD(28) (symétrie, valeurs propres strictement positives).
- Illustrer la non-linéarité de l'espace : une combinaison convexe de deux matrices SPD reste-t-elle SPD ? Et une extrapolation
  $\Sigma_1 + t(\Sigma_2-\Sigma_1)$
  pour $t > 1$ ?
- Comparer l'évolution du déterminant le long du segment euclidien et le long de la géodésique affine-invariante entre deux sujets. Commenter l'effet de gonflement.

### **2. Calcul et visualisation de la moyenne de Fréchet**

- Calculer la moyenne de Fréchet globale et par classe avec geomstats (`FrechetMean`), pour chaque métrique.
- La comparer à la moyenne arithmétique (heatmaps, valeurs propres, déterminant).
- Visualiser la différence entre les moyennes des deux classes : quelles connexions semblent différer ?
- Étudier la convergence de l'algorithme (nombre d'itérations, initialisation, temps de calcul).

### **3. Vérification des outils géométriques**

- Vérifier numériquement la cohérence des applications exponentielle et logarithme (Exp ∘ Log = Id).
- Tracer la géodésique entre un sujet contrôle et un patient (quelques matrices intermédiaires).
- Calculer la matrice des distances géodésiques entre sujets. Quelle est la distance maximale ? Quels sujets sont les plus éloignés ?
- Les distances intra-classes sont-elles plus petites que les distances inter-classes ? La conclusion dépend-elle de la métrique ?

### **4. Projection sur l'espace tangent**

- Projeter les données sur l'espace tangent en la moyenne de Fréchet (application Log) et illustrer quelques exemples.
- Discuter : quelles contraintes doivent satisfaire les vecteurs tangents ? Pourquoi la contrainte de positivité disparaît-elle ?
- Vectoriser les matrices tangentes (triangle supérieur, termes hors-diagonaux pondérés par √2) et justifier ce choix.
- Quelle est l'influence du point de projection (moyenne globale, moyenne d'une classe, identité) ?

### **5. Réduction de dimension**

Réduire la dimension des données en 2D ou 3D à l'aide de :

- méthodes linéaires : ACP dans l'espace tangent (approximation de l'ACP géodésique), comparée à l'ACP euclidienne ;
- méthodes non linéaires : MDS sur les distances géodésiques, Isomap, t-SNE ou UMAP avec distances précalculées.

Colorer les projections par le vrai diagnostic : les classes sont-elles visibles ?

Combien de composantes faut-il pour expliquer 90 % de la variance ?

### **6. Statistiques descriptives**

- Étudier la distribution des points projetés : moyenne, variance, histogrammes, densités, par classe.
- Calculer la variance de Fréchet globale et par classe. Une classe est-elle plus dispersée ?
- Mettre en place un test de permutation sur la distance entre les moyennes de Fréchet des deux classes : la différence est-elle significative ?

### **7. Clustering des données projetées (K = 2)**

- Effectuer un clustering en testant au moins deux méthodes différentes, dont GMM (dans l'espace tangent ou sur les données réduites) et K-means riemannien (`RiemannianKMeans`).
- Visualiser les clusters, les centroïdes, covariances, poids, probabilités d'appartenance, etc.
- Comparer les clusters obtenus au vrai diagnostic (ARI, NMI, matrice de contingence) : la structure naturelle des données correspond-elle à la pathologie ?

### **8. Visualisation des matrices selon les clusters**

À partir des labels du clustering, afficher quelques matrices originales dans des `subplot`, en ajoutant leur étiquette de cluster et leur vrai diagnostic.

### **9. Classification supervisée**

À partir des vrais labels, tester au moins trois classifieurs, par exemple :

- Minimum Distance to Mean (MDM) : affecter chaque sujet à la classe dont la moyenne de Fréchet est la plus proche ;
- régression logistique ou SVM dans l'espace tangent ;
- k plus proches voisins avec la distance géodésique ;
- et une référence euclidienne (mêmes modèles sur les matrices vectorisées brutes).

Utiliser 50 % des données pour l'apprentissage et 50 % pour le test, puis une validation croisée stratifiée répétée (N = 86 est petit).

La moyenne de référence de l'espace tangent doit être calculée sur les données d'apprentissage uniquement : expliquer pourquoi.

### **10. Évaluation des modèles**

- Évaluer les performances des classifieurs avec : accuracy, AUC, F1-score, matrices de confusion, courbes ROC.
- Donner moyenne et écart-type sur les répétitions.
- Présenter un tableau récapitulatif méthode × métrique. Quel gain apporte la géométrie ? Est-il significatif au vu de la variance ?
- Tenir compte de cette géométrie améliore-t-il l'analyse et la classification par rapport à une approche euclidienne ?

### **11. Interprétation**

Remettre les coefficients du meilleur modèle linéaire tangent sous forme de matrice 28 × 28 et identifier les connexions les plus discriminantes. Ces résultats sont-ils stables d'une répétition à l'autre ?

## **Pour aller plus loin (bonus)**

- **Matrices de corrélation :** les données ont une diagonale unité. Discuter l'intérêt d'une géométrie propre aux matrices de corrélation plutôt qu'à SPD.
- **Robustesse :** régulariser les matrices mal conditionnées (shrinkage) et mesurer l'effet sur les résultats.
- **Transport parallèle :** recentrer les données vers une moyenne commune avant classification.
- **Généralisation :** appliquer la même chaîne à un autre jeu de données SPD, par exemple des covariances EEG d'imagerie motrice (bibliothèques MOABB et `pyriemann`).

## **Conseils pour une bonne maîtrise**

- Avancez étape par étape : assurez-vous de comprendre chaque partie avant de passer à la suivante.
- Visualisez régulièrement vos données et vos résultats — c'est souvent la façon la plus rapide de repérer un problème.
- Posez des questions : pourquoi cette méthode ? ce résultat a-t-il du sens ? que pourrait-on vérifier ?
- Documentez vos essais : cela vous aidera à rédiger votre rapport et à expliquer vos choix.

## **Au final, qu'est-ce qui est attendu ?**

Vous devez déposer un seul fichier PDF sur Moodle, dans Rendu Projet, au plus tard le 19 février 2027 pour les non alternants et le 19 mars 2027 pour les alternants.

Votre document doit contenir :

- vos figures,
- vos analyses,
- vos justifications,
- une discussion pour chaque étape,
- une synthèse finale.