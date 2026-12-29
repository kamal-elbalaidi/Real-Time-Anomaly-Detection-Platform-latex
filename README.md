# Rapport LaTeX — Real-Time Anomaly Detection Platform

Rapport technique simple et évolutif, rédigé en français, pour le projet
DataOps/MLOps de Kamal El Balaidi et Rida Aouini.

## Structure

```text
.
├── main.tex
├── config.tex
├── pages/
├── build/
└── README.md
```

## Compilation

Depuis la racine du dépôt :

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error \
  -outdir=build main.tex
```

Le PDF est généré dans `build/main.pdf`. Les fichiers temporaires de
compilation et le PDF ne sont pas suivis par Git.

Le rapport décrit volontairement l'état actuel du projet. Les statuts, les
résultats et les futures captures peuvent être mis à jour dans `pages/`.
