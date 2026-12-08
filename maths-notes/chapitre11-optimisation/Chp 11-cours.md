# Chapitre 11 · Fonctions de ℝ dans ℝ — Optimisation

> Mathématiques 1 · N. Blacher · TSE
>
> **Format : méthode Cornell.** Colonne de gauche = question à se poser (cache la droite pour t'interroger), droite = réponse du cours, résumé en bas. 💡 = intuition (ajout hors slides).

**Convention** : $f:I\to\mathbb R$ avec $I$ un **intervalle** non vide et non réduit à un point.

💡 **Motivation** : en économie on veut **maximiser** un profit ou une utilité, ou **minimiser** un coût. L'optimisation cherche un max ou un min **et les points où il est atteint**.

## 1. Extrema

| ❓ Question | 📝 Réponse |
|---|---|
| **Minimum / maximum global en $x_0$ ?** | $\forall x\in I,\ f(x)\geq f(x_0)$ / $f(x)\leq f(x_0)$. Extremum = l'un ou l'autre. $x_0$ = **point** de minimum (ou maximum). |
| **Minimum / maximum local en $x_0$ ?** | Même inégalité, mais seulement pour $x$ **assez proche** : $\exists\delta>0,\ \forall x\in I\cap]x_0-\delta,x_0+\delta[,\ f(x)\geq f(x_0)$ (ou $\leq$). |
| **Global ⇔ local ?** | Global ⇒ local ✅. Local ⇒ global ❌. |
| **Lien max / min ?** | $f$ a un max global en $x_0$ ⇔ $-f$ a un min global en $x_0$. |
| **Toute fonction a un min et un max ?** | ❌ Non ($x$ sur $\mathbb R$, ou $5x$ sur $]0,1]$ qui n'a pas de min). |

## 2. Conditions avec les dérivées

| ❓ Question | 📝 Réponse |
|---|---|
| **Point critique ?** | $x_0\in I$ tel que $f'(x_0)=0$. |
| **Condition nécessaire (ordre 1) ?** | $I$ **ouvert**, $f$ a un extremum local en $x_0$ et est dérivable en $x_0$ ⇒ $f'(x_0)=0$. 💡 Preuve : le taux d'accroissement est $\geq0$ à droite et $\leq0$ à gauche, donc $f'(x_0)=0$. |
| **Piège du bord ?** | ⚠️ Sur un intervalle **non ouvert**, un extremum au **bord** n'annule pas forcément $f'$ : $5x$ sur $]0,1]$ a un max global en 1, avec $f'(1)=5\neq0$. |
| **Piège de la réciproque ?** | ⚠️ $f'(x_0)=0$ **n'implique pas** un extremum : $x^3$ en 0. |
| **Condition d'ordre 2 ?** | $I$ ouvert, $f\in\mathcal D^2(I)$, $x_0$ point critique : $f''(x_0)>0$ ⇒ **minimum** local · $f''(x_0)<0$ ⇒ **maximum** local · $f''(x_0)=0$ ⇒ **on ne peut pas conclure**. |

## 3. Existence d'un extremum global

| ❓ Question | 📝 Réponse |
|---|---|
| **Weierstrass (version optimisation) ?** | $f$ continue sur un **segment** $[a,b]$ ⇒ $f$ admet un **maximum global et un minimum global**. |
| **Coercive ?** | $f:\mathbb R\to\mathbb R$ est coercive si $\lim_{+\infty}f=\lim_{-\infty}f=+\infty$. |
| **Continue + coercive ?** | ⇒ $f$ admet un **minimum global**. 💡 Preuve : hors d'un segment $[A_1,A_2]$ on a $f>f(0)$ ; sur $[A_1,A_2]$, Weierstrass donne un min $m$, qui est donc global. |
| **Polynôme coercif ?** | $P=a_nX^n+\dots$ non constant est coercif ⇔ **$n$ pair et $a_n>0$**. Il admet alors un minimum global. |

## 4. Convexité

