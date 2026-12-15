---
{"dg-publish":true,"permalink":"/chapitre-4-le-modele-is-lm-et-la-politique-economique/","tags":["AP/S2/macro","CM","éco","AP/S2"],"ctime":"2026-03-18T12:19:14.000+01:00","mtime":"2026-12-15T16:26:21.329+01:00","dg-note-properties":{"tags":["AP/S2/macro","CM","éco","AP/S2"],"class":"[[References/Macroéconomie]]","sector":"[[References/AES]]","semester":"[[References/S2]]","form":"[[References/CM]]","part":null,"date created":"2026-03-18, 12 19","date modified":"2026-10-05, 12 31"}}
---


# <font color="#9bbb59">Chapitre 4 - Le Modèle IS-LM et la Politique économique</font>

## <font color="#9bbb59">§1 - L'équilibre sur le marché des Biens et des Services</font>

> [!summary] Mettre en relation le marché des biens et des services et le marché de la monnaie
> - Grâce au **taux d'intérêt**

On introduit une fonction d'investissement :

$$ I(r) = Io - \alpha \times r$$  
$Io =$ Investissement maximal de l'économie  
$\alpha =$ Sensibilité de l'investissement au taux d'intérêt  
$r =$ Taux d'intérêt (unique) exprimé en coefficient $10\% \leftarrow r = 0,1$

<u>Exemple</u> : $Io = 2500$ et $\alpha = 10000$

$$ \begin{aligned} &I(r) = 2500 - 10000 \times r \\\\
&I(r=10 \%) = 2500 - 10000 \times 0,1 = 2500 - 1000 = 1500 \\
&I(r=20 \%) = 2500 - 10000 \times 0,2 = 2500 - 2000 = 500 \end{aligned}$$

![[Screenshot 2026-03-26 at 16.23.32.png\|Screenshot 2026-03-26 at 16.23.32.png]]


**Sur le marché des Biens et Services**

$$\begin{aligned} &Y = C + I + G \\
&Y = Co + cY^d + Io - \alpha \times r + \overline{G} \\
&Y = Co + c(Y- \overline{T}) + Io - \alpha \times r + \overline{G} \\
&Y = Co + cY - c\overline{T} + Io - \alpha \times r + \overline{G} \\
Y-c&Y = Co + Io + \overline{G} - c\overline{T} - \alpha \times r \end{aligned}$$

> [!abstract]
> $$Y^* = \frac{Co + Io + \overline{G} - c\overline{T}}{1-c} - \frac{\alpha}{1-c} \times r {}$$

- Une équation et deux inconnues : $Y$ et $r$ 
  
- Le Revenu national qui assure l'équilibre sur le marché des Biens et Services dépend **du taux d'intérêt**

- Les couples $(Y, r)$ qui assurent l'équilibre sur le marché des Biens et Services constitue la **courbe $IS$** 

![[Screenshot 2026-03-26 at 16.27.58.png\|Screenshot 2026-03-26 at 16.27.58.png]]


<u>Exemple</u> : 

$C = 100+0,75Y^d$
$I= 1500 - 10000 \times r$
$\overline G = 400$
$\overline T = 400$

*Équation de la courbe IS ?*

$$\begin{aligned} &Y^* = \frac{100 + 1500 + 400 - 0,75 \times 400}{1-0,75} - \frac{10000}{1-0,75} \times  r \\

&Y^* = \frac {1700}{0,25} - 40000 \times r \\\\

&Y^* = 6800 - 40000 \times r \end{aligned}$$

![[Screenshot 2026-03-26 at 16.28.06.png\|Screenshot 2026-03-26 at 16.28.06.png]]


- On suppose que $r = 10 \%$

$Y^* = 6800 - 40000 \times 0,1 = 2800$

Le point $A = (2800 ; 10 \%) ∈ IS$

**Vérifions qu'il y a une équilibre sur le marché des Biens et des Services**

$$ \begin{aligned} C &= 100 + 0,75 \times (2800 - 400) \\
&= 100 + 0,75  \times 2400 \\
&= 100+ 1800 \\
&= 1900 \\\\
I &= 1500 - 10000 \times 0,1 \\
&= 1500 - 1000 \\
&= 500\\\\
\overline{G} &= 400\\\\
C+I+G &= 1900 + 500 + 400 = 2800 = Y^{*}\\\\
&\Rightarrow Demande = Offre \end{aligned}$$


*Que se passerait-il si on avait $r=10 \%$ et $Y = 2500$ ?*

Point $B = (2500, 10\%) ∉ IS$

⇒ Pas d'équilibre sur le marché des Biens et des Services

