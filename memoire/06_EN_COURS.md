# 06 · Travail en cours (version actuelle et suite)

## Version actuelle : v48 (08/12/2026, PC PERSO JULIEN)
`schema/generes/release/TTK_2026-12-08_v48.xrs` : comme la v47, avec les références de H2 (**RS PRO 763-7937**, f12) et H4 (**Schneider XB4BVB4**, f63) (Julien 08/12 : « c'est ça comme réf normalement » ; relevé du 03/12). Champ 3, référence constructeur, nomenclature (ligne et folio f90-f92). Tous contrôles à 0. v47 dans old/ (non réenregistrée). `decrit()` accepte maintenant `ref=`.
- Implantation : v18 inchangée (page 4 donnait déjà ces références ; seul le nom du .xrs source change).

## Version précédente : v47 (08/12/2026, PC PERSO JULIEN)
`schema/generes/old/TTK_2026-12-08_v47.xrs` : comme la v46, sans le voyant H3 (Julien 03/12). 31 folios, 251 symboles, 702 fils, 93 renvois, 403 numéros, 166 bornes. Tous contrôles à 0 (verifier : 0 erreur, 28 attentions connues ; chevauchements 0). v46 dans old/ (non réenregistrée). Rapport : `docs/RAPPORT_v47_2026-12-08.md`.
- f21 : H3, bornes X21.21 / X21.22 et leurs 4 fils retirés ; les 4 blocs X21 recentrés (1600 plus bas). Plans de bornier, f03 (porte : « -H2 / -H4 »), nomenclature (ligne H3 en moins) suivent.
- `implantation/generateur/saisie.json` : groupe « Voyant H3 » retiré (sinon le contrôle des bornes signale X21.21 / X21.22) ; dossier d'implantation pas régénéré.
- Fils de la boucle Y1-Y2 : rouge 1,5 mm² (Julien 08/12) ; rien au schéma (couleur du type de fil inchangée, règle de 04).
- 08/12 : implantation **v18 indice H** (H3 retiré de R4, page 4 vue de l'intérieur) ; symbole `Moteur_pas-a-pas_bipolaire_generique.xsy` (librairie du PC, 01/12, créé par Julien) copié dans le dépôt (CUSTOM 0 écart).
- H2 / H4 : références mises en v48 (Julien 08/12).

## Version précédente : v46 (30/11/2026, PC PERSO JULIEN)
`schema/generes/old/TTK_2026-11-30_v46.xrs` : comme la v45, sauf B7 (demande S17 du dépôt TTK-AUTOMATISME, décision de Julien du 26/11). Tous contrôles à 0 (verifier : 0 erreur, 28 attentions connues ; chevauchements 0). v45 dans old/ (non réenregistrée par WinRelais).
- B7 (f64) : champ 3 « RS PRO 0350398 » (avant « Type K (réf. à définir) »), caractéristique « Type K » (affichée au f64), référence constructeur RS PRO / 0350398. Raccordement, voie AI0 de K3, câble W8 et bornes X64 inchangés.
- Nomenclature : `B7;64;Thermocouple tête;RS PRO 0350398;Type K;RS PRO;0350398`.
- Suite : relecture de la v46 ; inchangé pour le reste (v45 ci-dessous).
- 08/12 : la v46 n'était plus à jour (faite en v47) : H3 (voyant 24VELEC), ses bornes X21.21 / X21.22 et son fil à retirer (Julien 03/12) ; références de H2 / H4 « À définir » ; légende de la page 4 de l'implantation à corriger (face arrière de la porte, Julien 07/12). Prochaine version (v47) sur GO de Julien. Question ouverte : couleur des fils de la boucle Y1-Y2 (05).

## Version précédente : v45 (26/11/2026, PC PERSO JULIEN)
`schema/generes/old/TTK_2026-11-26_v45.xrs` : comme la v44, QM1 / QM2 en GV2ME10 (réglage 6,3 A). Tous contrôles à 0. v44 dans old/ (non réenregistrée).
Rapport : `docs/RAPPORT_v45_2026-11-26.md` (vérification du GV2ME10 à pleine charge, précision de vitesse).
- Suite : régler QM1 / QM2 à 6,3 A ; relecture de la v45 ; `implantation/generateur/saisie.json` : QM1 / QM2 en « Schneider GV2ME10 » (corrigé le 26/11, accord de Julien ; schéma inchangé) ; implantation à régénérer ; freins (D17), TIA.

## Version précédente : v44 (26/11/2026, PC PERSO JULIEN)
`schema/generes/old/TTK_2026-11-26_v44.xrs` : 31 folios, 254 symboles, 708 fils, 93 renvois, 407 numéros ; tous contrôles à 0. v43 dans old/ (non réenregistrée).
Rapport : `docs/RAPPORT_v44_2026-11-26.md`. Demandes : `memoire/revues/2026-11-26_retours_julien_v43.md`.
- f31 / f32 : sonde TF sur X10:3 / X10:4 (doc SEW, Xavier 26/11) ; plans de bornier suivent.
- f20 : plus de n° sur le brin V/J de W9 / W10.
- Réponse SEW analysée (`docs/RAPPORT_SEW_2026-11-26.md`) ; plaque moteur 1450 tr/min, 4,75 A.
- Suite : Julien lit la référence de QM1 / QM2 (GV2ME10 ou GV2ME14) ; relecture de la v44 ; implantation à régénérer ; freins (D17), TIA.

## Version précédente : v43 (26/11/2026, PC PERSO JULIEN)
`schema/generes/old/TTK_2026-11-26_v43.xrs` : tous contrôles à 0. v42 dans old/ ; v42 retouchée par Julien archivée (`schema/recus/2026-11-26_v42_ouverte_WinRelais.xrs`).
Rapport : `docs/RAPPORT_v43_2026-11-26.md`.
- Retouches de Julien reprises : W1 (f10, textes à droite sans ovale), W9 / W10 (f20, câble 200 plus bas, composition, ellipse, brin 4 sur le V/J, texte « V/J non raccordé »).
- f40 : textes des contacts accrochés à gauche (Julien s'était trompé en v42). Variateur f31 / f32 : OK (Julien).
- Plans de bornier : résumé sous le cadre du repère du bornier. Nomenclature : police 300 (280).
- Brin V/J de W9 / W10 : n° 4 **non voulu** (Julien 26/11) : `vj_num=4` retiré du script (essai : seul changement, 2 brins ; contrôles à 0). Sortira avec la v44, après les autres retours v43.
- Bornes de terre (6 dessinées / 4 achetées) : point abandonné (Julien 26/11) ; plus signalé par la nomenclature.
- 26/11 : réponse écrite de SEW (Xavier) reçue et analysée : `docs/RAPPORT_SEW_2026-11-26.md`. **TF à déplacer sur X10:3 / X10:4** (f31, f32), en attente de l'accord de Julien ; plaque moteur (n_N, I_N) à relever.
- 26/11 (nouveau chat, passation) : mémoire relue, release v43 non réenregistrée ; attente des retours de Julien sur la v43.

## Version précédente : v42 (26/11/2026, PC PERSO JULIEN)
`schema/generes/old/TTK_2026-11-26_v42.xrs` : 31 folios, 254 symboles, 708 fils, 93 renvois, 407 numéros ; tous contrôles à 0 (verifier : 28 attentions connues ; contrôle élargi v42 : corps des symboles, noms de broches, points de connexion). v41 dans old/ (ouverte dans WinRelais, sans retouche : `schema/recus/2026-11-25_v41_ouverte_WinRelais.xrs`).
Rapport : `docs/RAPPORT_v42_2026-11-26.md`. Demandes : `memoire/revues/2026-11-26_retours_julien_v41.md` (faites).

### Fait en v42 (retours de Julien sur la v41, 26/11)
| Folio | Changement |
|---|---|
| 01 | « Affaire » retiré |
| 10 | W1 / 5G4 à droite du câble (`droite=True`) ; repère QS1 décalé |
| 20 | Retour 0 V à 800 sous ENA- ; bornes +BJM à 400 ; cadre +M avec les broches ; numéros entre les cadres ; texte KA2 centré |
| 31, 32 | Variateur élargi (pas de 600, CUSTOM, 3 copies) ; résistance sous -R ; sonde TF et textes à droite |
| 40 | Textes des contacts à droite, accrochés à droite ; « contact miroir » à gauche ; renvois du bas de KA1 800 plus bas ; noms de broches de KA1 masqués (doublon) |
| 64 | Thermocouple retourné (CUSTOM `Thermocouple_bas.xsy`) |
| tous | Numéros centrés sur la longueur du tronçon (`centre_troncon`) ; cadres de lieu avec broches et noms de broches |
| 70-73 | Rayé vert / jaune en bandes de 100 ; câble et n° de fil en gras ; résumé des fonctions sous chaque bornier |
| 80, 92 | Folios et origines des câbles relus sur le dessin (W8, W11, W12, W14 corrigés) |

### Suite
- Julien : relire la v42 dans WinRelais (f31 / f32, f40, f64, plans de bornier).
- `implantation/generateur/saisie.json` : folios et origines de W8, W11, W12, W14 corrigés le 26/11 (accord de Julien) ; v42 régénérée (seul le f80 change). Implantation à régénérer pour en tenir compte.
- Implantation à régénérer ; freins (D17) ; TIA ; SEW (réponses écrites reçues, à reporter).

## Historique
Versions v17 à v41, feuilles de route et bilans du 05/11 au 25/11 : `docs/HISTORIQUE_VERSIONS.md` (déplacé le 26/11, demande de Julien). Chaque version a aussi son rapport `docs/RAPPORT_vNN_*.md`.
- 26/11 (nouveau chat schéma, passation v45) : mémoire relue ; release v45 non réenregistrée ; 2 lignes périmées corrigées (05 : TF X10 ; 10 : fins de ligne CRLF). Attente des retours de Julien sur la v45.
