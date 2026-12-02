# Poster scientifique — Initiation à la recherche

Poster scientifique réalisé en LaTeX dans le cadre du cours
d'initiation à la recherche du Master Informatique.

Le poster utilise Gemini, un thème LaTeX basé sur Beamerposter.

## 1. Installation des dépendances

### Ubuntu / Debian

Installer LaTeX, les outils de compilation et les polices :

```bash
sudo apt update
sudo apt install texlive-full latexmk make fonts-raleway fonts-lato
fc-cache -fv
```

Attention : texlive-full nécessite plusieurs gigaoctets d'espace disque.

### Extension VS Code

Installer LaTeX Workshop :

```bash
code --install-extension James-Yu.latex-workshop
```

## 2. Ouvrir le projet

Depuis la racine du dépôt Initiation-Recherche :

```bash
cd poster
code .
```

Il est recommandé d'ouvrir directement le dossier poster dans VS Code
afin de charger sa configuration locale.

## 3. Compilation avec VS Code

1. Ouvrir poster.tex.
2. Appuyer sur Ctrl + Alt + B pour compiler.
3. Appuyer sur Ctrl + Alt + V pour afficher le PDF.

La configuration du projet active automatiquement :

- La sauvegarde automatique.
- La compilation avec LuaLaTeX.
- La recompilation à chaque modification enregistrée.
- L'actualisation automatique de l'aperçu PDF.
- L'affichage du PDF à droite du code source.

Aucune configuration supplémentaire de VS Code n'est nécessaire.

## 4. Compilation depuis le terminal

Compiler le poster :

```bash
make
```

Ouvrir le PDF :

```bash
xdg-open poster.pdf
```

Compiler automatiquement à chaque modification :

```bash
TEXINPUTS="./colorthemes//:" latexmk -lualatex -pvc poster.tex
```

Supprimer les fichiers générés :

```bash
make clean
```

## 5. Structure du projet

- poster.tex : contenu et structure du poster.
- poster.bib : références bibliographiques.
- beamerthemegemini.sty : thème principal.
- colorthemes/ : thèmes de couleurs.
- Makefile : automatisation de la compilation.
- .vscode/ : configuration partagée de VS Code.
- .gitignore : exclusion des fichiers générés.
- LICENSE.md : licence du template Gemini.

## 6. Modifier le poster

### Contenu

Modifier directement poster.tex pour ajouter les sections,
paragraphes, figures, tableaux et équations.

### Bibliographie

Ajouter les références scientifiques dans poster.bib.

### Couleurs

Modifier la commande suivante dans poster.tex :

```latex
\usecolortheme{gemini}
```

Les thèmes disponibles comprennent notamment :

- gemini
- mit
- labsix
- bristol
- beluga
- dart
- warwick
- umich

### Dimensions

Le format A0 paysage correspond à :

```latex
\usepackage[size=custom,width=118.9,height=84.1,scale=1.0]{beamerposter}
```

Pour un format A0 portrait, inverser les dimensions.

## 7. Collaboration avec Git

Les fichiers sources sont versionnés dans Git.

Les fichiers temporaires et le PDF généré ne sont pas versionnés.
Chaque membre peut compiler localement le poster.

Avant de commencer à travailler :

```bash
git pull
```

Après modification :

```bash
git add poster.tex poster.bib
git commit -m "Update scientific poster"
git push
```

## 8. Crédits

Template Gemini, développé par Anish Athalye sous licence MIT.

https://github.com/anishathalye/gemini

Voir LICENSE.md pour les conditions de réutilisation.