On vérifie :

$$\begin{aligned} Demande = 2575 > Offre = 2500 \begin{cases} C &= 100 + 0,75 \times (250 - 400) \\
&= 100 + 1575 \\
&= 1675 \\
I &= 1500 - 10000 \times 0,1 \\
&= 500 \\
\overline{G} &= 400 \end{cases}\end{aligned}$$

Au point B, et en tous les points situés à gauche (ou en dessous) de la droite $IS$, la Demande de biens et services est excédentaire.

*Que peut-il se passer ? Trois hypothèses :* 
--- start-multi-column: ID_8oqs
```column-settings
Number of Columns: 3
Largest Column: standard
```

1. Puisque l'offre est insuffisante, les entreprises vont augmenter leur production ⇒ Vers A

--- column-break ---

2. Puisque l'offre est insuffisante, les entreprises vont augmenter leur production ⇒ Vers A

--- column-break ---

3. Un peu des 2
  
--- end-multi-column

> [!warning] Remarque
> L'épargne vaut : 
> 
> $S = Y - \overline{T} - C = 2500 - 400 - 1675 = 425$
> 
> $425 \Rightarrow$ Capacité de financement
> $I = 500 \Rightarrow$ Besoin de financement
> $\overline{T} - \overline{G} = 0$
> 
> ⇒ Les besoins de financement > Capacités de financement
> 
> ⇒ Pour rétablir l'équilibre sur le marché financier : 
> - Il faut limiter les besoins de financement $\Rightarrow \uparrow r$
> - Il faut susciter des capacités de financement $\Rightarrow \uparrow Y$
> 


**On ne sait pas exactement vers quel équilibre (point sur $IS$) on aboutira, ni combien de temps cela prendra**

- Et si $Y = 2800$ et $r= 12\%$ 

⇒ Le point $C = (2800; 12\%)$ ∉ $IS$


<u>De manière symétrique</u> : 

$$Demande = 2600 < Offre = 2800 \begin{aligned} \begin{cases} C &=100 \times 0,75 \times (2800 - 400) \\
&= 1900 \\\\
I &= 1500 - 10000 \times 0,12 \\
&= 1500 - 1200 \\
&= 300 \\\\
\overline{G} &= 400 \end{cases} \end{aligned}$$

L'offre de Biens et Services est excédentaire

Le retour à l'équilibre peut se faire, selon 3 hypothèses :
--- start-multi-column: ID_sqqm
```column-settings
Number of Columns: 3
Largest Column: standard
```

1. Les entreprises vont diminuer leur production : $Y \downarrow$

--- column-break ---

2. Le taux d'intérêt va diminuer (cela va faire ↗︎ la demande)

--- column-break ---

3. Un peu les 2

--- end-multi-column

> [!warning] Remarque
> Le taux d'intérêt qui n'est pas fixé sur le marché des Biens et des Services a une influence importante sur l'équilibre du Marché des Biens et des Services


## <font color="#9bbb59">§2- Les effets de la politiques économiques sur la courbe IS</font>

