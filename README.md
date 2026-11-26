# anima-sheet-img

Images d'une fiche de personnage Roll20 personnalisée pour Anima Beyond Fantasy, servies via jsDelivr :
`https://cdn.jsdelivr.net/gh/MrPanda88/anima-sheet-img@main/img/<fichier>`.

- `icon-NN.svg` : icônes SVG du thème « Grimoire ». Dessins originaux, libres d'utilisation (licence CC0).
- `arcana-bg.jpg` : fond de l'arbre Arcana.
- `logo.png`, `border.png` : logo et bordure de la fiche d'origine (dépôt Roll20 `roll20-character-sheets`,
  Anima-Beyond-Fantasy/img), copiés ici pour ne plus en dépendre. `filet.png` (copie de `border.png`) remplace le filet
  de la fiche d'origine, hébergé sur casimages et disparu.
- `img-<empreinte>.<ext>` : fonds et bordures du thème « Livre » et du choix de thème de la fiche (fond Gaia,
  parchemin Prometheum, glyphes de l'Arcana Exxet, cadres et ornements). Le nom est une empreinte du contenu :
  une image modifiée devient un nouveau fichier, les anciennes adresses restent valides.
- `jdr-d100.ttf`, `jdr-d10.ttf` : polices d'icônes des boutons de jet (dé d100, dé d10), un seul glyphe sur « t ».
  Dessins originaux, libres d'utilisation (licence CC0).

Les noms et les fichiers sont produits par l'export de la fiche (`node build.mjs --roll20 --img-base …`, dossier `export/img/`).

## Style de la table Roll20

`stylus/anima-roll20.user.css` : style utilisateur (extension Stylus) qui habille la table Roll20 aux couleurs de la
fiche, sans toucher à la fiche ni aux cartes du chat. Installation et réglages : `stylus/README.md`. Lien d'installation :
`https://cdn.jsdelivr.net/gh/MrPanda88/anima-sheet-img@main/stylus/anima-roll20.user.css`.
