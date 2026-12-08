# Chapitre 10 · Fonctions de ℝ dans ℝ — Dérivabilité

> Mathématiques 1 · N. Blacher · TSE
>
> **Format : méthode Cornell.** Colonne de gauche = question à se poser (cache la droite pour t'interroger), droite = réponse du cours, résumé en bas. 💡 = intuition (ajout hors slides).

**Convention** : $f:I\to\mathbb R$ avec $I$ un **intervalle** non vide et non réduit à un point.

💡 **Motivation** : la continuité dit « pas de saut ». La dérivée dit **comment** la fonction varie. Même une fonction continue peut ne pas avoir de « pente » partout ($|x|$ en 0).

## 1. Définitions

| ❓ Question | 📝 Réponse |
|---|---|
| **Taux d'accroissement ?** | $\dfrac{f(b)-f(a)}{b-a}$, ou avec $h=b-a$ : $\dfrac{f(a+h)-f(a)}{h}$. |
| **Dérivable en $x_0$ ?** | $\dfrac{f(x)-f(x_0)}{x-x_0}$ admet une limite **finie** quand $x\to x_0$. Cette limite est $f'(x_0)$. |
| **Version avec $h$ ?** | $f'(x_0)=\ell$ ⇔ $\lim_{h\to0,\,h\neq0}\dfrac{f(x_0+h)-f(x_0)}{h}=\ell$. |
| **Dérivable sur $I$ ?** | Dérivable en chaque point de $I$. |
| **Ensemble de dérivabilité ?** | $\tilde I=\lbrace x\in I : f$ dérivable en $x\rbrace$. Fonction dérivée : $f':\tilde I\to\mathbb R$. |
| **Tangente en $x_0$ ?** | $\boxed{y=f'(x_0)(x-x_0)+f(x_0)}$ : la droite qui « touche » $G_f$ en $(x_0,f(x_0))$, de pente $f'(x_0)$. Ex. $x^2$ en 3 : $y=6x-9$. |
| **Dérivable ⇒ continue ?** | ✅ Oui. ❌ La **réciproque est fausse** : $|x|$ et $\sqrt x$ sont continues mais **pas dérivables en 0**. Dérivable est **plus fort** que continu. |

> [!NOTE]
> **À connaître** : $(x^n)'=nx^{n-1}$ · $(\sqrt x)'=\frac1{2\sqrt x}$ (dérivable sur $\mathbb R_+^*$ seulement) · $(\frac1x)'=-\frac1{x^2}$ sur $\mathbb R^*$ · $(e^x)'=e^x$ · $(\ln x)'=\frac1x$ · $(x^\alpha)'=\alpha x^{\alpha-1}$ sur $\mathbb R_+^*$.

## 2. Opérations

| ❓ Question | 📝 Réponse |
|---|---|
| **Somme, multiple ?** | $(\lambda f)'=\lambda f'$, $(f+g)'=f'+g'$. |
| **Produit ?** | $(fg)'=f'g+fg'$. |
| **Inverse ?** | $\left(\frac1g\right)'=-\dfrac{g'}{g^2}$, là où $g\neq0$. |
| **Quotient ?** | $\left(\frac fg\right)'=\dfrac{f'g-fg'}{g^2}$, là où $g\neq0$. |
| **Composée (règle de la chaîne) ?** | $f(I)\subset J$ : $(g\circ f)'(x_0)=f'(x_0)\cdot g'(f(x_0))$, soit $\boxed{(g\circ f)'=f'\times(g'\circ f)}$. 💡 Pentes multipliées : $f$ ressemble à sa tangente, $g$ aussi. |
| **Réciproque ?** | $f$ continue injective, dérivable en $x_0$ avec $f'(x_0)\neq0$ ⇒ $f^{-1}$ dérivable en $y_0=f(x_0)$ et $(f^{-1})'(y_0)=\dfrac1{f'(f^{-1}(y_0))}$. Sur $I$ : $(f^{-1})'=\dfrac1{f'\circ f^{-1}}$ si $f'$ ne s'annule pas. |

## 3. Dérivée et sens de variation

> [!IMPORTANT]
> $f$ dérivable sur un **intervalle** $I$ :
> - $f$ constante ⇔ $f'=0$ sur $I$
> - $f$ croissante ⇔ $f'\geq0$ sur $I$ · $f$ décroissante ⇔ $f'\leq0$ sur $I$
> - $f'>0$ sur $I$ ⇒ $f$ **strictement** croissante ($f'<0$ ⇒ strictement décroissante)

| ❓ Question | 📝 Réponse |
|---|---|
| **Strictement croissante ⇒ $f'>0$ ?** | ❌ Faux : $x^3$ est strictement croissante mais $f'(0)=0$. |
| **Caractérisation exacte ?** | $f$ strictement croissante ⇔ $f'\geq0$ **et** $f'$ n'est nulle sur **aucun** sous-intervalle ouvert non vide $]a,b[$. Idem pour décroissante avec $f'\leq0$. |
| **Piège de l'union d'intervalles ?** | ⚠️ Ces résultats exigent un **intervalle**. $f=x$ sur $[0,1]$, $x-2$ sur $[2,3]$ : $f'=1>0$ partout mais $f(1)=1>f(2)=0$, donc pas croissante. (Même piège que $\frac1x$ sur $\mathbb R^*$.) |
| **D'où ça vient ?** | Du théorème des accroissements finis (**hors programme**) : un taux d'accroissement positif partout ⇔ $f'\geq0$. |

## 4. Dérivées successives et classes

| ❓ Question | 📝 Réponse |
|---|---|
| **$f^{(n)}$ ?** | $f^{(0)}=f$ et $f^{(k+1)}=(f^{(k)})'$ si $f^{(k)}$ est dérivable. $f$ est **$n$ fois dérivable** si $f^{(n)}$ existe. |
| **$\mathcal D^n(I)$ ?** | Fonctions $n$ fois dérivables sur $I$. Stable par $\lambda f$, $f+g$ (avec $(f+g)^{(n)}=f^{(n)}+g^{(n)}$), $fg$, et $\frac fg$ si $g\neq0$. |
| **Classe $\mathcal C^n$ ?** | $f$ $n$ fois dérivable **et** $f^{(n)}$ continue. $\mathcal C^\infty$ : $\mathcal C^n$ pour tout $n$. Ex. $\exp\in\mathcal C^\infty(\mathbb R)$. |
| **Lien $\mathcal C^n$ / $\mathcal D^n$ ?** | $\mathcal C^n\subset\mathcal D^n$ (✅). Réciproque fausse en général. |
| **Dérivable une fois, pas deux ?** | $f=x^2$ si $x\geq0$, $-x^2$ si $x<0$ : $f'=2|x|$, continue mais pas dérivable en 0. Donc $f\in\mathcal C^1(\mathbb R)$, $f\in\mathcal D^1$ mais $f\notin\mathcal D^2$. |

---

## 🔁 Vrai / faux du cours

| Affirmation | | Pourquoi |
|---|:-:|---|
| Dérivable en $x_0$ ⇒ continue en $x_0$ | ✅ | théorème |
| Continue ⇒ dérivable | ❌ | $|x|$, $\sqrt x$ en 0 |
| $\sqrt x$ est dérivable sur $\mathbb R_+$ | ❌ | seulement sur $\mathbb R_+^*$ |
| Strictement croissante ⇒ $f'>0$ partout | ❌ | $x^3$ en 0 |
| $f'>0$ sur un domaine ⇒ $f$ croissante | ❌ | si le domaine n'est pas un intervalle |
| $f\in\mathcal C^n(I)$ ⇒ $f\in\mathcal D^n(I)$ | ✅ | définition |
| $\exp\in\mathcal C^\infty(\mathbb R)$ | ✅ | $\exp^{(n)}=\exp$ |

<details>
<summary>✏️ Exemples corrigés du cours</summary>

- **$x^2$** : $\frac{x^2-x_0^2}{x-x_0}=x+x_0\to2x_0$, donc $f'(x_0)=2x_0$.
- **$|x|$ en 0** : $\frac{|h|}{h}\to1$ en $0^+$ et $\to-1$ en $0^-$. Limites différentes ⇒ **pas dérivable** en 0 (pourtant continue).
- **$\frac1x$** : $g=\mathrm{Id}$, $g'=1$, donc $(\frac1g)'=-\frac{g'}{g^2}=-\frac1{x^2}$ sur $\mathbb R^*$.
- **$\ln$ par la réciproque** : $f=\exp$, injective et continue, $J=f(\mathbb R)=\mathbb R_+^*$, $f^{-1}=\ln$, $f'=\exp$ ne s'annule pas. Donc $\ln'(y)=\frac1{\exp(\ln y)}=\frac1y$.
- **$x^\alpha$ par la chaîne** : $x^\alpha=e^{\alpha\ln x}$, donc $h'(x)=\frac\alpha x\,e^{\alpha\ln x}=\frac\alpha x x^\alpha=\alpha x^{\alpha-1}$ sur $\mathbb R_+^*$.
- **$x^3$** : strictement croissante, mais $f'(x)=3x^2$ s'annule en 0 (seulement en un point, pas sur un intervalle).
</details>

---

> [!IMPORTANT]
> **📌 Résumé.** $f'(x_0)$ est la limite **finie** du taux d'accroissement, c'est-à-dire la pente de la tangente $y=f'(x_0)(x-x_0)+f(x_0)$. Dérivable ⇒ continue, pas l'inverse ($|x|$, $\sqrt x$). On dérive avec les **opérations**, la **chaîne** $(g\circ f)'=f'\cdot g'\circ f$ et la **réciproque** $(f^{-1})'=\frac1{f'\circ f^{-1}}$. Sur un **intervalle**, le signe de $f'$ donne les variations. $f'>0$ ⇒ strictement croissante, mais pas la réciproque ($x^3$). $\mathcal C^n$ = $n$ fois dérivable avec $f^{(n)}$ continue.
