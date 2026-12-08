# Macro — La cascade des comptes : tout pour avoir 20/20

Ce fichier rassemble **tout** ce qu'il faut savoir pour l'exercice de cascade, qui pèse **la quasi-totalité de la note** à l'examen final (exercice unique de 20 points en 2024 et en 2025). Sources : cours (Chp 3 — 7), Dossiers 3, 4 et 5, DS2 2024 et 2025, examens finaux du 11/12/2024 et du 10/12/2025.

Méthode générale en une phrase : **déterminer les productions → remplir les comptes dans l'ordre, secteur par secteur → vérifier (Σ CF = Σ BF puis équilibre des OBS) → répondre aux questions annexes (PIB, RNB, RDM, compte financier, poids de l'État, Maastricht).**

---

## 1. Le squelette à connaître par cœur

Chaque compte : **Emplois** (à gauche, ce que le secteur paie) | **Ressources** (à droite, ce qu'il reçoit). Le **solde** = ressources − emplois, écrit **en emplois**, puis reporté **en première ressource du compte suivant**.

| # | Compte | Emplois | Ressources | Solde |
|---|---|---|---|---|
| 1 | Production | CI | Production (prix de base) | **VA** |
| 2 | Exploitation | RS versées, AIP (− subventions d'exploitation) | VA | **EBE** |
| 3 | Affectation des revenus primaires | Revenus de la propriété versés (intérêts, dividendes, loyers de la terre) | EBE, RS reçues (ménages), revenus de la propriété reçus, impôts sur la production et les importations (APU) | **RP** |
| 4 | Distribution secondaire du revenu | Impôts sur le revenu/bénéfices, cotisations sociales (ménages), prestations (APU), autres transferts versés | RP, impôts et cotisations reçus (APU), prestations reçues (ménages), autres transferts reçus | **RD** |
| 5 | Utilisation du revenu | Consommation finale | RD | **Épargne** |
| 6 | Capital | FBCF, variation de stocks, transferts en capital versés | Épargne, transferts en capital reçus | **CF (+) ou BF (−)** |
| — | Financier (hors cascade) | Acquisitions d'actifs : or, numéraire, dépôts, titres, prêts | CF/BF, emprunts, ventes de titres, ventes d'or, retraits | équilibré |
| — | Reste du monde (hors cascade) | Exportations du pays, revenus versés aux résidents | Importations du pays, revenus reçus des résidents | CF ou BF du RDM |

Mnémotechnique de l'enchaînement : **V-E-R-R-É-C** → **V**A, **E**BE, **R**P, **R**D, **É**pargne, **C**F/BF.

---

## 2. Étape 0 : déterminer les productions (là où se perdent le plus de points)

Les questions 1-3 de l'examen sont **toujours** : « Déterminez la production des ménages / des administrations. Justifiez. »

### Production des ménages (au sens large)

$$P_{ménages} = \underbrace{CA \text{ des entrepreneurs individuels}}_{\text{marchande}} + \underbrace{\text{loyers des logements loués}}_{\text{marchande}} + \underbrace{\text{production pour emploi final propre}}_{\text{non marchande}}$$

**Production pour emploi final propre (PEFP)** = production non marchande des ménages = **loyers fictifs** (propriétaires occupants) + **services du personnel domestique** + **production agricole autoconsommée**.

| Examen | Détail | Total |
|---|---|---|
| 2025 | PEFP 250 + loyers marchands 110 + CA EI 960 | **1 320** |
| 2024 | autoconsommation agricole 750 + CA EI 1 250 | **2 000** |
| DS2 2025 | PEFP 350 + loyers 120 + CA EI 555 | **1 025** |

Pièges : **pas** de loyers de la terre (revenu de la propriété, compte 3) ; **pas** les salaires reçus ; **pas** la consommation.

### Production des administrations

- Production des APU = **non marchande** (6/7) évaluée **au coût de production** : $P_{NM} = CI + RS$ ; une petite part marchande (1/7) possible.
- Pour montrer qu'elle est **exclusivement non marchande** : vérifier que $P = CI + RS$ (2024 : 800 + 2 200 = 3 000) → donc **EBE = 0**.
- Les **ISBLSM** sont adossées aux APU : production des administrations = APU + ISBLSM (2025 : 2 600 + 520 = **3 120**).

### Production des sociétés

Leur **chiffre d'affaires**, rien de plus (SNF + SF confondues).

---

## 3. Compte par compte : ce qui va où (avec tous les cas tombés)

### 3.1 Production
Seule difficulté : la production (voir étape 0). CI des ménages = **CI des entrepreneurs individuels**.

### 3.2 Exploitation
- **RS versées** par le secteur (salaires bruts = net + cotisations). Ménages : seulement les RS versées **par les EI** (2025 : 200 ; 2024 : 0).
- **AIP** (autres impôts sur la production) : **taxe foncière, CET, contribution économique territoriale, taxe sur les salaires**, impôts de branche. Ils sont **payés par celui qui produit** (en général les sociétés) **ici**, et **reçus par les APU au compte 3**.
- **Ne jamais** mettre la TVA, la TICPE ou les droits de douane ici (impôts sur les **produits**, déjà hors VA au prix de base).
- APU 100 % non marchandes ⇒ **EBE = 0** (VA = RS).

### 3.3 Affectation des revenus primaires (compte complexe n°1)

| Secteur | Emplois | Ressources |
|---|---|---|
| Ménages | Intérêts versés (crédits) | EBE (revenu mixte), **toutes les RS reçues** (de tous les employeurs), dividendes, intérêts, loyers de la terre reçus |
| Sociétés | Intérêts, dividendes, loyers de la terre versés | EBE, revenus de la propriété reçus (y compris de filiales étrangères) |
| APU | Intérêts versés (dette publique) | EBE (= 0), **TOUS** les impôts sur la production et les importations : TVA, TICPE (taxe sur produits énergétiques), droits de douane, **et** AIP (taxe foncière, CET) ; dividendes reçus (État actionnaire) |

Règles d'or :
- Les revenus de la propriété sont **exactement trois** : dividendes, intérêts, loyers de la terre.
- **RS reçues par les ménages** = somme des RS versées par EI + sociétés + APU (sauf si une partie va à des non-résidents). Contrôle : 2025 → 200 + 1 730 + 1 500 = **3 430** ✔.
- La TVA va **toujours** en ressource des APU au compte 3, même si elle est « comprise dans la consommation » des ménages.
- Chaque flux apparaît **deux fois** : emploi du payeur, ressource du receveur (ou au compte du RDM si l'autre partie est étrangère).

### 3.4 Distribution secondaire (compte complexe n°2)

| Secteur | Emplois | Ressources |
|---|---|---|
| Ménages | **IR** (IRPP, CSG, CRDS), **cotisations sociales** (TOUTES : c'est le ménage qui est censé les verser), amendes, primes d'assurance | RP, **prestations sociales**, indemnités d'assurance, gains |
| Sociétés | **IS** (impôt sur les bénéfices), amendes, primes d'assurance | RP, indemnités ; **jamais** de prestations sociales |
| APU | **Prestations sociales**, coopération internationale | RP, **IR + IS + cotisations + amendes** |

- Cotisations sociales : **toujours** en emploi des **ménages** (pas des employeurs), pour leur **total** (2025 : 765 ; DS2 2025 : 470).
- **Amendes** : emploi du payeur, ressource des APU (2025 : 15).
- Contrôle : tout ce qui est en emploi des ménages et sociétés au titre des prélèvements se retrouve en ressource des APU.

### 3.5 Utilisation du revenu
- Ménages : C = consommation finale (TVA comprise : on prend le montant tel quel).
- APU : **C = production non marchande** (consommation fictive) — 2025 : 3 120 ; 2024 : 3 000.
- Sociétés : **C = 0** → à écrire quand même (« C = 0 »), donc **épargne = RD**.
- L'épargne peut être **négative** (APU déficitaires) : on l'écrit telle quelle.

### 3.6 Capital

| Secteur | Emplois | Ressources |
|---|---|---|
| Ménages | **Logements neufs** (= FBCF des ménages), FBCF des EI, **droits de succession / donation / mutation** | Épargne |
| Sociétés | FBCF, **variation de stocks** (± ; déstockage = négatif) | Épargne, **aide à l'investissement** reçue |
| APU | FBCF (écoles, routes, hôpitaux…), aide à l'investissement versée | Épargne, **impôts en capital reçus** (droits de succession) |

- Le solde est une **CF (+)** si ressources > emplois, un **BF (−)** sinon. Écrire « BF = (−) 50 ».
- Ne **jamais** oublier ΔS (2025 : stocks = −200 chez les sociétés).

---

## 4. Le compte du reste du monde (systématique en économie ouverte)

Établi **du point de vue du RDM** :

| Emplois | Ressources |
|---|---|
| **Exportations** du pays (le RDM les achète) | **Importations** du pays (le RDM les vend) |
| Revenus versés **aux résidents** (dividendes de filiales étrangères…) | Revenus reçus **des résidents** (intérêts de la dette détenue par des étrangers…) |
| **Solde** : CF du RDM si ressources > emplois, BF sinon | |

- 2025 : emplois X 565 ; ressources M 485 + intérêts 30 → **BF = −50**.
- 2024 : emplois X 800 + dividendes 500 + 950 ; ressources M 4 125 → **CF = +1 875**.
- **Contrôle** : CF/BF du RDM = −(somme des soldes des résidents). 2024 : −1 050 −1 100 + 275 = −1 875 ✔.
- Question classique (2024 Q5) : « Que dire des soldes des trois secteurs ? » → ils ne s'annulent pas car il y a un **quatrième agent, le RDM**.

---

## 5. Les deux vérifications (à faire au brouillon **avant** de recopier)

1. **Clé rapide** : Σ CF = Σ BF sur **tous** les agents (résidents + RDM). Peut cacher des erreurs qui se compensent.
2. **Clé infaillible — équilibre des OBS** :
$$\underbrace{P}_{\Sigma \text{ secteurs}} + \text{impôts sur les produits} + M = CI + C + FBCF + \Delta S + X$$
2025 : (1 320 + 4 500 + 3 120) + (715 + 55 + 35) + 485 = (320 + 1 700 + 1 620) + (2 700 + 3 120) + (120 + 130 + 155) − 200 + 565 → **10 230 = 10 230** ✔.

Attention : dans les OBS on met les impôts **sur les produits** uniquement (pas la taxe foncière) et la C des APU.

---

## 6. Les questions annexes de l'examen (et leur corrigé type)

### 6.1 PIB par les trois approches (formule générale **puis** calcul)

| Approche | Formule | 2025 |
|---|---|---|
| Production | Σ VA + impôts sur les produits − subventions sur les produits | (1 000 + 2 800 + 1 500) + (715 + 55 + 35) = **6 105** |
| Revenu | RS + EBE + impôts sur la production et les importations − subventions (sur les produits + d'exploitation) | (200 + 1 730 + 1 500) + (800 + 570 + 0) + (715 + 55 + 35 + 500) = **6 105** |
| Dépense | C + FBCF + ΔS + X − M (= C + FBC + X − M) | (2 700 + 3 120) + (120 + 130 + 155) − 200 + (565 − 485) = **6 105** |

Pièges : AIP **dans le revenu, pas dans la production** ; C des APU dans la dépense ; déstockage en négatif.

### 6.2 RNB de deux façons
1. **RNB = Σ des RP** des secteurs résidents.
2. **RNB = PIB + revenus primaires reçus du RDM − revenus primaires versés au RDM.**
2024 : 6 100 + 2 600 + 3 750 = 12 450 = 11 000 + 500 + 950 ✔. (2025 : 6 105 − 30 = 6 075 = 4 230 + 570 + 1 275 ✔.)

### 6.3 Compte financier d'un secteur
Toujours **équilibré** : il dit **comment** le BF est financé ou la CF utilisée.
- 2025 (APU, BF 40, vente d'or) : Emplois « vente d'or = 40 » ; Ressources « BF (−) = 40 » (présentation du corrigé officiel : la vente d'actif est une acquisition négative, −40 = −40).
- 2024 (APU, CF 275, achat d'or) : Ressources CF = 275 ; Emplois achat d'or = 275.
Phrase type : « Le compte financier est toujours équilibré ; il montre comment le besoin de financement a été comblé. »

### 6.4 Classer les opérations (tableau à 3 colonnes, 2025 Q8)

| Opérations sur biens et services | Opérations de répartition | Opérations financières |
|---|---|---|
| Production, CI, consommation finale, FBCF, ΔS, X, M | **Primaire** (→ RP) : RS, EBE, impôts sur la production, intérêts, dividendes, loyers de la terre. **Secondaire** (→ RD) : IR, IS, cotisations, prestations, amendes. **Transferts en capital** : droits de succession, aides à l'investissement | Or, dépôts, titres, prêts, emprunts |

### 6.5 Poids de l'État (trois indicateurs)
1. **Emploi public / emploi total** (2025 : 700 / 1 600 = 43,75 % ; 2024 : 70 / 400 = 17,5 %).
2. **Dépenses publiques / PIB** : (CI + RS + intérêts + prestations + FBCF des APU [+ aides versées]) / PIB (2025 : 3 650 / 6 105 = 59,79 %).
3. **Taux de prélèvements obligatoires** = (impôts + cotisations sociales) / PIB — **sans** les amendes (2025 : 3 595 / 6 105 = 58,89 %).

### 6.6 Taux de chômage
$u = \dfrac{\text{chômeurs}}{\text{population active}} = \dfrac{\text{chômeurs}}{\text{actifs occupés} + \text{chômeurs}}$ (2024 : 30 / 430 = 6,98 %).

### 6.7 Déficit, dette et Maastricht
- **Déficit public = flux** (recettes < dépenses des APU sur une année) ; **dette publique = stock** (accumulation des déficits passés).
- Critères : **déficit ≤ 3 % du PIB**, **dette ≤ 60 % du PIB**. Déficit = **BF des APU** au compte de capital.
- 2025 : 40 / 6 105 = 0,66 % < 3 % ✔. 2024 : excédent 2,5 % ✔ mais dette 9 000 / 11 000 = 81,8 % > 60 % ✘.

### 6.8 Budget de l'État au sens strict (2025 Q10)
Dépenses : **fonctionnement (CI)**, **personnel (RS)**, **investissement (FBCF)**, **charge de la dette (intérêts)**. Recettes : **tous les impôts** (TVA, TICPE, douane, taxe foncière, IR, IS, impôts en capital) + **amendes**. **Ni cotisations ni prestations** (elles relèvent de la Sécurité sociale, pas de l'État au sens strict). 2025 : 3 305 − 2 845 → **déficit de 460**.

---

## 7. Check-list de copie (les points faciles qu'on perd)

- [ ] Chaque compte a son **intitulé** et ses colonnes **« Emplois » / « Ressources »** nommées.
- [ ] **Une cascade par secteur** (ménages, sociétés, APU), jamais un compte global.
- [ ] Chaque montant a un **libellé** (« RS = 200 ») — un chiffre seul ou un libellé seul = 0.
- [ ] Rubrique vide écrite : « C = 0 » pour les sociétés, « EBE = 0 » pour les APU.
- [ ] Solde reporté **en première ligne** des ressources du compte suivant.
- [ ] Production des ménages **détaillée** (3 composantes), production des APU **justifiée** (CI + RS).
- [ ] Compte du RDM fait, du point de vue du RDM.
- [ ] Les deux vérifications faites et **écrites** (Σ CF = Σ BF ; OBS).
- [ ] Toujours **formule générale → application numérique → interprétation**.

## 8. Les 12 erreurs qui coûtent le 20

1. Oublier la PEFP ou les loyers marchands dans la production des ménages.
2. Mettre les loyers de la terre dans la production.
3. Mettre la TVA au compte d'exploitation (c'est un impôt sur les produits → compte 3 des APU).
4. Oublier la taxe foncière / CET en emploi du compte d'exploitation des sociétés **et** en ressource du compte 3 des APU.
5. Mettre les cotisations sociales en emploi des sociétés.
6. Donner des prestations sociales aux sociétés.
7. Oublier la consommation fictive des APU (= leur production non marchande).
8. Oublier ΔS au compte de capital (et son signe).
9. Oublier les droits de succession (emploi ménages / ressource APU au compte de **capital**, pas au compte 4).
10. Confondre RS **versées** (compte 2) et RS **reçues** (compte 3 des ménages).
11. Faire le compte du RDM du point de vue du pays.
12. Mettre les AIP dans l'approche production du PIB, ou oublier la C des APU dans l'approche dépense.

---

## 9. Mini-drill : où va chaque opération ? (cacher la colonne de droite)

| Opération | Compte et côté |
|---|---|
| Loyers fictifs | Production, ressource ménages |
| Salaires versés par un artisan | Exploitation, emploi ménages (EI) |
| Taxe foncière payée par une SNF | Exploitation, emploi sociétés + Affectation RP, ressource APU |
| TVA | Affectation RP, ressource APU (seulement) |
| Dividendes versés par une société aux ménages | Affectation RP : emploi sociétés, ressource ménages |
| Dividendes d'une filiale étrangère | Affectation RP, ressource sociétés + emploi du RDM |
| Intérêts de la dette publique détenue par des étrangers | Affectation RP, emploi APU + ressource RDM |
| Cotisations sociales | Distribution secondaire : emploi ménages, ressource APU |
| Impôt sur les bénéfices | Distribution secondaire : emploi sociétés, ressource APU |
| Prestations sociales | Distribution secondaire : emploi APU, ressource ménages |
| Amende | Distribution secondaire : emploi payeur, ressource APU |
| Achat de logement neuf | Capital, emploi ménages (FBCF) |
| Droits de succession | Capital : emploi ménages, ressource APU |
| Aide à l'investissement | Capital : emploi APU, ressource sociétés |
| Déstockage | Capital, emploi sociétés (montant négatif) |
| Vente d'or pour combler un BF | Financier |

Entraînement complet : [examen-final-exos-types.md](examen-final-exos-types.md).

---

## Cascade des comptes par secteur (formules seules, pour ne pas se mélanger)

> Règle d'or : chaque solde devient la **première ressource** du compte suivant. Une même opération est un **emploi** pour celui qui paie et une **ressource** pour celui qui reçoit.

### 1. Ménages

| # | Compte | Formule du solde |
|---|---|---|
| 1 | Production *(entrepreneurs individuels)* | VA = Production − CI |
| 2 | Exploitation | Revenu mixte / EBE = VA − RS versées − (AIP − subventions d'exploitation) |
| 3 | Affectation des revenus primaires | **RP** = Revenu mixte/EBE **+ RS reçues** + revenus de la propriété reçus (intérêts, dividendes, loyers de la terre) − revenus de la propriété versés (intérêts d'emprunt) |
| 4 | Distribution secondaire | **RD** = RP − impôts sur le revenu et le patrimoine − cotisations sociales **+ prestations sociales reçues** ± autres transferts courants |
| 5 | Utilisation du revenu | **Épargne** = RD − Consommation finale |
| 6 | Capital | **CF / BF** = Épargne ± transferts en capital (− droits de succession versés) − FBCF (logement neuf) |

Pièges : les ménages **reçoivent** les RS (compte 3) et **paient** cotisations et impôts sur le revenu (compte 4). Taux d'épargne = Épargne / RD.

### 2. Entreprises (sociétés non financières, SNF)

| # | Compte | Formule du solde |
|---|---|---|
| 1 | Production | VA = Production − CI |
| 2 | Exploitation | **EBE** = VA − RS versées − (AIP − subventions d'exploitation) |
| 3 | Affectation des revenus primaires | **RP** = EBE + revenus de la propriété reçus − revenus de la propriété versés (intérêts d'emprunt, **dividendes versés**) |
| 4 | Distribution secondaire | **RD** = RP − impôt sur les bénéfices (IS) ± autres transferts courants |
| 5 | Utilisation du revenu | **Épargne** = RD *(pas de consommation finale : les entreprises ne consomment pas, Épargne = RD)* |
| 6 | Capital | **CF / BF** = Épargne + aides à l'investissement reçues − FBCF − ΔS |

Pièges : les SNF **versent** les RS (compte 2), **pas de CF** au compte 5, et sont en général à **besoin** de financement.

### 3. Administrations publiques (APU)

| # | Compte | Formule du solde |
|---|---|---|
| 1 | Production *(non marchande, évaluée au coût)* | VA = Production non marchande − CI |
| 2 | Exploitation | **EBE** = VA − RS versées (fonctionnaires) − (AIP − subventions) *(EBE faible : production évaluée au coût)* |
| 3 | Affectation des revenus primaires | **RP** = EBE **+ impôts sur la production et les importations (TVA, AIP…) − subventions versées** + revenus de la propriété reçus − **intérêts de la dette publique versés** |
| 4 | Distribution secondaire | **RD** = RP **+ impôts sur le revenu et les bénéfices reçus + cotisations sociales reçues − prestations sociales versées** ± autres transferts (amendes reçues…) |
| 5 | Utilisation du revenu | **Épargne** = RD − Consommation finale (services non marchands : éducation, santé, défense) |
| 6 | Capital | **CF / BF** = Épargne + droits de succession reçus − aides à l'investissement versées − FBCF publique |

Pièges : les impôts arrivent **en deux fois** (sur la production au compte 3, sur le revenu au compte 4). Le BF des APU = **déficit public**.

### Récapitulatif : qui reçoit quoi, à quel compte

| Opération | Ménages | SNF | APU |
|---|---|---|---|
| RS | ressource (3) | emploi (2) | emploi (2) |
| Dividendes | ressource (3) | emploi (3) | — |
| Impôts sur la production − subventions | — | emploi (2) | ressource (3) |
| Impôt sur le revenu / IS | emploi (4) | emploi (4) | ressource (4) |
| Cotisations sociales | emploi (4) | — | ressource (4) |
| Prestations sociales | ressource (4) | — | emploi (4) |
| Consommation finale | emploi (5) | **aucune** | emploi (5) |
| FBCF | emploi (6) | emploi (6) | emploi (6) |