On suppose que $\overline{G'} = 450$ (au lieu de $400$)

$$\begin{aligned} &Y^* = \frac{100 + 1500 + 450 - 0,75 \times 400}{1-0,75} - \frac{10000}{1-0,75} \times  r \\

&Y^* = \frac {1750}{0,25} - 40000 \times r \\\\

&Y^* = 7000 - 40000 \times r \end{aligned}$$

> [!tip] Remarque
> $7000 = 6800 + \frac{50}{0,25} = 6800 + 200$

On retrouve la trace de l'effet multiplicateur vu au chapitre 6

![[Screenshot 2026-03-26 at 16.28.22.png\|Screenshot 2026-03-26 at 16.28.22.png]]

Avec $IS'$ : si $r = 10 \%$

$Y' = 7000 - 40000 \times 0,1 = 3000$

Le passage de $A = B$ correspond à la relance liée à un déficit budgétaire comme on l'a vu dans le chapitre 6

**Une relance budgétaire se traduit par un déplacement de la courbe $IS$ vers la droite**


## <font color="#9bbb59">§3- Comment se fixe le taux d'intérêt</font>

> [!abstract]
> Le taux d'intérêt est la variable qui permet l'ajustement de l'Offre et de la Demande de monnaie

**Définition** La monnaie désigne l'ensemble des moyens de paiement disponible dans l'économie

- **Moyen de transaction** (évite le troc)
- **Réserve de valeur**
- Certaines ont un **pouvoir libératoire** général (monnaie officielle)

Dans notre modèle, **deux moyens** de détenir notre richesse :

1. Sous forme de **monnaie** (fiduciaire / billets)
2. Sous forme de **bons du trésor**
   
> [!abstract] Bons du trésor
> **Emprunts d'État** :
> - Durée de vie supposée **infinie**
> - Taux d'intérêt nominal
> - Valeur nominale

<u>Par exemple</u> : 

$V = 1000 \text{€}, r = 10\%$

Tout les ans, le porteur reçoit : 
$0,1 \times 1000 = 100 \text{€}$ ⇦ Le coupon

⇒ Bons du trésor **cessibles** (on peut les revendre)

La revente peut donner lieu à **une plus value** (si le prix de revente $>1000 \text{€}$) ou à une **moins value** (si le prix de revente $<1000 \text{€}$)

- **Il y a donc un risque à détenir ces biens**
- Les entreprises ont également un **besoin de financement**

**L'Alternative** : 

1. Garder la monnaie
	- Aucun revenu
	- Aucun risque

2. Placer en actifs
	- Revenus (coupons)
	- Risque de moins value

### <font color="#9bbb59">L'offre et la demande de monnaie</font>

**L'offre de monnaie** est fixée par l'État $$M^s = \overline{M}$$
**La demande de monnaie** provient des ménages, à **deux motifs** : 

1. **Motif de transaction**, pour faire les paiements de consommation
	- Si $Y$ ↗︎ alors la demande de monnaie ↗︎

2. **Motif de spéculation**
	- Détenir des billets **ne rapporte rien**
	  
- Si on pense qu'il y a une possibilité de faire **une plus value** avec les bons du trésor, on va moins détenir **moins de monnaie** pour acheter des bons du trésor

- Si on pense que le risque est élevé de faire une **moins-value**, alors on va chercher à **détenir de** **la monnaie**


*Qu'est ce qui provoque le changement de prix de revente d'un bon du trésor ?*

<u>Exemple </u> : À la date 1, l'État émet un bon du trésor d'une **valeur nominale** $V = 1000 \text{€}$ et d'un **taux nominal** de $5\% / an$

- Valeur du coupon : $50 \text{€}$ ⇦ **J'achète**

Plus tard, j'envisage de **revendre** ce bon du trésor.

Le bon est en **concurrence** avec les **nouveaux bons** du trésor émis par l'État dont le **taux nominal** peut avoir **changé**

Supposons que le **taux actuel** (au moment de la revente) est de $10 \%$ 

- Un acheteur peut obtenir un titre rémunéré à $10 \%$ ou **mon** bon du trésor qui rapporte $50 \text{€}$ 

*Lequel va-t-il choisir ?*

Cela dépend de mon **prix de revente**

- Si je fixe $P = \frac {50}{0,1} = 500 \text{€}$ 

- L'acheteur est **indifférent**, car il paye $500 \text{€}$ pour obtenir $50 \text{€} / an \Rightarrow 10 \%\;d'intérêt$ 

- Donc si j'essaie de le vendre **plus de** $500 \text{€}$, aucun acheteur ne sera intéressé. Cela correspondrait à une **rémunération inférieure à** $10 \%$ 

**De manière symétrique** : Si au moment de la revente, l'État propose une rémunération à $2 \%$ par an, le bien que je détiens a **une valeur de revente** $= \frac {50}{0,02} = 2500$ 

**Conclusion** : 

1. Si le taux d'intérêt **baisse**, les bons du trésor **prennent de la valeur** et on fait une **plus value**
2. Si le taux d'intérêt **augmente**, les bons du trésor **perdent de la valeur**


**Problème :** Je ne sais pas ce qui va se passer (**problème d'anticipation**)

**Si j'anticipe une ↗︎ du taux d'intérêt** :

- Les bons du trésor vont **perdre de leur valeur**
- Je **n'achète pas** de bons du trésor : je **garde** ma monnaie
- Je **revends** les bons du trésor : j'en **demande** en plus
- **La demande de monnaie sera forte**

*Pourquoi cette anticipation ?* **Le taux actuel est faible**

**Si j'anticipe une ↘︎ du taux d'intérêt** : 

- Les bons du trésor vont **prendre de la valeur**
- **J'achète** des bons du trésor : je **me débarrasse** de ma monnaie
- Je ne **revends pas** les bons du trésor : je **ne cherche pas** à en obtenir plus
- **La demande de monnaie sera faible**
  
*Pourquoi cette anticipation ?* **Le taux actuel est fort**

**Conclusion générale** : La **demande** de monnaie (au motif de spéculation) **diminue** quand **$r$ ↗︎**


### <font color="#9bbb59">L'Équilibre sur le marché de la monnaie</font>

$$ Offre = Demande $$
$$M^S = M^D$$

$$\begin{aligned} \overline{M} &= m_0 + m_1 Y - m_2 \times r \\\\
m_1 Y &= \overline{M} - m_0 + m_2 \times r \\\\ 
Y &= \frac{\overline{M}-m_0}{m_1} + \frac{m_2}{m_1} \times r \Leftarrow Courbe\; LM \end{aligned}$$

> [!info]
> $m_0$ : demande de la monnaie autonomie
> $m_1 Y$ : motif de transaction
> $m_2 \times r$ : motif de spéculation


![[Screenshot 2026-04-08 at 11.12.02.png\|Screenshot 2026-04-08 at 11.12.02.png]]

<u>Exemple</u> : 

$M^D = 200 + 0,2 Y - 2000 \times r$

$M^S = \overline{M} = 600$ 

$LM : Y = \frac{600 - 200}{0,2} + \frac{2000}{0,2} \times r = 2000 + 10000 \times r$

Si : $r = 10\% \Rightarrow Y = 2000 + 10000 \times 0,1 = 2000 + 1000 = 3000$ 

![[Screenshot 2026-04-08 at 11.12.12.png\|Screenshot 2026-04-08 at 11.12.12.png]]

$$ \begin{aligned}En\; A &: \\
M^D &= 200 + 0,2 \times 3000 - 2000 \times 0,1 \\
&= 200 + 600 - 200 \\
&= 600 = M^S \end{aligned} $$
$$\begin{aligned} En\;B &: (Y = 2200\; ; r = 10\%) \\
M^D &= 200 + 0,2 \times 2200 - 2200 \times 0,1 \\
&= 200 + 440 - 220 \\
&= 440 < M^S \end{aligned}$$
**Offre de monnaie excédentaire**


Si l'État décide de diminuer l'offre de monnaie

$$\begin{aligned} \overline{M'} &= 500 \\
(LM') : Y&= \frac{\overline{M'}-m_0}{m_1} + \frac{m_2}{m_1} \times r \\
&= \frac{500-200}{0,2} + \frac{2000}{0,2} \times r \\
&= 1500 + 1000 r \Leftarrow Déplacement\;de\;la\;courbe \end{aligned}$$

### <font color="#9bbb59">L'équilibre macro-économique</font>

On recherche l'équilibre simultané sur les deux marchés : **Équilibre IS-LM**

$$\begin{cases} &Y = 6800 - 40000 \times r\;\;(IS) \\
&Y = 2000 + 10000 \times r\;\;(LM) \end{cases}$$
$$ \begin{aligned} \Rightarrow 6800 - 4000 \times r &= 2000 + 10000 \times r \\
50000 \times r &= 4800 \end{aligned}$$
$$\begin{aligned} r^* &= 9,6\% \\
Y^* &= 6800 - 40000 \times 0,096 \\
&= 2000 + 10000 \times 0,096 \\
&= 2960 \end{aligned}$$

![[AP/Économie/Introduction à la macro-économie/Captures d'écran/Screenshot 2026-04-09 at 22.29.59.png\|AP/Économie/Introduction à la macro-économie/Captures d'écran/Screenshot 2026-04-09 at 22.29.59.png]]

<u>Vérification</u> : 
--- start-multi-column: ID_oycr
```column-settings
Number of Columns: 2
Largest Column: standard
```

**Marché des Biens et des Services** : 

$C = 100+0,75 (2960-400)$
$C = 2020$

$I= 1500 - 10000 \times 0,096$
$I = 540$

$G = 400$

$\text{Demande}\; B\&S : 2960 = Y^{*}\; ✓$

--- column-break ---

**Marché LM :** 

$M^D = 200 + 0,2 \times 2960 - 2000 \times 0,096$
$M^D = 600 = \overline{M}\; ✓$

--- end-multi-column

*Que devient la politique économique ?*

- Effet multiplicateur ?
$$\begin{aligned} \Delta Y &= \frac{1}{1-c} \; \Delta \overline{G} \\
\Delta Y &= -\frac{c}{1-c} \; \Delta \overline{T} \\
\Delta Y &= 1(\Delta \overline{G} = \Delta \overline{T}) \end{aligned}$$
⇒ Fonctionnait avec $I = I_0$ constant


> [!info] Pour rappel : 
> 
> Politique de relance budgétaire
> $\Delta \overline{G} =50$ 
> Selon le chapitre 6 : $\Delta Y = \frac{1}{1- 0,75} \times 50 = \frac{1}{0,25} \times 50 = 4 \times 50 = 200$

Si on part du niveau d'activité $Y = 2960$,
la relance budgétaire (avec déficit) devrait amener le niveau d'activité à $2960 + 200 = 3160$

**Mais dans le cadre IS-LM, ça ne marche pas**

La courbe se déplace vers la droite (à cause de $\Delta \overline{G}$)
L'équilibre macro-économique se déplace vers la droite le long de la courbe LM

> [!important] Autrement dit
> $\Rightarrow Y ↗︎ \text{et}\; r ↗︎$
> **$↳ I(r) ↘︎$** 

- **Cela limite l'augmentation de la demande de B&S**
- **Effet multiplicateur amoindri**


Nouvel équilibre économique :
$$\begin{cases} Y = 7000 - 40000 \times r \;\; (IS)\; \;(\text{avec}\; 7000 : 6800+200) \\
Y = 2000 + 10000 \times r \;\; (LM) \end{cases}$$	$$\begin{aligned} 7000 - 40000 \times r &= 2000 + 10000 \times r \\
	50000 \times r &= 5000 \\
	r^* &= 10\% \end{aligned}$$
$$\begin{aligned} Y^* &= 7000 - 40000 \times 0,1 \\
&= 2000 + 10000 \times 0,1 \\
&= 3000\,\;\text{au lieu de 3160} \end{aligned}$$

Le niveau d'activité n'augmente **que** de 40,

Il "manque" 160 ⇐ **Effet d'éviction**


*Que s'est-il passé ?*
--- start-multi-column: ID_rzt6
```column-settings
Number of Columns: 2
Largest Column: standard
```

**Sur marché B&S :**

${} C = 100 + 0,75 \times (3000-400) = 2050 {}$
$I= 1500 - 10000 \times 0,1 = 500$
$G = 400 + 50 = 450$

$\text{Demande} = 3000\;\;✓$

--- column-break ---

**Sur le marché LM :**

$M^D = 200 + 0,2 \times 3000 - 2000 \times r$
$M^D = 600\;\;✓$

--- end-multi-column

Le problème est ailleurs, sur le **Marché des capitaux** :
--- start-multi-column: ID_rft5
```column-settings
Number of Columns: 2
Largest Column: standard
```

Ex Ante (avant $\Delta G$)

${} S = 2960 - 2020 - 400 = 540 {}$
$I= 540$
$\text{Déficit budgétaire} = 0$

$S=I$

--- column-break ---

Ex Post (Après $\Delta G$)

$S = 3000 - 2050 - 400 = 550$
$I = 500$
$\text{Déficit budgétaire} = 50$

$S = I + \text{Déficit}$

--- end-multi-column

> [!tldr]
> En proposant des bons du trésor, l'État capte la capacité de financement des ménages
> 
> **⇒ Il pousse le taux d'intérêt vers le haut**
> 
> Les entreprises qui veulent également capter cette capacité de financement doivent s'aligner et également payer ce taux d'intérêt.
> 
> Et quand le taux d'intérêt ↗︎, l'Investissement diminue
> 
> **⇒ Plus l'investissement des entreprises est sensible au taux d'intérêt et plus l'effet d'éviction est fort** 


*Quelle solution ?*

**Le policy Mix**

En plus de la relance budgétaire, l'État va mener une politique monétaire en augmentant l'offre de monnaie

<u>Par exemple</u> :

$\Delta \overline{M} = 20$ 

$$ \begin{aligned} LM' &= \frac{\overline{M}+\Delta \overline{M} - m0}{m1} + \frac{m2}{m1} \times r \\
LM' &= \frac{600 + 20 - 200}{0,2} + \frac{2000}{0,2} \times r \\
LM' &= 2100 + 10000 \times r \\\\
\begin{cases} IS' &= 7000 - 40000 \times r \\
LM' &= 2100 + 10000 \times r \end{cases} \\\\
7000 - 40000 \times r &= 2100 + 10000 \times r \\
50000 \times r &= 4900 \\
r^* &= 9,8\% \\\\
Y^* &= 7000 - 4000 \times 0,098 \\
&= 2100 + 10000 \times 0,098 \\
&= 3080 > 3000 \end{aligned}$$

> [!tldr]
> Avec ces 2 politiques simultanées, on a limité l'effet d'éviction
> 
> On passe de $2960$ à $3080$
> 
> L'effet d'éviction n'est plus que de $3160 - 3080 = 80$
> 
> Au lieu de 160 si on n'avait fait que la relance budgétaire.

![[Screenshot 2026-04-09 at 22.30.15.png\|Screenshot 2026-04-09 at 22.30.15.png]]