# 08 · Dossier d'implantation +A1 (généré)

Créé le 17/11/2026. Version actuelle : **v18, indice H** (08/12, schéma v47, PC PERSO JULIEN), **4 pages** (plaque, borniers R3-R5, boîte +BJM-X1, porte gauche et fond) : H3 retiré de R4, porte vue de l'intérieur (face de traçage). v17 dans `old/`. v13 et avant dans `old/`.

## Demande de Julien (18/11) [D]
- **2 pages seulement** : plan de la plaque, détail des borniers (bornes élargies, groupes par câble / fonction). **26/11 : 3e page gardée** (bornier de la boîte +BJM-X1, Julien) : le dossier fait 3 pages. Générateur gardé, **draw.io abandonné**.
- Travail limité à R3, R4, R5 (R1, R2, variateurs, résistances, alimentations déjà fixés). Ordre de R4 confirmé : QF4 … QF10, XD1 | X13 | S1, S4, H3, H4 | vis | H2.
- Répartition W11 / W12 (Q32) : **validée** (05/11, reconfirmée le 18/11) ; plus de marque « à valider ».
- Freins M1 + M2 : un seul 5G1,5, repère **W4** (Julien 18/11 : ok).
- Push de la v12 : accord de Julien le 18/11.
- 18/11 : **stock plus suivi** (le rapport ne compare plus au stock) ; W14 validé ; câbles +BJM → appareils définis plus tard par Julien. Seul point ouvert : X21.14 à droite de K4.

## Demande de Julien (17/11) [D]
Un seul PDF, dans cet ordre :
1. Garde, sommaire, indice de révision.
2. Charte (règles de dessin du dossier).
3. Implantation : plaque, borniers dessinés comme en vrai (porte / pupitre si utile).
4. Liste des câbles, une ligne par câble : repère | fonction | origine | destination | type | référence | conducteurs × section | blindage | longueur | statut | folio. Puis l'affectation des conducteurs de chaque câble multiconducteur.
5. Synoptique : flèches repérées comme dans la liste.

Méthode : étape 0 → charte → implantation → câbles → synoptique → assemblage → vérification. Rien d'inventé (« ? » ou « à vérifier »), une seule livraison puis attente des retours. Méthode A retenue (SVG → PDF par Edge, rastérisation PNG permise pour le contrôle visuel).

## Contenu de la v12 (2 pages A3)
| Page | Contenu |
|---|---|
| 1 | Plaque 1100 × 1670 au 1:7 + liste des appareils (statut) |
| 2 | Borniers R4, R5 t1, t2-3, t4 (de haut en bas), bornes x 1,2 ; R3 en dessin réduit ; légende |

Points ouverts : dans `release/…_v12_verification.md` (plus de page de garde).

## Contenu de la v11 (10 pages A3 paysage, old/)
| Page | Contenu |
|---|---|
| 1 | Garde, sommaire, révisions, points ouverts |
| 2 | Charte |
| 3 | Plaque 1100 × 1670 au 1:7 + liste des appareils (statut fixe / à poser / déplacé / proposé) |
| 4-6 | Borniers R5 (2 pages), R4 + R3, à l'échelle K = 1,35 |
| 7 | Liste des câbles (17 câbles : W1-W6, W8-W14, PN1-PN4) |
| 8-9 | Affectation des conducteurs |
| 10 | Synoptique |

## Générateur (`implantation/generateur/`)
- `extraire.py` : lit **la** release .xrs (une seule dans `schema/generes/release/`) avec `outils/xrs_tool.py` + `saisie.json` → `donnees.json`.
  - Bornes rendues non passantes (`s["borne"]=False`) avant `build_nets` : chaque côté a sa propre équipotentielle.
  - Numéro de fil = fil le plus proche (même règle que `outils/xrs_numeros.py`, angle lu dans `¤#Numero¤`).
  - Côté extérieur d'une borne = côté où tous les appareils sont terrain (`B\d|M\d|S2|S3|P1|H1`) ou porte (`S1|S4|H2|H3|H4`).
