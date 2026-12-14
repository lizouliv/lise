---
{"dg-publish":true,"permalink":"/prepa-ct-microeconomie/","ctime":"2026-12-02T15:40:20.349+01:00","mtime":"2026-12-03T19:15:39.385+01:00","dg-note-properties":{"date created":"2026-12-02, 15 41","date modified":"2026-12-03, 19 15","sector":"[[References/AES]]","semester":"[[References/S3]]","class":"[[References/Micro]]","form":"[[References/CM]]","part":null}}
---


# Préparation CT — Microéconomie de la production

> [!note]- Sources manuscrites (photos d'origine)
> ![photo_2026-12-02_15-39-53.jpg](/img/user/Attachments/photo_2026-12-02_15-39-53.jpg)
> ![photo_2026-12-02_15-39-59.jpg](/img/user/Attachments/photo_2026-12-02_15-39-59.jpg)
> ![photo_2026-12-02_15-40-03.jpg](/img/user/Attachments/photo_2026-12-02_15-40-03.jpg)

---

## Énoncé de l'exercice

> [!abstract] Données et questions
> **Données :**
> - [[Fonction de production\|Fonction de production]] : $Q(n) = 10\,n^{1/2}$ *(soit $10\sqrt{n}$)*
> - $n$ : nombre d'heures de travail
> - Salaire horaire : $s = 10\text{ €}$ $\implies$ coût de la masse salariale $= 10 \cdot n$
> - Coût fixe : $CF = 100\text{ €}$
>
> **Questions :**
> 1. Exprimer le produit marginal, montrer qu'il est décroissant.
> 2. Trouver la fonction inverse de la fonction de production.
> 3. En utilisant le résultat de la deuxième question, trouver la fonction de coût de l'entreprise.
> 4. Exprimer et montrer graphiquement le [[Coût marginal\|coût marginal]], le coût moyen de l'entreprise, le coût variable de l'entreprise, le coût fixe, le coût variable moyen et le coût fixe moyen ($Cm(q)$, $CM(q)$, $CV(q)$, $CF$, $CVM(q)$, $CFM(q)$).
> 5. Expliquer pourquoi le coût marginal est croissant et le coût moyen est en forme de " U ".
> 6. Trouver la quantité qui minimise le coût moyen de l'entreprise ($q^*$).
> 7. Montrer que la courbe du coût marginal de l'entreprise croise la courbe du coût moyen au point $q^*$ ($Cm(q^*) = CM(q^*)$). Montrer graphiquement les deux ensemble.
> 8. Trouver l'intervalle des prix qui permet à l'entreprise d'obtenir un profit.
> 9. Supposons que le prix du marché se trouve dans l'intervalle trouvé au 8), trouver la quantité produite par l'entreprise à l'optimum ($q^{**}$).
> 10. Supposons qu'il y a deux entreprises sur le marché en situation concurrentielle, quelle est la fonction d'offre sur le marché ?

---

## Correction détaillée

### 1. Produit marginal du travail et décroissance

Soit la [[Fonction de production\|Fonction de production]] $Q(n) = 10\,n^{1/2}$ (pour $n > 0$) :

1. **Produit marginal ($Q'(n)$) :**
   $$Q'(n) = 10 \cdot \frac{1}{2}\,n^{\frac{1}{2} - 1} = 5\,n^{-1/2} = \frac{5}{\sqrt{n}} > 0 \quad (\forall n > 0)$$
   La dérivée première étant strictement positive, la production totale augmente avec le nombre d'heures de travail.

2. **Décroissance du produit marginal ($Q''(n) < 0$) :**
   $$Q''(n) = \left(5\,n^{-1/2}\right)' = -\frac{1}{2} \cdot 5\,n^{-\frac{1}{2} - 1} = -\frac{5}{2}\,n^{-3/2} = -\frac{5}{2\sqrt{n^3}} < 0 \quad (\forall n > 0)$$
   Comme $Q''(n) < 0$, le produit marginal est **décroissant** : la productivité marginale du travail diminue à mesure que l'on ajoute des heures de travail (fonction de production **concave**).

---

### 2. Fonction inverse de la fonction de production $F(q)$

On effectue le changement de variable (cf. [[Production, coûts, salariés, graphes, fonctions\|Production, coûts, salariés, graphes, fonctions]]) :
- $Q(n) \to q$ *(quantité produite, devenue la variable)*
- $n \to F(q)$ *(nombre d'heures de travail nécessaires pour produire une quantité $q$)*

En substituant dans $Q(n) = 10\,n^{1/2}$ :
$$q = 10\,[F(q)]^{1/2}$$

On élève les deux membres au carré ($q \ge 0$) pour isoler $F(q)$ :
$$q^2 = 100 \cdot F(q) \implies \mathbf{F(q) = \frac{q^2}{100}}$$

---

### 3. Fonction de coût total de l'entreprise $C(q)$

En fonction du nombre d'heures de travail $n$, le coût total correspond à la masse salariale augmentée du coût fixe :
$$C(Q(n)) = s \cdot n + CF = 10\,n + 100$$

En remplaçant $n$ par la fonction inverse $F(q) = \frac{q^2}{100}$ :
$$C(q) = 10 \cdot F(q) + 100 = 10 \cdot \frac{q^2}{100} + 100 = \mathbf{\frac{q^2}{10} + 100}$$

> [!important] Interprétation et dualité Production $\leftrightarrow$ Coût
> - **Allure de $C(q)$ :** $C'(q) = \frac{q}{5} > 0$ et $C''(q) = \frac{1}{5} > 0$ ($\forall q > 0$). La fonction de coût total est **croissante et convexe** : le coût augmente de plus en plus vite avec la quantité produite.
> - **Lien avec la production :** La fonction de coût découle de la fonction de production. Parce que le **produit marginal du travail est décroissant** ($Q''(n) < 0$), il faut de plus en plus d'heures de travail pour produire chaque unité supplémentaire, ce qui rend la fonction de coût total croissante et convexe ($C''(q) > 0$).

> [!tip]- Corrections de coquilles du brouillon manuscrit (Q3)
> - Dans le cahier, l'égalité `C(q) = 10 · F(q)` omettait `+ 100` sur le membre de gauche avant de le réécrire à droite : bien penser à écrire $C(q) = 10 \cdot F(q) + 100$ dès le départ.
> - La note manuscrite évoquait " la propriété de coût marginal est décroissante " : c'est bien le **produit marginal** du travail qui est décroissant ($Q''(n) < 0$), ce qui entraîne un **coût marginal croissant** ($C''(q) > 0$).

---

### 4. Les 6 fonctions de coûts et représentations graphiques

À partir de $C(q) = \frac{q^2}{10} + 100$ (et $q > 0$ pour les coûts moyens), on note les équivalences de notation du cours : $CVM(q) = CMV(q)$ et $CFM(q) = CMF(q)$.

*(Astuce de méthode : on calcule la dérivée de chaque fonction pour justifier son sens de variation et sa courbure sur le graphique.)*

| Fonction | Formule générale | Expression pour $C(q) = \frac{q^2}{10} + 100$ | Dérivée / Variations | Forme graphique |
| :--- | :--- | :--- | :--- | :--- |
| **Coût fixe** | $CF$ | $\mathbf{CF = 100}$ | $CF'(q) = 0$ | Droite horizontale à $y = 100$ |
| **Coût variable** | $CV(q) = C(q) - CF$ | $\mathbf{CV(q) = \frac{q^2}{10}}$ | $CV'(q) = \frac{q}{5} > 0$ ; $CV''(q) = \frac{1}{5} > 0$ | Parabole croissante et convexe depuis $(0,0)$ |
| **[[Coût marginal\|Coût marginal]]** | $Cm(q) = C'(q)$ | $\mathbf{Cm(q) = \frac{q}{5}}$ | $Cm'(q) = C''(q) = \frac{1}{5} > 0$ | Droite linéaire passant par $(0,0)$, pente $\frac{1}{5}$ |
| **Coût moyen** | $CM(q) = \frac{C(q)}{q}$ | $\mathbf{CM(q) = \frac{q}{10} + \frac{100}{q}}$ | $CM'(q) = \frac{1}{10} - \frac{100}{q^2}$ ; $CM''(q) = \frac{200}{q^3} > 0$ | Courbe convexe en " U ", minimum en $q^* = 10\sqrt{10}$ |
| **Coût variable moyen** | $CVM(q) = \frac{CV(q)}{q}$ | $\mathbf{CVM(q) = \frac{q}{10}}$ | $CVM'(q) = \frac{1}{10} > 0$ ; $CVM''(q) = 0$ | Droite linéaire passant par $(0,0)$, pente $\frac{1}{10}$ |
| **Coût fixe moyen** | $CFM(q) = \frac{CF}{q}$ | $\mathbf{CFM(q) = \frac{100}{q}}$ | $CFM'(q) = -\frac{100}{q^2} < 0$ ; $CFM''(q) = \frac{200}{q^3} > 0$ | Hyperbole décroissante et convexe ($\to 0$ quand $q \to +\infty$) |

- **Précision économique sur $CM(q)$ :** Le coût moyen représente le coût qui revient à chaque unité produite, et vérifie bien $CM(q) = CVM(q) + CFM(q) = \frac{q}{10} + \frac{100}{q}$.

![prepa-ct-micro-q4-tous-couts.png](/img/user/Attachments/prepa-ct-micro-q4-tous-couts.png)

---

### 5. Pourquoi le coût marginal est croissant et le coût moyen en forme de " U " ?

1. **Pourquoi le coût marginal $Cm(q)$ est croissant :**
   En vertu de la **loi des rendements marginaux décroissants** ($Q''(n) < 0$), chaque heure de travail supplémentaire apporte une production additionnelle de plus en plus faible. Pour produire une unité de bien en plus, l'entreprise doit donc consommer toujours plus de facteur travail, ce qui renchérit le coût de la dernière unité produite : $Cm(q) = \frac{q}{5}$ croît linéairement ($Cm'(q) = \frac{1}{5} > 0$).

2. **Pourquoi le coût moyen $CM(q)$ est en forme de " U " :**
   Le coût moyen résulte de l'addition de deux forces de sens contraires :
   $$CM(q) = CVM(q) + CFM(q) = \underbrace{\frac{q}{10}}_{\text{croît}} + \underbrace{\frac{100}{q}}_{\text{décroît}}$$
   - **À faible niveau de production ($q < q^*$) :** l'étalement des coûts fixes domine. Les $100\text{ €}$ de coût fixe se répartissent sur de plus en plus d'unités, faisant chuter fortement $CFM(q) = \frac{100}{q}$, si bien que $CM(q)$ diminue.
   - **À fort niveau de production ($q > q^*$) :** la baisse du $CFM(q)$ devient marginale et ne compense plus la hausse continue du coût variable moyen ($CVM(q) = \frac{q}{10}$) due aux rendements décroissants : $CM(q)$ se met alors à croître.
   - Cette double dynamique engendre une courbe convexe ($CM''(q) = \frac{200}{q^3} > 0$) caractéristique en **forme de " U "**.

---

### 6. Quantité $q^*$ qui minimise le coût moyen (Optimum technique)

On annule la dérivée première du coût moyen pour trouver l'extremum ($q^* > 0$) :
$$CM'(q^*) = 0 \iff \frac{1}{10} - \frac{100}{(q^*)^2} = 0 \iff \frac{100}{(q^*)^2} = \frac{1}{10} \iff (q^*)^2 = 1000$$

Comme une quantité produite est positive ($q^* > 0$) :
$$\mathbf{q^* = \sqrt{1000} = 10\sqrt{10} \approx 31{,}62\text{ unités}}$$

- **Condition du second ordre (minimum) :**
  $$CM''(q^*) = \frac{200}{(q^*)^3} > 0$$
  La fonction $CM(q)$ étant convexe, $q^* = 10\sqrt{10}$ est bien le **minimum** du coût moyen (**optimum technique**).

- **Coût moyen minimal correspondant :**
  $$CM(q^*) = \frac{10\sqrt{10}}{10} + \frac{100}{10\sqrt{10}} = \sqrt{10} + \frac{10}{\sqrt{10}} = \sqrt{10} + \sqrt{10} = \mathbf{2\sqrt{10} \approx 6{,}32\text{ €}}$$

---

### 7. Intersection de $Cm(q)$ et $CM(q)$ en $q^*$ et représentation conjointe

Calculons les deux fonctions au point $q^* = 10\sqrt{10}$ :
- **Coût marginal en $q^*$ :**
  $$Cm(q^*) = \frac{q^*}{5} = \frac{10\sqrt{10}}{5} = \mathbf{2\sqrt{10} \approx 6{,}32\text{ €}}$$
- **Coût moyen en $q^*$ :**
  $$CM(q^*) = \frac{10\sqrt{10}}{10} + \frac{100}{10\sqrt{10}} = \sqrt{10} + \sqrt{10} = \mathbf{2\sqrt{10} \approx 6{,}32\text{ €}}$$

On vérifie donc exactement :
$$\mathbf{Cm(q^*) = CM(q^*) = 2\sqrt{10}}$$

La courbe du [[Coût marginal\|coût marginal]] coupe bien la courbe du coût moyen en son minimum $(q^*, CM(q^*)) = (10\sqrt{10},\ 2\sqrt{10})$ :
- Pour $q < q^*$ : $Cm(q) < CM(q)$ $\implies$ le coût moyen diminue.
- Pour $q > q^*$ : $Cm(q) > CM(q)$ $\implies$ le coût moyen augmente.

![prepa-ct-micro-q7-intersection-cm-CM.png](/img/user/Attachments/prepa-ct-micro-q7-intersection-cm-CM.png)

---

### 8. Intervalle des prix permettant à l'entreprise d'obtenir un profit

La fonction de profit de l'entreprise s'écrit (cf. [[Introduction -Microéconomie\|Introduction -Microéconomie]]) :
$$\Pi(q) = p \cdot q - C(q) = q \cdot \left(p - \frac{C(q)}{q}\right) = q \cdot \left[p - CM(q)\right]$$

Pour une quantité produite $q > 0$, l'entreprise dégage un **profit strictement positif** ($\Pi(q) > 0$) si et seulement si le prix de vente est strictement supérieur au coût moyen minimum :
$$\Pi(q) > 0 \iff p > \min_{q > 0} CM(q) = CM(q^*) = 2\sqrt{10}$$

- **Intervalle des prix recherché :**
  $$\mathbf{p \in \left]2\sqrt{10}\ ;\ +\infty\right[} \quad \text{(soit } p > 2\sqrt{10} \approx 6{,}32\text{ €)}$$
  *(Note : pour $p = 2\sqrt{10}$, on atteint le **seuil de rentabilité** où $\Pi(q^*) = 0$ ; le profit est positif ou nul sur $[2\sqrt{10}\ ;\ +\infty[$.)*

---

### 9. Quantité produite à l'optimum ($q^{**}$) pour un prix dans cet intervalle

Lorsque $p > 2\sqrt{10}$, l'entreprise choisit la quantité $q^{**}$ qui maximise son profit $\Pi(q) = p \cdot q - \left(\frac{q^2}{10} + 100\right)$ :

1. **Condition du premier ordre (CPO) :**
   $$\Pi'(q^{**}) = 0 \iff p - C'(q^{**}) = 0 \iff p = Cm(q^{**})$$
   Soit :
   $$p = \frac{q^{**}}{5} \implies \mathbf{q^{**} = 5p}$$

2. **Condition du second ordre (CSO) :**
   $$\Pi''(q) = -C''(q) = -\frac{1}{5} < 0$$
   La fonction de profit étant concave, $q^{**} = 5p$ est bien un **maximum** de profit.

3. **Cohérence avec l'intervalle de la question 8 :**
   Comme $p > 2\sqrt{10}$, on a bien $q^{**} = 5p > 10\sqrt{10} = q^*$ et un profit strictement positif :
   $$\Pi(q^{**}) = p(5p) - \left(\frac{(5p)^2}{10} + 100\right) = 5p^2 - 2{,}5p^2 - 100 = 2{,}5p^2 - 100 > 0$$

---

### 10. Fonction d'offre sur le marché avec 2 entreprises en concurrence

On considère deux entreprises identiques $i \in \{1, 2\}$ ayant chacune la fonction de coût $C_i(q_i) = \frac{q_i^2}{10} + 100$. On note $Q = q_1 + q_2$ la quantité totale offerte sur le marché.

#### A. Offre individuelle de chaque entreprise $i$
- **[[Fonction d'offre individuelle\|Fonction d'offre individuelle]] (directe) :** $O_i(p) = q_i^{**}(p) = 5p$ *(pour $p \ge 2\sqrt{10}$, soit $q_i \ge 10\sqrt{10}$ pour dégager un profit $\Pi_i \ge 0$).*
- **Fonction inverse d'offre individuelle :** $P_{oi}(q_i) = Cm_i(q_i) = \frac{q_i}{5}$.

#### B. Offre du marché par [[Agrégation horizontale\|Agrégation horizontale]] ([[La fonction d'offre agrégée\|La fonction d'offre agrégée]])

1. **Fonction d'offre directe du marché $O(p)$ :**
   En concurrence, les deux entreprises font face au **même prix $p$** : on additionne horizontalement leurs quantités offertes :
   $$O(p) = O_1(p) + O_2(p) = 5p + 5p = \mathbf{10p} \quad (\text{pour } p \ge 2\sqrt{10})$$
   *(Si l'entreprise exige un profit positif ou nul pour produire, alors $O(p) = 0$ pour $p < 2\sqrt{10}$ et $O(p) = 10p$ pour $p \ge 2\sqrt{10}$.)*

2. **Fonction inverse d'offre agrégée du marché $P_o(Q)$ :**
   - **Par inversion directe de $Q = 10p$ :**
     $$\mathbf{P_o(Q) = \frac{Q}{10}} \quad \text{soit } P_o(q_1 + q_2) = \frac{q_1 + q_2}{10} \quad (\text{pour } Q \ge 20\sqrt{10} \approx 63{,}25)$$
   - **Vérification par la méthode des points $A$ et $B$ du cours :**
     Sous la forme affine $P_o(Q) = a + bQ$ (prolongement des droites passant par l'origine) :
     - *À l'origine ($Q = 0$) :* $P_{o1}(0) = P_{o2}(0) = 0 \implies a = 0$, d'où $P_o(Q) = bQ$.
     - *À prix égal (Points $A$ et $B$) :*
       - **Point $A$** ($q_1 = 1,\ q_2 = 0$) : $P_{o1}(1) = \frac{1}{5}$.
       - **Point $B$** ($q_1 = 1,\ q_2 = 1 \implies Q = 2$ au même prix) : $P_o(2) = 2b$.
       - Égalité des prix : $P_o(2) = P_{o1}(1) \implies 2b = \frac{1}{5} \implies b = \frac{1}{10}$, donc $P_o(Q) = \frac{Q}{10}$.

![prepa-ct-micro-q10-offre-agregee.png](/img/user/Attachments/prepa-ct-micro-q10-offre-agregee.png)

---

> [!check]- Pièges fréquents à éviter au CT
> - **Oublier le coût fixe $CF$ dans $C(q)$ :** $C(q) = s \cdot F(q) + CF$ (et non $s \cdot F(q)$ seul).
> - **Confondre $Q'(n)$ et $C'(q)$ :** la loi des rendements décroissants concerne $Q''(n) < 0$ ([[Fonction de production\|produit marginal]] décroissant), ce qui entraîne un [[Coût marginal\|coût marginal]] croissant ($C''(q) > 0$).
> - **Notation $CVM$ vs $CMV$ :** le cours utilise parfois $CMV(q)$ et $CMF(q)$ tandis que certains énoncés notent $CVM(q)$ et $CFM(q)$ — il s'agit des mêmes fonctions ($\frac{CV(q)}{q}$ et $\frac{CF}{q}$).
> - **Additionner les fonctions inverses d'offre (Q10) :** ne jamais écrire $P_o(Q) = P_{o1}(q_1) + P_{o2}(q_2) = \frac{q_1+q_2}{5}$ ! On additionne les **quantités** à prix égal ($O(p) = O_1(p) + O_2(p)$), donc la pente de la courbe inverse est divisée par $2$ ($\frac{1}{10}$ au lieu de $\frac{1}{5}$).

---

## Liens associés
- [[Microéconomie - Plan\|Microéconomie - Plan]]
- [[Microéconomie de la production -Méthodo\|Microéconomie de la production -Méthodo]]
- [[Introduction -Microéconomie\|Introduction -Microéconomie]]
- [[Fonction de production\|Fonction de production]]
- [[Production, coûts, salariés, graphes, fonctions\|Production, coûts, salariés, graphes, fonctions]]
- [[Coût marginal\|Coût marginal]]
- [[Fonction d'offre individuelle\|Fonction d'offre individuelle]]
- [[La fonction d'offre agrégée\|La fonction d'offre agrégée]]
- [[Agrégation horizontale\|Agrégation horizontale]]
