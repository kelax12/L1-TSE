# Chapitre 1 – Exercices : équilibre de Nash en stratégie mixte

## Méthode (celle du cours : le principe d'indifférence)

- Le joueur 1 (lignes) joue **Haut avec la probabilité p**, Bas avec 1 − p.
- Le joueur 2 (colonnes) joue **Gauche avec la probabilité q**, Droite avec 1 − q.
- Dans chaque case : **(gain J1 , gain J2)**.

1. **Vérifier d'abord** les équilibres en stratégie pure et les stratégies **dominées** (à éliminer avant tout calcul).
2. **On trouve q grâce aux gains de J1** : q rend J1 indifférent → E₁(Haut) = E₁(Bas).
3. **On trouve p grâce aux gains de J2** : p rend J2 indifférent → E₂(Gauche) = E₂(Droite).
4. Vérifier que 0 < p < 1 et 0 < q < 1, puis calculer les gains espérés.

> Piège classique : la probabilité d'un joueur se calcule avec les gains **de l'autre** joueur.

---

## Exercice 1 – Rendez-vous (type bataille des sexes)

|       | G      | D      |
|-------|--------|--------|
| **H** | (3, 1) | (0, 0) |
| **B** | (0, 0) | (1, 3) |

Calculez l'équilibre en stratégie mixte et les gains espérés.

<details><summary>Correction</summary>

Équilibres purs : (H, G) et (B, D). On cherche en plus l'équilibre mixte.

- J1 indifférent : E₁(H) = 3q ; E₁(B) = 1(1 − q) → 3q = 1 − q → **q = 1/4**
- J2 indifférent : E₂(G) = 1p ; E₂(D) = 3(1 − p) → p = 3 − 3p → **p = 3/4**

Gains espérés : J1 = 3 × 1/4 = **3/4** ; J2 = 3/4 = **3/4**.
Les deux gagnent moins qu'en pur (risque de rater le rendez-vous).
</details>

---

## Exercice 2 – Pile ou face modifié (jeu à somme nulle)

|       | G        | D        |
|-------|----------|----------|
| **H** | (2, −2)  | (−1, 1)  |
| **B** | (−1, 1)  | (1, −1)  |

<details><summary>Correction</summary>

Aucun équilibre pur (chacun veut toujours dévier).

- J1 : E₁(H) = 2q − (1 − q) = 3q − 1 ; E₁(B) = −q + (1 − q) = 1 − 2q → 3q − 1 = 1 − 2q → **q = 2/5**
- J2 : E₂(G) = −2p + (1 − p) = 1 − 3p ; E₂(D) = p − (1 − p) = 2p − 1 → 1 − 3p = 2p − 1 → **p = 2/5**

Gains : J1 = 3(2/5) − 1 = **1/5** ; J2 = **−1/5** (somme nulle ✔).
</details>

---

## Exercice 3 – Le penalty

Le tireur (J1) tire à **G**auche ou à **D**roite ; le gardien (J2) plonge à G ou à D.
Les gains sont les **probabilités** de marquer (tireur) / d'arrêter (gardien).

|           | Plonge G     | Plonge D     |
|-----------|--------------|--------------|
| **Tir G** | (0,3 ; 0,7)  | (0,9 ; 0,1)  |
| **Tir D** | (0,8 ; 0,2)  | (0,4 ; 0,6)  |

Tireur : tir G avec p. Gardien : plonge G avec q.

<details><summary>Correction</summary>

- Tireur indifférent : 0,3q + 0,9(1 − q) = 0,8q + 0,4(1 − q) → 0,9 − 0,6q = 0,4 + 0,4q → **q = 0,5**
- Gardien indifférent : 0,7p + 0,2(1 − p) = 0,1p + 0,6(1 − p) → 0,2 + 0,5p = 0,6 − 0,5p → **p = 0,4**

Probabilité de but à l'équilibre : 0,3 × 0,5 + 0,9 × 0,5 = **0,6**.
Intuition : le tireur ne tire pas plus souvent de son « meilleur » côté, il choisit p pour rendre le **gardien** indifférent.
</details>

---

## Exercice 4 – Jeu du poulet (chicken)

|           | Dévie  | Fonce  |
|-----------|--------|--------|
| **Dévie** | (2, 2) | (1, 4) |
| **Fonce** | (4, 1) | (0, 0) |