| ❓ Question | 📝 Réponse |
|---|---|
| **Corde ?** | Segment qui joint deux points de $G_f$. |
| **Convexe ?** | $G_f$ **en dessous** de ses cordes : $\forall a,b\in I,\ \forall\lambda\in[0,1],\ f(\lambda a+(1-\lambda)b)\leq\lambda f(a)+(1-\lambda)f(b)$. |
| **Concave ?** | $G_f$ **au-dessus** de ses cordes : même inégalité avec $\geq$. ($f$ concave ⇔ $-f$ convexe.) |
| **Avec $f'$ ?** | $f$ dérivable : convexe ⇔ $f'$ **croissante** · concave ⇔ $f'$ **décroissante**. |
| **Avec $f''$ ?** | $f\in\mathcal D^2(I)$ : convexe ⇔ $f''\geq0$ sur $I$ · concave ⇔ $f''\leq0$ sur $I$. |
| **Convexité et extrema ?** | $f$ dérivable. **Convexe** ⇒ tout point critique est un **minimum global**. **Concave** ⇒ tout point critique est un **maximum global**. 💡 C'est le résultat le plus utile en économie. |

> [!IMPORTANT]
> **Méthode type (maximiser ou minimiser sur un ouvert)**
> 1. $f$ dérivable sur $I$ ? Si oui, un extremum local vérifie $f'(x_0)=0$.
> 2. Résoudre $f'(x)=0$ pour trouver les points critiques.
> 3. Signe de $f''(x_0)$ : min ou max **local**.
> 4. Signe de $f''$ sur **tout** $I$ : convexe ou concave ⇒ l'extremum est **global**.

---

## 🔁 Vrai / faux du cours

| Affirmation | | Pourquoi |
|---|:-:|---|
| Toute fonction a un min et un max global | ❌ | $x$ sur $\mathbb R$ |
| Max global de $f$ en $x_0$ ⇒ min global de $-f$ en $x_0$ | ✅ | inégalité renversée |
| Extremum global ⇒ extremum local | ✅ | vrai pour tout $\delta$ |
| Extremum local ⇒ extremum global | ❌ | |
| Extremum ⇒ $f'(x_0)=0$ | ❌ | seulement si $I$ ouvert ($5x$ sur $]0,1]$) |
| $f'(x_0)=0$ ⇒ extremum | ❌ | $x^3$ |
| $f''(x_0)=0$ ⇒ pas d'extremum | ❌ | on ne peut rien conclure ($x^4$ a un min en 0) |
| Polynôme de degré pair ⇒ minimum global | ❌ | il faut aussi $a_n>0$ ($-x^2$) |

<details>
<summary>✏️ Exemples corrigés du cours</summary>

- **$5x$ sur $]0,1]$** : max global (et local) en 1, égal à 5, avec $f'(1)=5\neq0$ (on est au bord). Pas de minimum : $\inf=0$ n'est pas atteint.
- **$x^3$** : dérivable deux fois sur $\mathbb R$ ouvert. Point critique unique $x_0=0$, $f''(0)=0$ : le test ne conclut pas. En fait pas d'extremum ($x^3$ change de signe).
- **Polynôme** : $\lim_{+\infty}P=+\infty$ ⇒ $a_n>0$ ; si en plus $\lim_{-\infty}P=+\infty$ ⇒ $n$ pair. Coercif ⇔ $n$ pair et $a_n>0$, et il a alors un min global.
- **$f(x)=e^x+x^2-10x+6$** : $f''(x)=e^x+2>0$ ⇒ **convexe**.
- **Pizzas** : $C(n)=n\left(15-\frac n{100}\right)=-\frac{n^2}{100}+15n$ sur $]0,+\infty[$. $C'(n)=15-\frac n{50}=0$ ⇔ $n=750$. $C''=-\frac1{50}<0$ : max local, et $C$ est **concave**, donc **max global**. On vend 750 pizzas à 7,50 €, pour un chiffre d'affaires de **5 625 €** (plus que 5 600 € pour 800 pizzas ou 5 000 € pour 1 000). Vendre plus n'est donc pas toujours mieux.
</details>

---

> [!IMPORTANT]
> **📌 Résumé.** Global ⇒ local. Sur un **ouvert**, un extremum d'une fonction dérivable est un **point critique** ($f'=0$), mais la réciproque est fausse ($x^3$). Le signe de $f''(x_0)$ dit min ($>0$) ou max ($<0$) local ; s'il vaut 0, on ne conclut pas. **Existence** : Weierstrass (segment) ou **coercivité** (min global). **Convexe** ($f''\geq0$) ⇒ tout point critique est un min **global** ; **concave** ($f''\leq0$) ⇒ un max **global**.
