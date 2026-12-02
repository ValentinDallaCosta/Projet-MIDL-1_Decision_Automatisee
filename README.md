# Élimination de quantificateurs dans la théorie des ordres denses (DO)

Implémentation en **Python 3** d'une procédure de décision automatisée pour la théorie des ordres denses (DO). Ce programme détermine la validité d'une formule logique close du premier ordre (contenant des quantificateurs $\forall, \exists$ et des relations d'ordre $<$ et d'égalité $=$) en la réduisant étape par étape à une constante logique ($\top$ ou $\bot$).

*Projet réalisé dans le cadre de la Double Licence Mathématiques-Informatique (MIDL) — Année 2025-2026.*

---

## Fonctionnalités principales

* **Manipulation d'arbres syntaxiques (AST) :** Parcours récursif, calcul des variables libres, dualité et transformations logiques.
* **Vérification des hypothèses :** Clôture automatique des formules, vérification des symboles relationnels ($<, =$) et de la forme prénexe, conversion des quantificateurs universels en existentiels ($\forall x.\varphi \leftrightarrow \neg\exists x.\neg\varphi$).
* **Prétraitement logique :** Conversion en Forme Normale Négative (NNF), élimination des négations sur les comparaisons, passage en Forme Normale Disjonctive (DNF) et distribution des quantificateurs existentiels sur les disjonctions.
* **Élimination des quantificateurs :** Suppression des variables quantifiées depuis l'intérieur vers l'extérieur (substitution d'égalités, transitivité des inégalités $v < x \land x < u \Rightarrow v < u$, détection de contradictions $x < x \equiv \bot$).
* **Interface en ligne de commande (CLI) :** Saisie interactive de formules par menus récursifs, mode pas-à-pas détaillé ou condensé, et suite de tests unitaires.

---

## Architecture du projet

Le dossier `DECISION/` est structuré de manière modulaire :

| Fichier | Rôle |
| :--- | :--- |
| `syntax.py` | Définition des classes représentant l'arbre syntaxique des formules logiques. |
| `fonctions.py` | Cœur algorithmique : transformations (NNF, DNF), prétraitement, élimination de variables, décision et constructeur interactif. |
| `fonctions_tests.py` | Suite de tests unitaires couvrant chaque étape de la procédure (`test_global()`). |
| `main.py` | Point d'entrée CLI proposant les différents modes d'exécution. |

---

## Choix algorithmiques et structures de données

Pour simplifier la phase d'élimination des quantificateurs après le passage en DNF, la représentation sous forme d'arbre syntaxique laisse place à une **représentation par listes structurées** :

1. La formule est décomposée en une liste de sous-formules conjonctives (équivalente à une disjonction $\bigvee_j \exists x\,\psi_j$).
2. Pour éliminer une variable $x$ dans une conjonction, les termes sont regroupés en **5 sous-listes** :
   * Les quantificateurs (et leurs éventuelles négations)
   * Les inégalités de la forme $x < u$
   * Les inégalités de la forme $u < x$
   * Les égalités de la forme $x = u$
   * Les termes ne contenant pas $x$

Cette structure permet de traiter efficacement les trois cas de réduction (substitution par égalité, combinaison par transitivité, ou élimination directe) tout en conservant l'intégrité logique des négations.

---

## Installation et utilisation

**Prérequis :** Python 3.x (aucune dépendance externe requise).

1. Ouvrez un terminal dans le répertoire `DECISION` :
   ```bash
   cd DECISION
   ```

2. Lancez le programme principal :
   ```bash
   python3 main.py
   ```

3. Choisissez l'un des 3 modes proposés :
   * **Choix 1 — Tests unitaires :** Exécute tout ou partie de la suite de tests (`fonctions_tests.py`).
   * **Choix 2 — Formule prédéfinie :** Lance la procédure de décision sur une formule d'exemple avec affichage détaillé des étapes.
   * **Choix 3 — Saisie interactive :** Permet de construire sa propre formule logique étape par étape (constantes, comparaisons, négations, opérateurs booléens, quantificateurs) avant d'en décider la validité.

---

## Auteurs

* **Valentin Dalla-Costa**
* **Baptiste Elissalde**
