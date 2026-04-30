# 🎯 AHP Decision Maker — Aide Multicritère à la Décision

Application web basée sur le **Processus d'Analyse Hiérarchique (AHP)** de Thomas Saaty, permettant de structurer et résoudre des problèmes de décision multicritère.

> **Projet réalisé dans le cadre du cours de Pr YOUH Xaviera — Université de Yaoundé 1, Avril 2026**

---

## 🌐 Démo en ligne

👉 **[Accéder à l'application](https://ahp-decision.netlify.app/)**

---

## 📦 Dépôt GitHub

👉 **[Voir le code source](https://github.com/Tsabeng/AHP-Solution)**

---

## 📋 Fonctionnalités

* Définition d'un objectif de décision
* Ajout de critères **numériques** ou **catégoriels** (avec échelle de préférence personnalisée)
* Saisie des scores de chaque alternative pour chaque critère
* Construction interactive de la **matrice de comparaison par paires** (échelle de Saaty 1–9)
* Calcul automatique des **poids des critères** par vecteur propre
* **Vérification de la cohérence** (RC ≤ 10%) avec explication détaillée en cas d'incohérence
* Affichage du **classement final** des alternatives avec graphique en barres

---

## 🚀 Guide d'utilisation

L'application se déroule en **5 étapes** guidées :

---

### Étape 1 — Objectif

Saisissez l'objectif de votre décision dans le champ prévu.

**Exemple :** `Choisir le meilleur ordinateur portable pour le travail`

> Cet objectif représente le sommet de la hiérarchie AHP.

---

### Étape 2 — Critères

Ajoutez les critères sur lesquels seront évaluées vos alternatives.

**Deux types de critères sont disponibles :**

| Type           | Description                       | Exemple                                |
| -------------- | --------------------------------- | -------------------------------------- |
| **Numérique**  | Valeur chiffrée directe           | Prix (en FCFA), RAM (en Go)            |
| **Catégoriel** | Niveaux de préférence avec scores | Excellent=10, Bon=7, Moyen=4, Faible=1 |

**Pour un critère catégoriel**, renseignez les valeurs au format :

```
Excellent=10, Bon=7, Moyen=4, Faible=1
```

> ⚠️ Les scores doivent être en ordre décroissant de préférence (meilleur = score le plus élevé).

---

### Étape 3 — Alternatives & Scores

1. Ajoutez chaque alternative (candidat, produit, option…)
2. Pour chaque alternative, saisissez sa valeur pour chaque critère :

   * Critère **numérique** → entrez la valeur directement
   * Critère **catégoriel** → sélectionnez le niveau dans la liste déroulante

---

### Étape 4 — Comparaison par paires

Remplissez la **matrice de comparaison par paires** des critères selon l'**échelle de Saaty** :

| Valeur         | Signification                 |
| -------------- | ----------------------------- |
| **1**          | Égale importance              |
| **3**          | Légèrement plus important     |
| **5**          | Fortement plus important      |
| **7**          | Très fortement plus important |
| **9**          | Absolument plus important     |
| **2, 4, 6, 8** | Valeurs intermédiaires        |
| **1/3, 1/5…**  | Importance inverse            |

> 💡 Seule la moitié supérieure de la matrice est saisie. Les valeurs inverses sont calculées automatiquement.

---

### Étape 5 — Résultats

#### ✅ Si la matrice est cohérente (RC ≤ 10%)

* λmax, IC, IA, RC
* Meilleure alternative mise en évidence
* Classement complet avec scores
* Poids des critères

#### ❌ Si incohérence (RC > 10%)

* Affichage du ratio RC
* Explication du problème (non-transitivité)
* Suggestion de correction

---

## 🧮 Méthode de calcul

1. **Normalisation** des colonnes
2. **Vecteur de priorité** (moyenne des lignes)
3. **λmax** : `Σ (somme_colonne × poids)`
4. **IC** : `(λmax − n) / (n − 1)`
5. **RC** : `IC / IA`
6. **Score final** : `Σ (poids × score normalisé)`

---

## 🛠️ Installation locale

```bash
git clone https://github.com/Tsabeng/AHP-Solution.git
cd AHP-Solution
```

Puis ouvrir simplement :

```
index.html
```

---

## 📁 Structure du projet

```
AHP-Solution/
├── index.html
└── README.md
```

---

## 👨‍💻 Auteur

**DELPHAN TSABENG**
Université de Yaoundé 1 — Avril 2026
Cours : Analytical Hierarchy Process
Encadrement : Pr YOUH Xaviera / MR PATRICK FOUOTSOP FOSSO

---

## 📄 Licence

Projet académique — Université de Yaoundé 1
