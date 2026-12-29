# Mini-boutique React

La mini-boutique refaite avec React et TypeScript.

    npm install
    npm run dev

## Comparaison des deux ateliers

1. Dans l'atelier 1, j'appelais souvent afficherPanier() et afficherCatalogue() après les changements. Dans l'atelier 2, jamais : React réaffiche quand l'état change.
2. types.ts, catalogue.ts, outils.ts et panier.ts sont identiques, car ils contiennent des données et des calculs, sans toucher à la page.
3. Avantage : je ne risque plus d'oublier de réafficher. Difficulté : faire passer les fonctions d'un composant à l'autre avec les props.