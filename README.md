# PhySH Visualizations

Interactive 3D graph visualizations of the APS [Physics Subject Headings (PhySH)](https://physh.org/) taxonomy and ontology.

**Live:** [vercel-taxonomy-ontology-dashboard.vercel.app](https://vercel-taxonomy-ontology-dashboard.vercel.app)

## Visualizations

### Taxonomy Network Graph

3D force-directed graph of PhySH concepts showing the hierarchical parent-child taxonomy. Search by facet and discipline, and view related papers.

### Ontology Relationship Graph

Cross-facet ontology of physics concepts showing co-occurrence-based relationships: **STUDIES** (Research Area → Physical System), **EXHIBITS** (Physical System → Property), **MEASURES** (Technique → Property), and **PROBES** (Technique → Physical System). Filterable by facet, discipline, relation type, and minimum co-occurrence support.

## Project Structure

```
├── index.html                              # Landing page
├── vercel.json                             # Vercel deployment config
├── serve.json                              # Local dev server config
├── 0121_taxonomy_visualization/
│   ├── index.html                          # Taxonomy tree view
│   ├── assets/css/style.css
│   ├── assets/js/app.js
│   ├── data/                               # concepts.js, papers.js, stats.js
│   └── graph/
│       ├── index.html                      # 3D taxonomy graph
│       └── app.js
└── 0211_physh_ontology_with_viz/v3/
    ├── index.html                          # 3D ontology graph
    ├── app.js
    ├── style.css
    └── data/                               # nodes.js, edges.js, stats.js
```

## Run Locally

```bash
npx serve .
```

Then open [http://localhost:3000](http://localhost:3000).

## Deploy

Deployed on [Vercel](https://vercel.com) as a static site. Pushes to `main` auto-deploy.

```bash
vercel --prod
```

## Tech Stack

- [3d-force-graph](https://github.com/vasturiano/3d-force-graph) (Three.js) for 3D graph rendering
- Vanilla HTML/CSS/JS, no build step
- Data pre-baked into `.js` files as global variables
