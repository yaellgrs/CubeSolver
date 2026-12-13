# 🧊 CubeSolver

Modélisation et résolution de Rubik's Cube en C++.

Un projet à deux pour construire, étape par étape, un solveur rapide :
modèle du cube, mouvements, algorithme de résolution (Kociemba) et interface graphique.

> 🚧 Projet en cours : le solveur et l'interface vivent encore sur des branches séparées.



## ✨ Fonctionnalités

- Représentation d'état du cube (arêtes, coins, orientations)
- Les 18 mouvements (U, D, F, B, L, R, leurs doubles et leurs inverses)
- Affichage terminal
- Interface Qt avec visualisation du cube, contrôles et mélange aléatoire *(branche `yael`)*
- Résolution par l'algorithme de Kociemba (two-phase) *(branche `enzo`, en cours)*

## 🗂️ Structure

| Dossier | Rôle |
|---|---|
| `src/Cube` | Représentation du cube |
| `src/Modele` | États, mouvements, algorithmes |
| `src/View` | Affichage terminal et interface graphique |
| `include/` | En-têtes correspondants |
| `tests/` | Tests (à étoffer) |
| `external/` | [dépendances externes : ...] |

Le projet suit une architecture MVC : le modèle (état + mouvements) est indépendant de la vue.

## 🛠️ Compilation

Prérequis : [compilateur C++17 ? / Qt ? à préciser]

```bash
# Avec make
make
./cube_solver

# Avec CMake
cmake -B build
cmake --build build
```

Sous Windows, ouvrir `CubeSolver.sln` dans Visual Studio.

## 🌿 Branches

- `main` : base commune, mouvements, affichage terminal
- `enzo` : algorithme de résolution (Kociemba, code de Lehmer, recherche)
- `yael` : interface Qt, visualisation, mélange aléatoire

## 👥 Auteurs

- [Yael](https://github.com/yaellgrs)
- [Enzo / Tageule](https://github.com/...)
