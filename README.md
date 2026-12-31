# Rapport LaTeX — Real-Time Anomaly Detection Platform

Rapport technique évolutif, rédigé en français simple, pour le projet de détection d'anomalies de qualité de l'air.

Le dépôt conserve une organisation volontairement simple : un fichier principal, une configuration commune et un fichier par chapitre. Les schémas sont réalisés avec TikZ pour rester modifiables directement dans LaTeX.

## Structure

```text
.
├── main.tex
├── config.tex
├── pages/
│   ├── cover.tex
│   ├── introduction.tex
│   ├── architecture.tex
│   ├── implementation.tex
│   ├── ml.tex
│   ├── management.tex
│   ├── conclusion.tex
│   └── references.tex
├── images/
└── build/
```

## Compilation

Depuis la racine du dépôt :

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error \
  -outdir=build main.tex
```

Le PDF est généré dans `build/main.pdf`. Les fichiers temporaires de compilation et le PDF ne sont pas suivis par Git.

## Liens du projet

- Application : https://github.com/kamal-elbalaidi/Real-Time-Anomaly-Detection-Platform
- Rapport LaTeX : https://github.com/kamal-elbalaidi/Real-Time-Anomaly-Detection-Platform-latex
- Jira : https://kamalelbalaidi.atlassian.net/jira/software/projects/KAN/list?jql=project%20%3D%20KAN%20ORDER%20BY%20cf%5B10019%5D%20ASC

Le rapport décrit les fonctionnalités présentes dans le dépôt et l'état des tâches Jira. Les résultats chiffrés ne sont ajoutés que lorsqu'ils sont réellement mesurés.
