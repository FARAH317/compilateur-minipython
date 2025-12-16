# Compilateur MiniPython

## 📋 Description

Un compilateur complet pour le langage **MiniPython**, développé dans le cadre du module de compilation à l'Université de Tlemcen. Ce projet implémente toutes les phases de compilation : analyse lexicale, syntaxique, sémantique, génération de code intermédiaire (TAC) et exécution.

## 👥 Auteurs

**Étudiants en 4ème année Ingénieur Informatique**  
Université Abou Bekr Belkaid - Tlemcen  
Département d'Informatique

---

## 🎯 Fonctionnalités

Le compilateur MiniPython supporte les fonctionnalités suivantes :

### Types de données
- `int` - Nombres entiers
- `float` - Nombres flottants
- `bool` - Booléens
- `string` - Chaînes de caractères

### Structures de contrôle
- `if-else` - Conditions
- `while` - Boucles

### Opérateurs
- Arithmétiques : `+`, `-`, `*`, `/`
- Comparaison : `<`, `>`, `<=`, `>=`, `==`, `!=`
- Logiques : `&&`, `||`, `!`

### Autres
- Déclaration de variables
- Affectation
- Instruction `print()`
- Commentaires multi-lignes `/* ... */`

---

## 🔧 Installation

### Prérequis

1. **Python 3.7+**
2. **Bibliothèques Python**
   ```bash
   pip install anytree
   ```

3. **Graphviz (optionnel)** - Pour la génération d'images de l'AST
   
   **Sur Windows :**
   - Télécharger depuis [graphviz.org](https://graphviz.org/download/)
   - Ajouter `bin` au PATH système
   
   **Sur Linux (Ubuntu/Debian) :**
   ```bash
   sudo apt-get install graphviz
   ```
   
   **Sur macOS :**
   ```bash
   brew install graphviz
   ```

---

## 🚀 Utilisation

### Commande d'exécution

Pour compiler et exécuter un programme MiniPython :

```bash
python minipython_compiler.py monprogramme.minpython
```

### Exemple de programme MiniPython

Créez un fichier `monprogramme.minpython` :

```
int x, y, somme;
x = 10;
y = 20;
somme = x + y;
print(somme);

if (somme > 25) {
    print(1);
} else {
    print(0);
}

int i;
i = 0;
while (i < 5) {
    print(i);
    i = i + 1;
}
```

### Sortie du compilateur

Le compilateur affiche :
1. **Code source** - Le code original
2. **Phase lexicale** - Liste des tokens
3. **AST syntaxique** - Arbre de syntaxe abstraite
4. **Analyse sémantique** - Vérification des types et variables
5. **Table des symboles** - Variables déclarées
6. **AST visuel** - Représentation arborescente
7. **Code intermédiaire (TAC)** - Code à trois adresses
8. **Exécution** - Résultats du programme

---

## 📁 Structure du projet

```
.
├── minipython_compiler.py      # Compilateur principal
├── monprogramme.minpython      # Votre programme source
├── ast_file.dot                # Fichier DOT généré (AST)
└── ast_file.png                # Image de l'AST (si Graphviz installé)
```

---

## 🔍 Phases de compilation

### 1. Analyse Lexicale
Découpe le code source en tokens (mots-clés, identifiants, opérateurs, etc.)

### 2. Analyse Syntaxique
Construit l'arbre de syntaxe abstraite (AST) selon la grammaire du langage

### 3. Analyse Sémantique
- Vérification de la déclaration des variables
- Construction de la table des symboles
- Annotations L-attribuées et S-attribuées

### 4. Génération de Code Intermédiaire
Produit du code à trois adresses (TAC) avec :
- Instructions LOAD, STORE
- Opérations arithmétiques et logiques
- Labels pour les structures de contrôle

### 5. Exécution
Interprète le code intermédiaire et affiche les résultats

---

## 📝 Exemple complet

**Fichier : `exemple.minpython`**
```
/* Programme de calcul de factorielle simplifié */
int n, fact, i;
n = 5;
fact = 1;
i = 1;

while (i <= n) {
    fact = fact * i;
    i = i + 1;
}

print(fact);
```

**Exécution :**
```bash
python minipython_compiler.py exemple.minpython
```

**Résultat attendu :**
```
120
```

---

## ⚠️ Gestion des erreurs

Le compilateur détecte et signale :
- Fichiers inexistants
- Variables non déclarées (erreur sémantique)
- Erreurs de syntaxe
- Erreurs d'exécution (division par zéro, etc.)

---

## 🎓 Contexte académique

Ce projet a été réalisé dans le cadre du module **Compilation** en 4ème année Ingénieur Informatique à l'Université de Tlemcen. Il illustre les concepts fondamentaux de la construction de compilateurs :

- Théorie des langages formels
- Grammaires et parsing
- Analyse sémantique
- Génération de code
- Optimisation

---

## 📚 Technologies utilisées

- **Python 3** - Langage d'implémentation
- **anytree** - Construction et visualisation de l'AST
- **Graphviz** - Génération de diagrammes
- **Regex** - Analyse lexicale

---

## 📄 Licence

Projet éducatif - Université de Tlemcen © 2024

---

## 🤝 Support

Pour toute question ou problème, contactez les auteurs ou votre encadrant de projet.

**Université Abou Bekr Belkaid - Tlemcen**  
Faculté des Sciences  
Département d'Informatique