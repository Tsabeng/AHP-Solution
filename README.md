# 🎯 AHP Decision Maker — Aide Multicritère à la Décision

Application web basée sur le **Processus d'Analyse Hiérarchique (AHP)** de Thomas Saaty, permettant de structurer et résoudre des problèmes de décision multicritère.

> **Projet réalisé dans le cadre du cours de Pr YOUH Xaviera — Université de Yaoundé 1, Avril 2026**

---

## 🌐 Démo en ligne

👉 **[Accéder à l'application](https://votre-username.github.io/ahp-decision-maker/)**

---

## 📋 Fonctionnalités

- Définition d'un objectif de décision
- Ajout de critères **numériques** ou **catégoriels** (avec échelle de préférence personnalisée)
- Saisie des scores de chaque alternative pour chaque critère
- Construction interactive de la **matrice de comparaison par paires** (échelle de Saaty 1–9)
- Calcul automatique des **poids des critères** par vecteur propre
- **Vérification de la cohérence** (RC ≤ 10%) avec explication détaillée en cas d'incohérence
- Affichage du **classement final** des alternatives avec graphique en barres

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

| Type | Description | Exemple |
|------|-------------|---------|
| **Numérique** | Valeur chiffrée directe | Prix (en FCFA), RAM (en Go) |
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
   - Critère **numérique** → entrez la valeur directement
   - Critère **catégoriel** → sélectionnez le niveau dans la liste déroulante

**Exemple :**

| Alternative | Prix (FCFA) | Performance | Autonomie |
|-------------|-------------|-------------|-----------|
| Dell XPS 15 | 750 000 | Excellent | Bon |
| MacBook Pro | 950 000 | Excellent | Excellent |
| HP Spectre | 680 000 | Bon | Moyen |

---

### Étape 4 — Comparaison par paires

Remplissez la **matrice de comparaison par paires** des critères selon l'**échelle de Saaty** :

| Valeur | Signification |
|--------|---------------|
| **1** | Égale importance |
| **3** | Le critère ligne est légèrement plus important |
| **5** | Fortement plus important |
| **7** | Très fortement plus important |
| **9** | Absolument plus important |
| **2, 4, 6, 8** | Valeurs intermédiaires |
| **1/3, 1/5…** | Importance inverse (colonne > ligne) |

> 💡 Seule la **moitié supérieure** de la matrice est saisie. Les réciproques (moitié inférieure) sont calculées automatiquement.

**Exemple :** Si le Prix est **3× plus important** que la Performance, sélectionnez `3` dans la cellule (Prix, Performance). La cellule (Performance, Prix) affichera automatiquement `1/3`.

---

### Étape 5 — Résultats

L'application affiche :

#### ✅ Si la matrice est cohérente (RC ≤ 10%)

- **λmax**, **IC** (Indice de Cohérence), **IA** (Indice Aléatoire), **RC** (Ratio de Cohérence)
- **Meilleure alternative** mise en évidence
- **Classement complet** avec scores en pourcentage
- **Poids de chaque critère** dérivé de la matrice

#### ❌ Si la matrice est incohérente (RC > 10%)

- Affichage du RC calculé
- **Explication de la cause** de l'incohérence (violation de transitivité)
- Invitation à revoir la matrice de comparaison
- Résultats affichés à titre indicatif uniquement

---

## 🧮 Méthode de calcul

L'application implémente les étapes AHP suivantes :

1. **Normalisation** : chaque colonne de la matrice est divisée par sa somme
2. **Vecteur de priorité** : moyenne de chaque ligne de la matrice normalisée → poids des critères
3. **λmax** : `Σ (somme_colonne_j × poids_j)`
4. **Indice de Cohérence** : `IC = (λmax − n) / (n − 1)`
5. **Ratio de Cohérence** : `RC = IC / IA`
6. **Scores finaux** : pour chaque alternative, `score = Σ (poids_critère × score_normalisé)`

**Valeurs de l'Indice Aléatoire (Saaty) :**

| n | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| IA | 0 | 0 | 0.58 | 0.90 | 1.12 | 1.24 | 1.32 | 1.41 | 1.45 | 1.49 |

---

## 🛠️ Installation & Déploiement local

Aucune dépendance requise. L'application est un fichier HTML autonome.

```bash
# Cloner le dépôt
git clone https://github.com/votre-username/ahp-decision-maker.git

# Ouvrir directement dans le navigateur
cd ahp-decision-maker
open index.html
```

---

## ☁️ Déploiement sur GitHub Pages

1. Pusher le code sur GitHub
2. Aller dans **Settings → Pages**
3. Sélectionner la branche `main` et le dossier `/ (root)`
4. Cliquer sur **Save**
5. L'application sera disponible sur `https://votre-username.github.io/ahp-decision-maker/`

---

## 📁 Structure du projet

```
ahp-decision-maker/
├── index.html      # Application complète (HTML + CSS + JS)
└── README.md       # Documentation
```

---

## 👨‍💻 Auteur

**FOUOTSOP FOSSO Patrick**  
Université de Yaoundé 1 — Avril 2025  
Cours : Analytical Hierarchy Process — Pr YOUH Xaviera

---

## 📄 Licence

Projet académique — Université de Yaoundé 1