p = proba que J1 dévie, q = proba que J2 dévie.

<details><summary>Correction</summary>

Équilibres purs : (Dévie, Fonce) et (Fonce, Dévie).

- J1 : E₁(Dévie) = 2q + (1 − q) = 1 + q ; E₁(Fonce) = 4q → 1 + q = 4q → **q = 1/3**
- Jeu symétrique → **p = 1/3**

Gains : 4 × 1/3 = **4/3** chacun. Probabilité d'accident (les deux foncent) : (2/3)² = **4/9**.
</details>

---

## Exercice 5 – Jeu asymétrique

|       | G      | D      |
|-------|--------|--------|
| **H** | (4, 2) | (1, 5) |
| **B** | (2, 3) | (3, 1) |

<details><summary>Correction</summary>

Pas d'équilibre pur : (H,G)→J2 va en D ; (H,D)→J1 va en B ; (B,D)→J2 va en G ; (B,G)→J1 va en H.

- J1 : 4q + (1 − q) = 2q + 3(1 − q) → 1 + 3q = 3 − q → **q = 1/2**
- J2 : 2p + 3(1 − p) = 5p + (1 − p) → 3 − p = 1 + 4p → **p = 2/5**

Gains : J1 = 1 + 3/2 = **5/2** ; J2 = 3 − 2/5 = **13/5**.
</details>

---

## Exercice 6 – 3 stratégies : attention à la dominance

|       | G       | D       |
|-------|---------|---------|
| **H** | (3, 0)  | (0, 2)  |
| **M** | (0, 3)  | (2, 0)  |
| **B** | (1, 1)  | (−1, 0) |

<details><summary>Correction</summary>

**B est strictement dominée par H** (3 > 1 et 0 > −1) → J1 ne la joue jamais, on l'élimine.
Il reste un 2×2 (H, M) sans équilibre pur. J1 joue H avec p, M avec 1 − p.

- J1 : E₁(H) = 3q ; E₁(M) = 2(1 − q) → 3q = 2 − 2q → **q = 2/5**
- J2 : E₂(G) = 3(1 − p) ; E₂(D) = 2p → 3 − 3p = 2p → **p = 3/5**

Équilibre : J1 = (H 3/5 ; M 2/5 ; B 0), J2 = (G 2/5 ; D 3/5).
Gains : J1 = 6/5 ; J2 = 6/5. Vérif : B rapporterait 1(2/5) − 1(3/5) = −1/5 < 6/5 ✔.
</details>

---

## Exercice 7 – Pierre-feuille-ciseaux

|             | Pierre  | Feuille | Ciseaux |
|-------------|---------|---------|---------|
| **Pierre**  | (0, 0)  | (−1, 1) | (1, −1) |
| **Feuille** | (1, −1) | (0, 0)  | (−1, 1) |
| **Ciseaux** | (−1, 1) | (1, −1) | (0, 0)  |

J2 joue Pierre, Feuille, Ciseaux avec a, b, c (a + b + c = 1).

<details><summary>Correction</summary>

J1 doit être indifférent entre ses 3 stratégies :
- E(Pierre) = −b + c ; E(Feuille) = a − c ; E(Ciseaux) = −a + b
- −b + c = a − c et a − c = −a + b, avec a + b + c = 1 → **a = b = c = 1/3**

Par symétrie, J1 joue aussi (1/3, 1/3, 1/3). Gain espéré : **0** pour chacun.
</details>

---

## Exercice 8 – Piège : le dilemme du prisonnier

|       | C      | T      |
|-------|--------|--------|
| **C** | (3, 3) | (0, 5) |
| **T** | (5, 0) | (1, 1) |

Existe-t-il un équilibre en stratégie mixte (strictement mixte) ?

<details><summary>Correction</summary>

Indifférence de J1 : 3q = 5q + 1(1 − q) → 3q = 1 + 4q → **q = −1** : impossible.
Normal : **T est strictement dominante** (5 > 3 et 1 > 0), donc J1 n'est jamais indifférent.
→ **Pas d'équilibre mixte**, seul équilibre : (T, T) en pur.
Règle : une stratégie strictement dominée n'est jamais jouée avec une probabilité > 0.
</details>
