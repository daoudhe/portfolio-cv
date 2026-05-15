# Portfolio personnel — Daoud Hechaïchi

Site portfolio interactif construit en HTML / CSS / JavaScript pur (sans framework), déployé sur Vercel : **[daoud-hechaichi-cv.vercel.app](https://daoud-hechaichi-cv.vercel.app)**.

Le repo contient aussi les sources LaTeX des trois versions du CV (FR sobre, EN sobre, FR "Canva style").

## Aperçu

![Hero du site](IMG_0955.jpeg)

Sections :
- **Hero** — accroche avec tags techniques (signal, ML, maths, électronique, automatique) et waves animées
- **À propos** — bio + stat cards (projets, langues, certifs, précision voyelles)
- **Formation** — timeline (CPE Lyon ETI, L3 Maths Lyon 1, CPGE PCSI/PSI)
- **Projets** — 7 cartes avec filtres (ML / Web / Sciences) et visualisations SVG intégrées
- **Expérience** — Stage AMAH/Legrand (à venir), Acadomia, CGR Cinémas
- **Compétences** — barres + tags pour langages, libs Python, outils, langues
- **Certifications** — DIF FFTDA, DAC, PSC1
- **Contact** — email, LinkedIn, location

## Tech stack

| Couche | Choix |
|---|---|
| Markup | HTML5 sémantique |
| Style | CSS3 (variables, grid, flexbox, animations) |
| Logique | JavaScript vanilla (filtres, scroll, loader, cursor effects) |
| Icônes | Font Awesome 6 |
| Polices | Inter + JetBrains Mono (Google Fonts) |
| Déploiement | Vercel |

**Volontairement zéro framework** (pas de React, Vue, Next) — pour rester léger, instantané au chargement et facile à maintenir.

## Structure du repo

```
portfolio-cv/
├── index.html               # Page principale (700+ lignes)
├── style.css                # ~1500 lignes de CSS
├── script.js                # Logique interactive
├── IMG_0955.jpeg            # Photo profil
├── descente_gradient_rapport.pdf
├── rapport_moindres_carres.pdf
└── cv/
    ├── cv.tex / cv.pdf              # CV FR sobre (1 page)
    ├── cv en.tex / cv en.pdf        # CV EN sobre (1 page)
    └── cv_canva.tex / cv_canva.pdf  # CV FR style Canva (sidebar coloree)
```

## Comment lancer en local

Pas de build step — c'est du HTML/CSS/JS pur :

```bash
# Option 1 : ouvrir directement dans le navigateur
open index.html

# Option 2 : serveur local (utile pour CORS si tu ajoutes des fetch)
python3 -m http.server 8000
# puis http://localhost:8000
```

## Comment compiler les CV

```bash
cd cv
pdflatex cv.tex
pdflatex "cv en.tex"
pdflatex cv_canva.tex
```

## Déploiement Vercel

```bash
npm install -g vercel
vercel login
vercel --prod
```

## Notes

- Le numéro de téléphone a été retiré des sources publiées sur GitHub. Le site déployé peut conserver d'autres infos de contact selon la version live.
- Les rapports PDF (`descente_gradient_rapport.pdf`, `rapport_moindres_carres.pdf`) sont liés depuis les cartes projets du site.

## Auteur

**Daoud Hechaïchi** — Élève-ingénieur ETI, CPE Lyon
[LinkedIn](https://linkedin.com/in/daoud-he) · [Site déployé](https://daoud-hechaichi-cv.vercel.app)

## License

MIT (code) — Le contenu (CV, photo, rapports) reste la propriété de l'auteur.
