# L'application « Soutien » — le soutien scolaire

Petite application installable (un grand S violet sur l'écran du téléphone), ouverte par QR code, sans compte. Elle
s'adresse aux élèves. L'enseignant y dépose des animations pour revoir pas à pas : **exactement le même principe que
l'application « Maths »** (projet `Geometrie_F`, dont elle reprend le moteur).

- En ligne : https://fivazv.github.io/soutien/ (GitHub Pages, dépôt public `FivazV/soutien`, dossier `docs/`).
- Projet **à part** de « Maths » (Geometrie_F), de Déclic et de l'application « C » (coaching) : autre dépôt, autre fenêtre.

## Règles

- Tout en **français**, y compris les phrases entre deux actions. L'enseignant n'est pas développeur : expliquer simplement.
- Le dépôt est **public** : aucun nom d'élève, aucune production d'élève, aucune donnée de classe, aucun secret.
- Les animations sont les fichiers de l'enseignant : **jamais modifiées à la source**. Le script en fait une copie adaptée.
- Le nom d'un fichier publié (`fichier`) ne change plus une fois en ligne : des téléphones l'ont en mémoire.
- Aucun appel vers l'extérieur depuis le téléphone des élèves (les polices sont copiées dans le site, dossier `polices/`).
- L'adresse …/soutien/ ne change plus : renommer le dépôt casserait le QR code et l'application installée.

Préférences de l'enseignant, reprises de « Maths » : le visuel plutôt que le texte ; les divisions en vraie fraction
(barre horizontale), jamais « / 2 » ; chaque calcul en 5 éléments (ce que je cherche, formule, calcul, réponse, unité) ;
les nouvelles animations d'abord déposées sur son disque pour validation, puis publiées.

## Ajouter une animation

1. Une ligne dans la liste `animations` de sa rubrique, dans `construire.mjs` (le modèle d'une tuile y est écrit en
   commentaire). Changer `VERSION`.
2. Construire — l'outil d'images vient du projet Déclic :
   `SHARP="C:/Users/Enseignant/Documents/Claude_Projets/Declic_Back_Office/declic-app/node_modules/sharp" node construire.mjs`
3. Vérifier dans Chrome, à la largeur d'un téléphone, avec et sans connexion :
   `PLAYWRIGHT="C:/Users/Enseignant/Documents/Claude_Projets/Declic_Back_Office/declic-app/node_modules/@playwright/test" CHROMIUM_PATH="C:/Program Files/Google/Chrome/Application/chrome.exe" node verifier.mjs`
   puis regarder une ou deux images dans `captures/`.
4. `git add` des chemins précis, commit, `git pull --rebase`, push. Une à deux minutes plus tard, vérifier que la page
   répond en ligne.

Les sources lues sont recopiées dans `sources/` : la construction marche même quand le disque externe est débranché.

## État au 10.12.2026

Créée le 10.12 : l'accueil est en ligne, sans tuile encore (« Les premières animations arrivent bientôt »).
Couleurs disponibles pour les tuiles (`COULEURS`) : violet, orange, bleu, vert.
Les animations de l'enseignant iront dans `E:/Ecole/Soutien/` (dossier créé le 11.12, vide).
Le QR code et la feuille à projeter sont dans `qr/` (hors du dépôt), refaits par `qr.mjs` (la bibliothèque `qrcode`
s'installe au besoin dans un dossier temporaire : `npm install qrcode`).