- `generer.py` + `svg.py` : pages SVG en mm, PDF par Edge sans fenêtre (`--headless=new --print-to-pdf`), PNG par `--screenshot` (option `--png <dossier>`).
- Contrôle écrit dans `release/…_vN_verification.md` : textes trop larges (chasse Arial), chevauchements de textes, croisement avec le .xrs (chaque borne dessinée une fois, câbles schéma / liste / synoptique, conducteurs / borniers, compositions), comptage des bornes. **Attendu : 0 / 0 / 0.**
- Python sans module externe (`python -I`, `sys.stdout.reconfigure(encoding="utf-8")` car `-I` ignore PYTHONIOENCODING). Excel lu par `outils/lire_tableau.py` (pas d'openpyxl).

## `saisie.json` (données hors schéma, à la main)
- `document` : indice, version, date, auteur, révisions → à changer à chaque version.
- `plaque`, `goulottes`, `rails` R1-R5 (x, y, l, vis, supports ; géométrie de la v10 indice K moins le décalage (200, 160)).
- `appareils` (rep, rail, x, y, w, h, état, famille), `hors_plaque`.
- `borniers` : un par tronçon, `x0` + groupes. Options d'un groupe : `sans_butee` (suit le précédent avec son seul embout), `apres_vis` (commence après une vis).
- `types_bornes` : achetées PT 2,5 = 70, PT 4 = 15, terre = 4 ; largeurs 5,2 / 6,2 / 5,2 mm ; liste des PT 4 et des terres.
- `cables` (17), `conducteurs` (affectation par câble), `notes_conducteurs`, `boite` (+M-X1), `apres_boite`, `stock_libre`, `couleurs_cables`.

## Règles du moteur de bornier [C v10 / D Julien]
- Butée 10 mm de chaque côté de chaque groupe ; 2 groupes voisins partagent une butée. Embout 2,2 mm.
- Zones des vis et supports à 45° : 20 mm, laissées libres.
- R5 t1 x0 162,5 (W11, W12) ; R5 t2-t3 x0 512,5 (W14 B2, W8 X63, W3, W6, W9, W10) ; R5 t4 x0 788,1 (W4, W2, W5, W1) ; R4 x0 497,5 (X13, porte, H2 230 V après la vis 702,5).
- v12 : largeurs PT 2,5 5,2 / PT 4 6,2 / PTFIX 2X4 6,0 / terre 5,2 mm. R5 t1 = 152,5 à 469 (support 477,5). W10 + X20.25 sauté après le support 702,5 (722,5 à 761). t4 à partir de 778.

## Décisions prises pour la v11 (17/11)
- PC = PRO JULIEN [D]. Thermocouple : bornes X63.11 / X63.12 gardées même inutilisées [D].
- W9 / W10 = LIYCY-JZ 5G1,5 [D]. Sourcing = 1 armoire [D]. Boîte machine = +M-X1 [D]. Blindage d'un seul côté (armoire) [D].
- XR1 597,5 et XR2 669,5 sur R2 [C Julien 13/11]. X21.14 à droite de K4 sur R3 (737,5) [H]. W14 = câble M12 de B2 [D 18/11].

## Points ouverts (à trancher par Julien)
1. **4 bornes PT 2,5 manquantes** (74 pour 70). a) éclairage + ventilation en direct (libère les 4 X13) ; b) H3 / H4 en direct (casse la règle « tout par bornes ou rien »).
2. X21.14 à droite de K4 : à valider.
3. W14 : repère et référence (RS 285-9453 SICK 20 m) à valider.
4. Câbles boîte +M-X1 → appareils (freins BE5, B1, B3-B6, H1) : non définis.
5. Au schéma (script, pas l'implantation) : W9 / W10 décrits « 4 cond. » → 5G1,5 ; W11 / W12 / W14 / PN1-PN4 absents du tableau f80.
6. Sourcing : 236-3959 et 708-1687 notés non commandés (K = 0) ; PN4 20 m bleu.

## Renommage (17/11)
- La boîte +M-X1 s'appelle maintenant **+BJM** (boîte de jonction machine), bornier +BJM-X1 : `saisie.json` (`boite`, `apres_boite`) à mettre à jour à la prochaine version.

## Changé dans saisie.json le 18/11 (schéma v32)
- Types de bornes : freins X31.31-32 / X32.31-32 en PT 4, X13 en PT 2,5, nouvelle liste « PTFIX 2X4 » (W11 / W12). Le générateur ne connaît pas encore ce type : largeur **6 mm** (Julien 18/11), 2 trous ; couleur à choisir. À faire avant la v12.

- 18/11 (v33) : `cables` W4 / W12 : destination « +BJM » ; `apres_boite` B3-B6 en NF 11-12. `boite` et les autres textes « +M-X1 » restent à renommer avec le générateur.

- 18/11 (v34) : `types_bornes.terre` + X20.15, X20.25 (V/J de W9 / W10) ; origine de W9 / W10 jusqu'à X20.15 / X20.25. Implantation à régénérer (2 bornes de terre de plus sur R5).

- 18/11 (v12) : `document` v12 / B ; `types_bornes` : PTFIX 2X4 (46 en stock, 6 mm) ; X20.15 / X20.25 dans les groupes W9 / W10 et V/J de leurs conducteurs ; `boite` = +BJM (plus aucun « +M-X1 ») ; XR2 « fixe ».

- 20/11 (v35) : QF10 « Schneider A9P71602 » (2 A) dans `saisie.json`.
- 20/11 (v13) : `document` v13 / C ; désignations QF10 « … 2 A » et XD1 « … limitée à 2 A par QF10 » (schéma v36). Bornes et câbles du .xrs v36 identiques à la v34 (comparaison de `donnees.json`).

## Faire une nouvelle version
1. `git pull` ; passer l'ancien PDF + son `_verification.md` dans `implantation/old/` (`git mv`).
2. `saisie.json` : `version`, `indice` (lettre suivante), `date`, ligne dans `revisions`.
3. `cd implantation/generateur` ; `python -I extraire.py` ; `python -I generer.py --png <scratchpad>`.
4. Contrôle 0 / 0 / 0 dans le `_verification.md` ; regarder les PNG.
5. `implantation/JOURNAL.md`, `docs/DECISIONS.md`, `docs/JOURNAL_ECHANGES.md`, ce fichier ; commit préfixé `[PERSO JULIEN]` (préfixe unique depuis le 25/11) ; **push seulement avec l'accord de Julien**.
6. PC Rimane : lancer `generer.py` hors bac à sable de l'assistant (Edge sort sinon sans PDF) ; contrôle visuel dans `build/dossier.html`.

- 23/11 (schéma v37) : `saisie.json` : bornes X41.21-24 / 31-34 / 41-44 renommées X43.11-14 / 21-24 / 31-34 (types et conducteurs) ; destinations des câbles W2, W3, W5, W6, W8, W9, W10, W11, W14 = « +BJM, puis … ». `extraire.py` lit la v37 (168 bornes dont 69 de la boîte +BJM, 31 câbles) ; dossier d'implantation **pas régénéré** (la boîte n'est pas dans l'armoire : à traiter au check global de Julien).
- 24/11 (schéma v38) : `saisie.json` : bornes X60.xx -> X61.xx, X62.xx -> X63.xx, X63.xx -> X64.xx (68 repères, choix a de Julien) ; `extraire.py` lit la v38 (168 bornes, 31 câbles) ; dossier d'implantation **pas régénéré**.
- 26/11 (schéma v42, accord de Julien) : `saisie.json` : câbles W8 (folio 64), W11 (origine X41.1x, X42.1x, X43.1x, X50.1x, X61.1x, X61.2x ; folios 41, 42, 43, 50, 61), W12 (X43.2x, X61.3x, X63.1x ; 43, 61, 63), W14 (folio 43). Depuis la v42, le schéma relit folios et origines des câbles sur le dessin (`cables_schema`) et signale tout écart avec `saisie.json`. Dossier d'implantation pas encore régénéré.
- 26/11 (schéma v45, accord de Julien) : `saisie.json` : QM1 / QM2 « Schneider GV2ME10 » (au lieu de GV2ME14 ; mêmes dimensions 45 x 89 mm). Dossier d'implantation pas encore régénéré.
- 26/11 : prompt du nouveau chat d'implantation : `docs/PROMPT_IMPLANTATION_2026-11-26.md` (v14 indice D à faire sur le schéma v45).
- 26/11 (nouveau chat, état des lieux pour la v14) : v45 comparée à la v36 : **99 bornes d'armoire identiques** (noms à jour dans `saisie.json`), mêmes types et largeurs : R3, R4, R5 inchangés, tout tient. Nouveau : bornier +BJM-X1 (69 bornes, hors armoire) ; le côté extérieur des bornes R5 est maintenant X1.n (sans adaptation, `extraire.py` le range côté armoire et `generer.py` signalerait 69 bornes X1 « posées 0 fois ») ; n° de fil des f43 / f61 / f63 / f64 en +100 ; TF sur X10:3 / X10:4. Questions à Julien : affichage du côté extérieur, boîte sur les 2 pages, X21.14.
- 26/11 (réponses de Julien) : bas des bornes R5 = **« +BJM X1.n »** seulement [D] ; bornier **+BJM-X1 ajouté** au dossier (« NON RAJOUTE », lecture à confirmer) ; X21.14 : explication demandée par Julien, validation attendue.
- 26/11 (**v14 indice D**, GO de Julien) : bas des bornes R5 « +BJM X1.n » [D] ; bornier +BJM-X1 ajouté en **page 3** (page 2 pleine) [D « rajoute », 3e page à confirmer] ; X21.14 à droite de K4 **validé** [D] ; bornes de la boîte en largeur PT 2,5 5,2 mm, type à choisir [D / ?]. `saisie.json` : `boite.bornier` (largeur, terre X1.4 / X1.8 / X1.69, 2 rangées par câble). Contrôle 0 / 0 / 0. Seul point ouvert : type de borne de la boîte.
- 26/11 : **3e page gardée** (Julien). Reste ouvert : type de borne de la boîte +BJM-X1.
- 26/11 (**v15 indice E**) : types de borne de la boîte +BJM-X1 [D Julien] : **PT 2,5** ; **PT 4** pour les moteurs M1 / M2 (X1.1-3, X1.5-7) et les freins (X1.9-12) ; **terre en PT 4** (X1.4, X1.8, X1.69 ; largeur prise à 6,2 mm [H, à vérifier]). Boîte : 56 PT 2,5, 10 PT 4, 3 terre. Contrôle 0 / 0 / 0. v14 dans `old/`.
- 26/11 : Julien confirme : pas-à-pas W9 / W10 en PT 2,5 dans la boîte ; borne de terre PT 4 = 6,2 mm. Plus de point ouvert sur l'implantation. Le PDF v15 garde la mention « à vérifier » (page 3) : elle disparaîtra à la prochaine version (générateur déjà corrigé).
- 26/11 (**v16 indice F**, demande de Julien) : régénérée sans « à vérifier » (terre PT 4 6,2 mm et W9 / W10 en PT 2,5 confirmés). Bornes inchangées. Contrôle 0 / 0 / 0, aucun point ouvert. v15 dans `old/`.
- 03/12 (**v17 indice G**, « Oui, intègre » de Julien) : page 4 porte gauche (S1, S4, H2, H4 ; H3 supprimé) et fond (14 presse-étoupes sur la plaque arrière, sous leurs groupes R5). Données `facade` / `fond` de `saisie.json`, relevé approximatif de Julien. Contrôle 0 / 0 / 0.
- 08/12 (**v18 indice H**, demande de Julien) : schéma v47 (bornes du voyant H3 retirées de R4 ; armoire 34 PT 2,5) ; page 4 : porte vue de l'intérieur (face arrière, face de traçage, Julien 07/12), titre et note corrigés. Contrôle 0 / 0 / 0.
- [?] H2 / H4 : la page 4 donne RS 763-7937 et Schneider XB4BVB4 (relevé du 03/12) ; Julien (08/12) : références « pas encore définies ». Schéma laissé « À définir ».
