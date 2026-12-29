# Portfolio et CV

Les sources de mon site perso, [daoud-hechaichi-cv.vercel.app](https://daoud-hechaichi-cv.vercel.app), et de mes CV en LaTeX.

Le site est écrit en HTML, CSS et JavaScript, sans framework. Pour une seule page, je n'en avais pas besoin : ça charge vite et ça se modifie facilement. On y trouve :
- une présentation et mon parcours (CPE Lyon ETI, licence de maths à Lyon 1, prépa PCSI/PSI) ;
- mes projets, avec des filtres par thème ;
- mon expérience, mes compétences et mes coordonnées.

Il est déployé sur Vercel.

## Organisation

```
index.html, style.css, script.js   le site
cv/                                CV en LaTeX (français, anglais, et une version « Canva »)
*.pdf                              rapports liés depuis les cartes projets
```

Le CV en PDF et la fiche du stage, liés depuis le site, ne sont pas dans ce dépôt.

## En local

Pas d'étape de build, il suffit d'ouvrir `index.html` dans un navigateur, ou de lancer un petit serveur :

```bash
python3 -m http.server 8000
```

Pour les CV :

```bash
cd cv && pdflatex cv.tex && pdflatex "cv en.tex"
```

Pour déployer : `vercel --prod`.

Le code est sous licence MIT. Le contenu (CV, photo, rapports) reste à moi.
