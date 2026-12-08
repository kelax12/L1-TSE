# Chapitre 9 · Fonctions de ℝ dans ℝ — Continuité

> Mathématiques 1 · N. Blacher · TSE
>
> **Format : méthode Cornell.** Colonne de gauche = question à se poser (cache la droite pour t'interroger), droite = réponse du cours, résumé en bas. 💡 = intuition (ajout hors slides).

**Convention** : $f:I\to\mathbb R$ avec $I$ un **intervalle** non vide et non réduit à un point (on généralise ensuite aux unions d'intervalles, ex. $\mathbb R^*$).

💡 **Motivation** : un forfait mobile à paliers (5 € jusqu'à 5 Go, 10 € jusqu'à 50 Go, 16 € jusqu'à 100 Go, 25 € illimité) fait des **sauts**. Un phénomène qui change graduellement, sans sauts, est représenté par une fonction **continue**.

## 1. Définitions

| ❓ Question | 📝 Réponse |
|---|---|
| **Continue en $x_0$ ?** | $x_0\in I$ et $\lim_{x\to x_0}f(x)=f(x_0)$. |
| **Continue sur $I$ ?** | Continue en **chaque** point de $I$. |
| **$\mathcal C(I,\mathbb R)$ ?** | Ensemble des fonctions continues de $I$ dans $\mathbb R$ (noté aussi $\mathcal C(I)$). $\mathcal C(I,J)$ : continues de $I$ dans $J$. Ex. $\mathrm{Id}_{\mathbb R}\in\mathcal C(\mathbb R,\mathbb R)$, $\exp\in\mathcal C(\mathbb R,\mathbb R_+^*)$. |
| **Continue à gauche / à droite ?** | Avec $\lim_{x_0^-}$ / $\lim_{x_0^+}$. En un point **intérieur** de $I$ : continue ⇔ continue à gauche **et** à droite. |
| **Prolongement par continuité ?** | $f$ continue sur $I\setminus\lbrace x_0\rbrace$ et $\lim_{x_0}f=\ell\in\mathbb R$ (**finie**) ⇒ il existe une **unique** $\tilde f$ continue sur $I$ qui coïncide avec $f$ hors de $x_0$ : $\tilde f(x_0)=\ell$, $\tilde f(x)=f(x)$ sinon. |
| **Prolongement toujours possible ?** | ❌ Non. $\frac1{x^2}\to+\infty$ en 0 : pas de prolongement. Il faut une limite **finie** (et la même à gauche et à droite). |

## 2. Opérations et fonctions usuelles

| ❓ Question | 📝 Réponse |
|---|---|
| **Opérations ?** | $f,g$ continues en $x_0$ ⇒ $\lambda f$, $f+g$, $fg$ continues en $x_0$ ; $\frac1f$ continue en $x_0$ si $f(x_0)\neq0$. Sur $I$ : $\frac1f$ continue sur $I\setminus\lbrace x: f(x)=0\rbrace$. |
| **Composition ?** | $f(I)\subset J$, $f$ continue en $x_0$ et $g$ continue en $f(x_0)$ ⇒ $g\circ f$ continue en $x_0$. Idem sur $I$ et $J$. 💡 Conséquence directe des règles sur les limites (Chp 8). |
| **Fonctions usuelles continues ?** | Sur leur domaine : **polynômes**, $\frac1x$, $\ln$, $\sqrt[n]x$ sur $\mathbb R_+$, $x^\alpha=e^{\alpha\ln x}$ sur $\mathbb R_+^*$, et $\exp$ (admis). |
| **Pourquoi ?** | Polynômes = sommes de produits de $\mathrm{Id}$ · $\frac1x=\frac1{\mathrm{Id}}$ · $\ln$ = réciproque de $\exp$ et $\sqrt[n]{\cdot}$ = réciproque de $x^n$ (théorème de la bijection) · $x^\alpha$ = composée $\exp\circ(\alpha\ln)$. |

## 3. Les trois grands théorèmes

> [!IMPORTANT]
> **TVI (valeurs intermédiaires).** $f$ continue sur $I$, $a<b$ dans $I$ ⇒ pour **tout** $y$ entre $f(a)$ et $f(b)$, **il existe** $c\in[a,b]$ tel que $f(c)=y$.
> Cas clé : $f(a)<0<f(b)$ ⇒ $f$ s'annule sur $[a,b]$.

| ❓ Question | 📝 Réponse |
|---|---|
| **Ce que le TVI ne dit pas ?** | ⚠️ Il ne dit **pas** que $f(c)$ reste entre $f(a)$ et $f(b)$ pour tout $c\in[a,b]$ (faux si $f$ n'est pas monotone). Il ne donne pas non plus l'**unicité** de $c$. 💡 Unicité = TVI + **stricte monotonie**. |
| **Théorème de la bijection ?** | $f$ continue sur $I$ : $f$ **injective ⇔ strictement monotone**. Alors $f:I\to J=f(I)$ est bijective, et $f^{-1}$ est **strictement monotone de même sens** et **continue** sur $J$. |
| **Pourquoi ⇐ / ⇒ ?** | Strictement monotone ⇒ injective : toujours vrai. Le sens inverse utilise la continuité (TVI). $f:D_f\to f(D_f)$ est toujours surjective par définition de l'image. |
| **Weierstrass (valeurs extrêmes) ?** | $f$ continue sur un **segment** $[a,b]$ ⇒ $f$ est **bornée et atteint ses bornes** : il existe $m,M\in[a,b]$ avec $f(m)=\inf f$ et $f(M)=\sup f$. |
| **Pièges de Weierstrass ?** | Les points $m$, $M$ ne sont **pas forcément uniques**. ⚠️ **Faux sur un ouvert** : $\frac1x+\frac1{x-1}$ est continue sur $]0,1[$ mais pas bornée. |

---

## 🔁 Vrai / faux du cours

| Affirmation | | Pourquoi |
|---|:-:|---|
| Le forfait mobile est discontinu en 5, 50, 100 et continu en 30 | ✅ | sauts aux paliers, constant autour de 30 |
| $\exp$ est continue sur $\mathbb R$ | ✅ | admis |
| $\ln$ est continue sur $\mathbb R_+^*$ | ✅ | réciproque de $\exp$ |
| Continue en un point ⇒ continue partout | ❌ | le forfait est continu en 30 mais pas en 50 |
| Les points où les bornes sont atteintes sont uniques | ❌ | $\ln(1+x^2)-\frac{x^2}2$ : max atteint 2 fois |
| Weierstrass marche sur $]a,b[$ | ❌ | $\frac1x+\frac1{x-1}$ sur $]0,1[$ |
| Continue + injective ⇒ strictement monotone | ✅ | théorème de la bijection |

<details>
<summary>✏️ Exemples corrigés du cours</summary>

- **Prolongement** : $f(x)=e^{-1/x^2}$ définie sur $\mathbb R^*$. Avec $X=-\frac1{x^2}\to-\infty$ : $\lim_0 f=\lim_{X\to-\infty}e^X=0$. On prolonge par $f(0)=0$.
- **TVI** : $f(x)=e^{2x}+\ln(x+1)-4x$ sur $[0,1]$ est continue (somme et composée de fonctions continues). $f(0)=1$ et $f(1)=e^2+\ln2-4\approx4{,}08\geq4$. Donc pour tout $y\in[1,4]$, il existe $c\in[0,1]$ tel que $f(c)=y$.
- **Weierstrass** : $f(x)=\ln(1+x^2)-\frac{x^2}2$ sur $[-1{,}5;1{,}5]$. $f'(x)=\frac{x(1-x^2)}{1+x^2}$ : minimum $0$ atteint en $x=0$ (une fois), maximum $\ln2-\frac12\approx0{,}19$ atteint en $x=\pm1$ (deux fois).
- **Ouvert** : $f(x)=\frac1x+\frac1{x-1}$ sur $]0,1[$ : $\to+\infty$ en $0^+$ et $\to-\infty$ en $1^-$, donc ni majorée ni minorée.
</details>

---

> [!IMPORTANT]
> **📌 Résumé.** Continue en $x_0$ ⇔ $\lim_{x_0}f=f(x_0)$. On prouve la continuité par **opérations et compositions** de fonctions usuelles. Un trou se bouche si la limite est **finie** (prolongement). Les trois théorèmes : **TVI** (existence d'une solution de $f(c)=y$), **bijection** (continue + strictement monotone ⇒ bijection, et la réciproque est continue), **Weierstrass** (continue sur un **segment** ⇒ min et max atteints).
