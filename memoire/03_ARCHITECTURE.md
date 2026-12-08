# 03 · Architecture électrique (état v12, 02/11)

Numéros de folio : ceux **affichés depuis la v12** (dizaines, 02/11). Repères de bornes : règle X + folio + n° (04_REGLES_DESSIN.md) ; les anciens repères X11, X36.1, X31 à X33, X70.n, X71.n, X14 cités ici sont devenus X10.1x, X12.11, X21.11 à X21.13, X41 / X42 / X50 / X60 / X63, XD1. Correspondance avec les anciens numéros (encore utilisés dans le script) : `04_REGLES_DESSIN.md`, « Ordre des folios ».

## Puissance
- W1 → X11 → QS1 → QF1 (f10). Les sorties de QF1 partent en **renvois directs** vers le bus 400 V (f11). Le répartiteur X12 et la barrette de terre X13 existent dans l'armoire mais **ne sont plus dessinés** [D 29/10].
- **Bus** en haut des folios, enchaîné par renvois : f10 (QF1) → f11 (L1 L2 L3, **sans N** depuis le 02/11 : rien ne s'y pique) → f12 (L1 L2 L3 N ; le N vient directement de QF1 au f10) → f13 (L3 et N seulement).
- **f11 (400 V)** : piquages QM1 / QM2 (L1 L2 L3) → KM1 / KM2 → U1 / U2 ; QF2 (L1 L2) / QF3 (L1 L3) → KF1 / KF2 → freins (alimentés côté CA, indépendamment du variateur).
- **f12 (230 V alimentations, anciens f13 + f30 internes)** : QF4 (L1+N) → T1, QF5 (L1+N) → T2 ; QF6 (L2+N) → T3 48 V (4 départs vers f20) ; voyant H2 (L3+N). Sorties 24VELEC, 24VSEC, 0 V commun → renvois vers f21 ; liaison PELV X12.11.
- **f13 (230 V services)** : QF8 → EL1 / EL2 (l'une sous l'autre) ; QF7 → EV1 / EV2 (l'un sous l'autre, N contourne à gauche, L à droite : 0 croisement) ; QF9 → QF10 → X14 dans l'axe.
- Phases : 24 V = L1, 48 V = L2, 230 V auxiliaires et voyant = L3 (visible par les piquages du bus et les numéros de fil).
- **Terre (règle C partout, 29/10)** : chaque appareil a un fil PE court + renvoi vers la terre de l'arrivée (f10). Au f10, le PE de X11 descend dans le faisceau puis se divise en un départ par appareil (T1, T2, X36.1, X14, T3, U1 X1, U2 X1, P1 FE, K1 FE). Moteur : PE → X2 PE du variateur (f31 / f32), sans renvoi.
- Parafoudre **supprimé** [D 28/10].
- Moteurs, freins et TF **via un bornier** [D 28/10, redemandé le 02/11] : fait en v11 aux f31 / f32 (8 bornes par moteur : PE, U, V, W, 1b, 2b, 2, 3) et au f20 (4 bornes par moteur pas-à-pas), repérées X31.1x à X31.3x, X32.1x à X32.3x, X20.1x / X20.2x (règle du 02/11). Thermocouple B7 : 2 bornes X63.11 / X63.12, type à définir (pas encore acheté). Symbole moteur SEW modifié par Julien le 02/11 (moteur + sonde TF + frein BE5 dans un cadre, broches PE U1 V1 W1 1b 2b 2 3), noms de broches masqués (v13). Câbles : moteur 4G2,5 blindé, sonde TF **2x0,75 blindé** [D 02/11], freins M1 + M2 dans **un seul 5G1,5** par une boîte de dérivation côté machine [D 05/11]. Pas-à-pas : **un câble blindé par moteur** du bornier au moteur (W9 / W10, 4 conducteurs, section à définir) [D 02/11].

## 24 V : deux alimentations, 0 V commun
| 24VELEC (T2, bloc X21.11, ancien X31) | 24VSEC (T1, bloc X21.13, ancien X33) |
|---|---|
| CPU K1 : L+ et sorties 3L+ (PUL / DIR / ENA des drivers) | KA1 13-14 → KF1, KF2 ; puis Manu-D → KA2 (48 V) |
| K2, K3 : L+ | KA1 23-24 → Auto-A → KM1, KM2 |
| Switch K4 | KA1 33-34 → Auto-B → STO de U1 / U2 |
| IHM P1 (X71.21) | K2 : sorties 3L+ → colonne H1, voyant H4 (Q8.3 en réserve) |
| KA1 : alimentation A1 | |
| U1 / U2 : X5 (24 V de sauvegarde) | |
| (voyant H3 supprimé en v47, Julien 03/12) | |

- **Répartition validée par Julien le 29/10** (« ok pour le tableau actuel »).
- **Noms (29/10, v7)** : **24VSEC** = T1 (bornier X33, alimente les contacts de KA1) ; **24VELEC** = T2 (bornier X31, électronique). Anciens noms : +24 V COMMANDE / +24 V ELEC.
- **Après un AU, les deux 24 V restent distribués.** L'AU ouvre les contacts de KA1 : bobines KM1, KM2, KA2, KF1, KF2 et STO perdent leur 24 V. Automate, IHM, switch, colonne et voyants restent alimentés (affichage du défaut). Seuls QS1 / QF1 / QF4 / QF5 coupent T1 / T2.
- 0 V commun (bloc X21.12, ancien X32) [D 28/10] ; les deux +24 V ne sont **jamais** mis en parallèle. Liaison PELV unique 0 V – PE par la borne sectionnable X12.11 (ancien X36.1, f12).
- **Pourquoi le 0 V commun est obligatoire ici** (question de Julien 20/11, confirmé) : plusieurs circuits mélangent les deux 24 V et ont besoin de la même référence : STO (signal 24VSEC par KA1 33-34, U1 / U2 alimentés en 24VELEC par X5, retour X6.2 au 0 V) ; SM 1223 (alimentation L+ en 24VELEC, sorties 3L+ en 24VSEC, référence M) ; bobines KM / KF / KA2 (24VSEC par les contacts de KA1 alimenté en 24VELEC). Avec deux 0 V séparés, ces signaux n'auraient plus de référence et ne marcheraient pas ; il faudrait aussi deux liaisons PELV. Les sorties des alimentations RS 284-0491 sont isolées (flottantes) : relier leurs -V est la pratique normale, sans effet sur leur régulation. Une alim coupée ne réalimente rien par le 0 V. Au câblage : un fil -V par alimentation jusqu'à X21.12 (bleu).
- **Barres 24VELEC et 0 V en haut** des folios de commande (f21, f30, f40 à f42, f50, f60 à f63), enchaînées par renvois dans l'ordre des pages ; X31 et X32 (f21) s'y piquent [D 29/10]. Les appareils dont le 0 V est en bas (bobines f12, voyants et colonne f61) rejoignent la barre par un collecteur remonté à gauche.

## 48 V (f20)
- **T3 au f12 sous QF6** [D 02/11], ses 4 bornes de sortie utilisées : 2 x +48 V, 2 x 0 V 48, un + et un - par driver, **sans bornier** (X34 / X35 supprimés) [D 02/11]. Au f20 : 4 arrivées ; chaque +48 V passe par **un pôle de KA2** (1-2 → U3, 3-4 → U4) [D 02/11] ; 0 V 48 en direct. Un seul croisement (0 V 48 de U3). 
- **KA2** (ex KM3, renommé le 29/10) : contacteur LC1D09BD utilisé en contacteur auxiliaire, pas un contacteur moteur.
- Bobine KA2 alimentée **uniquement en Manu** (Manu-D), depuis KA1 13-14 : le 48 V est coupé par l'AU et absent en Auto.

## Sécurité (f40 relais, f41 entrées, f42 sorties), fiche de Julien du 27/10
- **KA1** XPSUAF13AP, cat. 0, PL d visé. Boucle de retour Y1-Y2 : NF miroir de KM1, KM2, KF1, KF2, KA2, puis S4.
- **Entrées (f41)**
  - Voie 1 : S11 → S1 NF1 → X71.1 → S2 NF1 → X71.2 → [X70.1 → B1 → X70.2] // [X71.13 → Manu-A → X71.14] → S12.
  - Voie 2 : idem NF2, [X70.5 → B2 (1 NO) → X70.6] // [X71.15 → Manu-B → X71.16] → S22.
  - Un contact Manu par voie, jamais commun.
- **AU armoire S1 sur la porte** [D 02/11] : raccordé **par des bornes en bas de l'armoire**, jamais en fil direct (X41.51 / X41.52 voie 1, X41.53 / X41.54 voie 2 au f41 ; X60.41 / X60.42 contact NO vers I0.1 au f60). Contacts de chaque AU : 2 NF (voies 1 et 2) + 1 NO (automate) ; matériel XB5AS8442 + ZBE102 + ZBE101 à confirmer par Julien (Q25).
- **Réarmement S4 au f40** [D 02/11], au bout de la boucle Y1-Y2 (contacts miroir puis S4), retour vers Y2 au-dessus de Y1 (un croisement). **Z1 → I1.5** (diagnostic, non sécuritaire) [D 02/11].
- **Fusible FA1 (R-33)** [D 03/11, dessiné en v16] : 24VSEC (renvoi de X21.13) → FA1 gG 4 A → départ commun des contacts 13 / 23 / 33 de KA1 (f40). Le 24VSEC arrive par le bas et remonte par FA1 (pas de symbole de fusible horizontal dans la librairie).
- **B2 du KA1 au 0 V commun** (règle R-02 de la base XPSUAF13AP, fait en v13). Réglage FUNCTION 1, START 3 (validé au banc le 02/11), écrit au f40. Base de connaissances du relais : `docs/references/XPSUAF13AP_base_connaissances_cablage.md` (règles R-xx à respecter).
- **Sorties (f42)** : 13-14 freins + 48 V (Manu-D) ; 23-24 Auto-A → KM1 / KM2 (pas d'ordre automate, option A) ; 33-34 Auto-B → STO des 2 MCX91A en chaîne (validé SEW, v23).
- **L'automate ne commande rien en sécurité** : il reçoit seulement des états (AU, capots, mode, retours contacteurs, diagnostic KA1).

| Contact S3 | Bornes | Position | Rôle | X71 |
|---|---|---|---|---|
| Auto-A | 13-14 | Auto | KM1 / KM2 | 7-8 |
| Auto-B | 23-24 | Auto | STO | 9-10 |
| Auto-C | 33-34 | Auto | automate I0.4 | 11-12 |
| Auto-D | 43-44 | Auto | réserve | — |
| Manu-A | 53-54 | Manu | shunt capot voie 1 | 13-14 |
| Manu-B | 63-64 | Manu | shunt capot voie 2 | 15-16 |
| Manu-C | 73-74 | Manu | automate I0.5 | 17-18 |
| Manu-D | 83-84 | Manu | bobine KA2 | 19-20 |

| Sélecteur | Capot | AU | Freins | 48 V | KM1 / KM2 | STO |
|---|---|---|---|---|---|---|
| Auto | fermé | OK | alimentés | coupé | fermés | libéré |
| Auto | ouvert | OK | coupés | coupé | coupés | actif |
| Manu | ouvert ou fermé | OK | alimentés | alimenté | coupés | actif |
| tous | tous | enfoncé | coupés | coupé | coupés | actif |

Transitions (ancien f43, supprimé le 29/10) :

| Passage | Effet |
|---|---|
| Auto → Manu, capot fermé | KM1 / KM2 et STO retombent, shunts ajoutés, 48 V alimenté, pas de réarmement |
| Auto → Manu, en rotation | idem, moteurs en roue libre freins desserrés (≈ 10 s à mesurer) : risque résiduel |
| Auto → Manu, capot ouvert | relais déjà retombé : réarmement S4 après passage en Manu |
| Manu → Auto, capot fermé | 48 V coupé, STO libéré, KM1 / KM2 fermés ; rien ne démarre sans ordre de marche IHM |
| Manu → Auto, capot ouvert | shunts ouverts : le relais retombe ; fermer le capot puis réarmer |

Programme : défaut sélecteur si I0.4 = I0.5 en régime établi (0/0 ou 1/1), filtrage de quelques centaines de ms à la commutation. Procédure normale (bloc 3 du 18/11, dépôt automatisme ; remplace la « demande Manu sur l'IHM » du 27/10) : arrêt depuis l'IHM, puis rotation du sélecteur ; pas de demande de passage en Manu sur l'IHM (rappel sur l'écran Production).

Risques résiduels : sélecteur sans clé (capot shunté en Manu, choix du client) ; roue libre si le sélecteur tourne pendant la rotation (≈ 10 s, à mesurer) ; un seul contact Manu-D pour le 48 V (PL c accepté).

## Automate (f60 à f63) : liste d'E/S du 06/10, **gelée, non validée**
- **f60 à f62 figés** jusqu'à validation de la liste par Julien. f63 complet (validé le 23/10).
- Entrées CPU : I0.0 AU pupitre, I0.1 AU armoire, I0.2 / I0.3 capots B1 / B2 (1 = ouvert), I0.4 Auto, I0.5 Manu, I0.6 / I0.7 / I1.0 / I1.1 fins de course, I1.2 / I1.3 retours KM1 / KM2, I1.4 retour KA2, I1.5 diagnostic KA1.
- Sorties CPU [D 30/10] : **PUL des 2 drivers en 100 kHz obligatoire** : Q0.0 PUL U3, Q0.2 PUL U4. Q0.1 DIR U3, Q0.3 DIR U4, Q0.4 ENA U3, Q0.5 ENA U4. Q0.6, Q0.7, Q1.0, Q1.1 réserve. Source : fiche Siemens 6ES7214-1AH50-0XB0 : Qa.0-Qa.3 100 kHz max, Qa.4-Qb.1 20 kHz max.
- SM 1223 : Q8.0-Q8.2 colonne, Q8.3 réserve (S4 non lumineux depuis la v16), Q8.4 voyant H4 ; entrées en réserve ; alarme switch non câblée.
- Proposition détaillée (non validée) : `PROPOSITION_ES_AUTOMATE.csv` (ancien dossier local).

## PROFINET (f30) et pupitre (f50)
- K4 : P1 → K1 X1 P1 (f60), P2 → U1 X40 (f31), P3 → U2 X40 (f32), P4 → P1 X1 (f50), P5 réserve. Texte de destination sur chaque fil.
- Type de fil provisoire « Autre tension DC » en vert ; type « PROFINET » à créer dans WinRelais.
- Switch : V2+ / V2- (2e alimentation) non utilisée ; relais d'alarme ALM1 / ALM2 non câblé.
- f50 : on ne garde que l'IHM, alimentée par X71.21 (L+), .22 (M), .23 (FE).

## Borniers
- **v38 (24/11, choix a de Julien)** : ancien f60 coupé en deux (f60 = alimentation + PROFINET de la CPU, f61 = entrées) ; bornes **X60 → X61**, **X62 → X63** (colonne -H1, voyant -H4), **X63 → X64** (thermocouple) ; fils 60xx → 61xx, 61xx → 62xx, 62xx → 63xx, 63xx → 64xx (24 V capteurs : 6001, né au f60).
- **v37 (23/11)** : boîte de jonction machine **+BJM** dessinée (bornier X1, 69 bornes X1.1 à X1.69, fabrication BEBL) ; tous les câbles sortants y passent (W2-W6, W8-W12, W14), puis des fils vont aux appareils. Bornes des capots et des shunts au **f43** : X43.11-14 (shunts -S3, ex X41.21-24), X43.21-24 (-B1, ex X41.31-34), X43.31-34 (-B2, ex X41.41-44). Le reste de cette section décrit l'état d'avant (X70 / X71 = anciens noms).
- X70 (armoire ↔ machine) : en construction ; X70.1-4 B1, 5-8 B2, 9-16 fins de course.
- X71 (armoire ↔ pupitre) : 1-4 AU, 5-6 AU pupitre → automate, 7-20 sélecteur, 21-23 IHM.
- Méthode : `docs/local/METHODE_BORNIERS.md`. Sur f70 / f71 : description de la provenance du fil **des deux côtés** de la borne.

## Bornes de porte et colonne (v17, 05/11)
- Porte (règle de Julien : tous les appareils par des bornes ou aucun) : S1 X41.51-54 / X61.41-42, S4 X40.11-12, H2 X12.21-22 (230 V), H4 X63.21-22 (H3 et X21.21-22 supprimés en v47, Julien 03/12).
- Colonne H1 (machine, par câble) : X62.11 RD, X62.12 OG, X62.13 GN, X62.14 COM.

## Freins SEW en mode Manu (05/11)
- KF1 / KF2 sont alimentés par KA1 13-14 sans passer par S3 : freins desserrés dès que KA1 est armé, **y compris en Manu**. **Voulu** [D 05/11, Julien] : en Manu, les opérateurs tournent l'arbre de sortie à la clé pour la maintenance.

## STO en chaîne (06/11, v23)
- KA1 33-34 → AUTO-B (S3 5-6) → -U1 X6.1 (+24 V) ; 0 V → -U1 X6.2 ; -U1 X6.3 → -U2 X6.1 ; -U1 X6.4 → -U2 X6.2 ; -U2 X6.3 / X6.4 libres. Validé par SEW (Julien). Un seul départ +24 V et un seul 0 V depuis l'armoire de sécurité.
- Rappel f42 : KA1 13-14 → KF1 / KF2 (freins, toujours) + MANU-D (S3 15-16) → KA2 ; KA1 23-24 → AUTO-A (S3 1-2) → KM1 / KM2 ; KA1 33-34 → AUTO-B → STO.

## Implantation : répartiteurs (13/11)
- **13/11 (Julien, monté)** : XR1 et XR2 **collés côte à côte sur le même rail que QS1 / QF1 (R2)** ; ce rail est plein. XR2 n'est plus sur le R4. Électriquement rien ne change (QF1 → XR1 → XR2, toujours non dessinés : renvois QF1 → bus f11). Ponts XR1 → XR2 : 1 pont 4 mm² par pôle, sauf indication contraire de Julien.
- Conséquence : R4 = disjoncteurs QF4 à QF10, XD1, puis bornes de porte S1, S4, H4, H2 (H3 supprimé le 03/12) (plus de XR2 devant). Rien ne peut plus être ajouté sur R2.
- À reporter par l'agent d'implantation (draw.io) dans sa prochaine version : XR2 déplacé de R4 vers R2.

## Bornes éclairage et ventilation (13/11, v27)
- Julien : l'éclairage EL1 / EL2 et les ventilateurs EV1 / EV2 passent par des bornes. Une borne L et une borne N par fonction : **X13.11 (L) / X13.12 (N) éclairage**, **X13.21 (L) / X13.22 (N) ventilation** (f13). EL2 / EV2 restent repiqués sur EL1 / EV1, comme avant.
- **Position : rail R4, à la place laissée par XR2**, après XD1 et avant les bornes de porte, une butée de chaque côté de chaque groupe. Ordre R4 : QF4 … QF10, XD1 | X13.11-12 | X13.21-22 | S1, S4, H3, H4, H2.
- 4 bornes de plus : 93 bornes pour 85 achetées. Pas de PE dessinée pour ces appareils (symboles sans PE) : à vérifier sur les appareils.
- À reporter par l'agent d'implantation (draw.io).

## 24 V capteurs et signalisation (16/11, v28)
- L+ capt de la CPU → bloc PTFIX 6/12 **noir -X21.14** (4e bloc, R3, à côté de X21.11 / X21.12 / X21.13 ; place à confirmer par l'implantation) → 12 départs vers les 13 points d'entrée (KM1 13 et KM2 13 pontés). Choix de Julien 16/11 (reste limité à 400 mA et protégé par la CPU). Potentiel 6001.
- Colonne H1 et voyant défaut H4 au f62 (avec la SM 1223) ; bornes renommées **X62.11-14** et **X62.21-22** (Julien 16/11, règle X + folio).

## CPU 1214C G2 : alimentation, sortie capteurs, entrées, sorties (manuel Siemens S7-1200 G2 V1.0.1, 16/11)
- X80 : 1re rangée L+ / M = alimentation de la CPU (24VELEC / 0 V) ; 2e rangée « Sensor power » GND (= FE, masse châssis), L+ (= L+ capt), M (= M capt).
- Sortie capteurs : 400 mA max, protégée court-circuit, L+ - 4 V min, **non isolée** (M capt = M CPU), fils 0,2-1,5 mm². C'est une sortie : ne jamais la relier à un 24 V extérieur. M capt seulement pour des capteurs 3 fils : libre ici (contacts secs).
- Entrées X10 : 14, sink/source, commun 1M (2 broches) **au 0 V** (note ② Siemens) ; 6 mA (Ia.0-Ia.5), 4 mA (Ia.6-Ib.5). Charge de -X21.14 ≈ 64 mA (16 %).
- Sorties X11 : transistor sourcing 0,5 A ; PTO 100 kHz Qa.0-Qa.3, 20 kHz Qa.4-Qb.1. **Alimentation des sorties nommée 2L+ / 2M en G2** : symbole CUSTOM corrigé en v31 (accord de Julien 16/11, librairie du PC + copie du dépôt).
- Note ① Siemens (pont M - châssis) : **ne pas le faire**, la liaison 0 V - PE unique est X12.11 (PELV, mesure d'isolement).

## Précision de vitesse sans codeur (26/11, doc SEW + plaque moteur) : validée par Julien (« théoriquement super »)
- Mode du MCX91A : **VFC^PLUS sans codeur**. Doc SEW (manuel MOVITRAC advanced, p. 142) : écart typique = 0,2 × glissement nominal, selon la précision des paramètres moteur (faire l'identification du moteur à la mise en service).
- Plaque DRN100LS4 : 1450 tr/min, 4,75 A. Glissement 1500 − 1450 = 50 tr/min ; écart typique 10 tr/min moteur, soit **0,94 tr/min par axe en sortie** (réducteur 10,61). En % : 3,1 % à 30 tr/min, 0,7 % à 137 tr/min.
- Entre les 2 axes, au pire (écarts opposés) : **1,89 tr/min ≤ 2 tr/min** (exigence de recette, à vide), marge 0,11. Écart typique, pas un maximum : **à mesurer au banc**.
