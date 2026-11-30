---
{"dg-publish":true,"permalink":"/competences-numeriques-td-2/","ctime":"2026-11-27T11:53:51.531+01:00","mtime":"2026-11-27T14:16:24.844+01:00","dg-note-properties":{"date created":"2026-11-27, 11 53","date modified":"2026-11-27, 14 16","sector":"[[References/AES]]","semester":"[[References/S3]]","class":"[[References/Compétences numériques]]","form":"[[References/TD]]","part":"[[References/2]]"}}
---


# TD 2 : Traitement de texte — Audit de copie et mise en forme structurée (Semaine 10 / TD-TT-5)

[[TD-TT-5.pdf|TD-TT-5.pdf]]
[[modele.pdf|modele.pdf]]

## Livrables prêts à l'emploi (`Attachments/TD2 Livrables/`)
- **Document ODT conforme (6 pages) :** [[CopiePrénomNom.odt\|CopiePrénomNom.odt]] *(renommer `PrénomNom` avec vos prénom et nom avant dépôt)*
- **Document PDF exporté (6 pages) :** [[CopiePrénomNom.pdf\|CopiePrénomNom.pdf]]
- **Archive ZIP finale à déposer :** [[TD_Semaine10_TT5_Rendu.zip\|TD_Semaine10_TT5_Rendu.zip]] *(contenant `CopiePrénomNom.odt` et `CopiePrénomNom.pdf`)*
- **Fichiers sources du sujet archivés :** [[CopiePaulOchon.odt\|CopiePaulOchon.odt]], [[texteDDH.txt\|texteDDH.txt]], [[TD-TT-5.pdf\|TD-TT-5.pdf]], [[modele.pdf\|modele.pdf]]

---

# Partie I : Audit et évaluation de la copie de Paul Ochon

### Exercice 1 : Commentaire détaillé du travail réalisé par Paul Ochon
- **Catégorie :** Audit documentaire et critique méthodologique (`CopiePaulOchon.odt`)

> [!abstract] Énoncé synthétique
> Le sujet (`TD-TT-5.pdf`) présente la copie fictive (issue d'un réel devoir d'étudiant) intitulée [[CopiePaulOchon.odt\|CopiePaulOchon.odt]], censée répondre aux 10 consignes d'un contrôle continu de traitement de texte reproduisant [[modele.pdf\|modele.pdf]] à partir du texte brut [[texteDDH.txt\|texteDDH.txt]]. Il est demandé d'analyser et de commenter le travail réalisé par Paul.
>
> **Problématique posée :** Dans quelle mesure la copie [[CopiePaulOchon.odt\|CopiePaulOchon.odt]] respecte-t-elle la séparation entre contenu et mise en forme ainsi que les consignes techniques du contrôle ?

#### Résolution
1. **Étape 1 - Identification des hypothèses :**
   - L'inspection XML de [[CopiePaulOchon.odt\|CopiePaulOchon.odt]] (`content.xml`, `styles.xml`, `meta.xml`) et son rendu PDF révèlent que le fichier a été produit en `6 min 08 s` sous LibreOffice `7.0.3.1` (`PT6M8S`, `1` seul cycle d'édition) selon une logique purement visuelle (" bricolage " par formatage direct) à l'opposé de la méthode structurée attendue (voir [[Compétences numériques TD 1\|Compétences numériques TD 1]]).
   - Le document comporte `193` éléments `<text:p>` (dont `101` paragraphes vides), **`0` balise de titre** (`<text:h>`), **`0` table des matières dynamique** (`<text:table-of-content>`), **`0` liste numérotée** (`<text:list>`) et **`0` pied de page** (`<style:footer>`).
2. **Étape 2 - Déroulé de l'argumentation :**
   - **Style `Corps de texte` (`Text body`) non généralisé :** Seuls `9` paragraphes de la page 1 héritent de `Text body` (`P6` à `P9`). Dès le saut de page manuel (`P1`), les `183` paragraphes des pages 2 à 7 utilisent le style `Standard` avec des surcharges manuelles de taille (`13 pt` puis `14 pt` à partir des articles 10–12), provoquant un débordement sur **7 pages** au lieu de **6**.
   - **Style `Titre principal` (`Title`) dévoyé :** Le style `Title` est bien appliqué au paragraphe `P10`, mais sa mise en forme n'est pas définie dans le style : Paul a appliqué un surlignage bleu (`#bcd8f6`) en formatage direct sur le paragraphe et sur `4` paragraphes vides suivants (`P6`), une taille directe `40 pt` (`T1`), sans double bordure noire, sans ombre portée grise ni marge inférieure adaptée.
   - **Absence totale de styles de titres et de table des matières automatique :** `Préambule` et `Article premier` à `Article 30` sont de simples paragraphes `Standard` mis en gras manuellement (`16 pt` puis `14 pt`). Deux styles de caractères parasites ont même été créés par erreur (`corps de text` à `40 pt` avec bordures et `Sans nom1` à `14 pt` avec bordure gauche, générant un trait vertical parasite devant `|Préambule`, `|Article premier` et après `Article 11|`). La table des matières (`P[6]`) a été copiée-collée ou tapée en texte brut avec des points saisis à la main en un seul bloc sans colonnes.
   - **Numérotation en dur et altérations du texte source :** Aucun style `Numérotation 1` n'est utilisé : les `1.`, `2.`, `3.` restent tapés en dur. Pis, le titre **`Article 7` a été effacé** par erreur sur la page 3 lors de l'insertion manuelle de `2/7`, les alinéas `1.` et `2.` de l'article 11 sont fusionnés avec une virgule finale (`commis,`), et `Préambule`, `Article 25` et `Article 29` sont tranchés en plein milieu de phrase.
   - **Pied de page bricolé dans le corps du texte :** Paul n'a appliqué ni le style de page `Première page`, ni activé de pied de page. Il a saisi à la main `"dans Texte issus "` (faute d'orthographe), une URL tronquée sans `l` final (`…/index.htm`) suivie de `" 1/                       1/7"` au milieu du Préambule, puis `2/7` à `7/7` directement dans le flux du texte (avec `34` retours à la ligne vides sur la page 7 pour pousser `7/7` en bas de page).
   - **Rendu incomplet :** Aucune version PDF n'a été générée.
3. **Étape 3 - Résultat final et vérification :**
   - **Bilan critique :** Malgré le respect formel du nom de fichier `.odt` (`CopiePaulOchon.odt`) et la présence des premiers mots attendus, la copie échoue sur la quasi-totalité des compétences évaluées : elle est non maintenable, typographiquement incohérente, tronquée (`Article 7` absent, URL cassée) et non conforme au modèle.

> [!check]- Remarques méthodologiques et pièges à éviter
> - **Signe révélateur du " tout manuel " :** L'affichage des marques de formatage (`Ctrl + F10`) et l'ouverture du panneau `Styles` (`F11` $\rightarrow$ *Styles appliqués*) trahissent immédiatement une copie bricolée : accumulation de lignes vides (`¶`), espaces multiples (`···`), tabulations manuelles et taille de police changeant en cours de document.
> - **Ne jamais copier-coller depuis le PDF modèle :** Le bloc `P7` de Paul (points de suite collés sur une seule ligne) montre typiquement les dégâts d'un copier-coller brut depuis [[modele.pdf\|modele.pdf]].

---

### Exercice 2 : Grille de notation imaginée et évaluation de la copie de Paul
- **Catégorie :** Évaluation critériée — Construction d'un barème sur `20` points et notation commentée

> [!abstract] Énoncé synthétique
> Imaginer une grille de notation cohérente avec les consignes de [[TD-TT-5.pdf\|TD-TT-5.pdf]] et évaluer le travail rendu par Paul Ochon dans [[CopiePaulOchon.odt\|CopiePaulOchon.odt]].
>
> **Problématique posée :** Quelle grille de notation pondérée permet d'évaluer objectivement les compétences de traitement de texte demandées et quelle note obtient Paul Ochon ?

#### Résolution
1. **Étape 1 - Identification des hypothèses :**
   - Le contrôle évalue `10` opérations techniques précises (nommage et livraison, importation du texte, styles de paragraphes, hiérarchie de titres, table des matières sur 2 colonnes issue du modèle, numérotation des alinéas, styles de page, pieds de page conditionnels et dynamiques, personnalisation du style `Titre principal`, export PDF).
   - Une grille pertinente sur **`20 points`** pondère davantage les compétences structurantes (styles, numérotation, styles de page et champs automatiques) que la simple présence du fichier.
2. **Étape 2 - Déroulé de l'argumentation :**
   - **Grille de notation appliquée à [[CopiePaulOchon.odt\|CopiePaulOchon.odt]] :**

| Critère évalué (lien avec le sujet) | Barème | Note de Paul | Justification factuelle |
| :--- | :---: | :---: | :--- |
| **1. Nommage et livrables** (`CopiePrénomNom.odt` + version PDF) | `2,0` | **`1,0`** | `.odt` nommé correctement (`CopiePaulOchon.odt`), mais **aucun export PDF** fourni (`-1`). |
| **2. Fidélité du texte brut importé** (`texteDDH.txt`, intégrité du contenu) | `1,5` | **`0,5`** | Texte globalement présent, mais **`Article 7` supprimé**, Préambule/Art. 25/Art. 29 coupés par faux pieds de page, Art. 11 altéré. |
| **3. Application du style `Corps de texte`** à l'ensemble du document | `2,0` | **`0,25`** | Appliqué uniquement sur la page 1 (`9` paragraphes) ; `183` paragraphes des p. 2–7 restent en `Standard` avec tailles forcées (`13–14 pt`). |
| **4. Style `Titre principal`** appliqué et modifié selon [[modele.pdf\|modele.pdf]] (fond, double bordure, ombre, police) | `2,5` | **`0,5`** | Style `Titre principal` appliqué sur `P10`, mais surlignage bleu direct + `4` lignes vides bleues, `40 pt` direct, pas de bordure double ni d'ombre. |
| **5. Styles de titres (`Titre 1`)** appliqués à `Préambule` et aux 30 articles | `2,5` | **`0,0`** | `0` titre structuré (`<text:h>`) : formatage direct en `Standard` avec changement de taille en cours de route (`16 pt` $\rightarrow$ `14 pt`) et trait parasite `Sans nom1`. |
| **6. Table des matières automatique en 2 colonnes** (fidélité au modèle) | `2,5` | **`0,0`** | Aucune table générée : simple bloc de texte collé manuellement sans colonnes ni numéros de page dynamiques. |
| **7. Style de numérotation (`Numérotation 1`)** à la place des numéros d'alinéas | `2,0` | **`0,0`** | Aucune liste structurée (`<text:list>`) ; numéros `1.`, `2.`, `3.` laissés en dur et fusionnés à l'art. 11. |
| **8. Style de page `Première page`** appliqué et chaîné au style par défaut | `1,5` | **`0,0`** | Un seul style de page `Standard` sur les 7 pages ; saut de page manuel brutal au milieu du Préambule. |
| **9. Pied de page de la `Première page`** (mention exacte + lien UN cliquable) | `1,5` | **`0,0`** | Saisi dans le corps du texte (pas dans un pied de page), faute `"Texte issus"` et lien tronqué (`index.htm`). |
| **10. Pagination dynamique `N°page/Nombre de page`** alignée à droite sur toutes les pages | `2,0` | **`0,0`** | Aucun champ automatique (`PageNumber` / `PageCount`) : numéros tapés à la main dans le texte avec `34` paragraphes vides p. 7 (résultat faux sur 7 pages). |
| **TOTAL** | **`20,0`** | **`2,25 / 20`** | *(ou **`2,5 / 20`** par arrondi au quart/demi-point supérieur)* |

3. **Étape 3 - Résultat final et vérification :**
   - Paul Ochon obtient **`2,25 / 20`** (arrondi pédagogique possible à `2,5 / 20`). Les rares points obtenus récompensent uniquement la création du fichier `.odt` sous le bon nom et l'application nominale du style `Titre principal` sur le premier paragraphe, tandis que toutes les fonctionnalités automatiques (styles, listes, TOC, pieds de page, champs) sont inexistantes.

> [!check]- Remarques méthodologiques et pièges à éviter
> - **Toujours distinguer le fond visuel de l'ingénierie documentaire :** Une copie qui "ressemble de loin" à un document mis en forme ne mérite pas la moyenne si la structure XML/styles est absente : en contrôle de compétences numériques (type PIX), l'examinateur vérifie `F11`, le Navigateur (`F5`) et les champs (`Ctrl + F9`).

---

# Partie II : Reprise à zéro et création de la copie conforme

### Exercice 3 : Initialisation, collage du texte brut et application du style `Corps de texte`
- **Catégorie :** Manipulation LibreOffice Writer — Séparation contenu / forme et nettoyage du texte brut

> [!abstract] Énoncé synthétique
> Reprendre le travail à zéro à partir de [[texteDDH.txt\|texteDDH.txt]] : créer le fichier `CopiePrénomNom.odt`, y coller le texte brut, ajouter le titre principal `"Déclaration Universelle des Droits de l'Homme"`, nettoyer les lignes vides et appliquer le style `Corps de texte` à l'ensemble du document.
>
> **Problématique posée :** Comment importer proprement [[texteDDH.txt\|texteDDH.txt]] et poser la base uniforme en `Corps de texte` sans conserver de sauts de ligne vides ni d'héritage `Standard` ?

#### Résolution
1. **Étape 1 - Identification des hypothèses :**
   - Le fichier source [[texteDDH.txt\|texteDDH.txt]] (encodé en `Windows-1252` / `cp1252`, `156` lignes) contient `Préambule` (`9` alinéas), `Article premier` et `Article 2` à `Article 30` séparés par des lignes vides, sans le titre principal du document.
   - Les marges de [[modele.pdf\|modele.pdf]] correspondent aux marges par défaut A4 de LibreOffice Writer (`2 cm` sur les 4 côtés), avec corps en `Times New Roman 12 pt`, interligne simple (`100%`) et espacement sous paragraphe de `0,212 cm` (`6 pt`).
2. **Étape 2 - Déroulé de l'argumentation :**
   - **Création et importation :** Créer un document Writer vierge et l'enregistrer immédiatement sous `CopiePrénomNom.odt`. Ouvrir [[texteDDH.txt\|texteDDH.txt]], copier tout (`Ctrl + A` $\rightarrow$ `Ctrl + C`), puis coller en **texte non formaté** (`Ctrl + Maj + Alt + V`).
   - **Ajout du titre et suppression des paragraphes vides :** Saisir en toute première ligne `Déclaration Universelle` puis `Maj + Entrée` (retour à la ligne forcé, sans changer de paragraphe) et `des Droits de l'Homme` afin de reproduire exactement la césure centrée sur deux lignes du modèle. Supprimer toutes les lignes vides entre les articles et les paragraphes (`Ctrl + H` avec expressions régulières `^$` $\rightarrow$ vide).
   - **Stratégie du continuum (`Corps de texte`) :** Sélectionner tout le document (`Ctrl + A`) et appliquer le style de paragraphe **`Corps de texte`** (*Text body*) dans le panneau `Styles` (`F11`). Vérifier ou régler ses propriétés : police `Times New Roman`, `12 pt`, langue `Français (France)`, aligné à gauche, interligne `Simple` (`100%`), espacement sous le paragraphe `0,21 cm`.
3. **Étape 3 - Résultat final et vérification :**
   - L'ensemble du document repose désormais exclusivement sur `Corps de texte` sans aucun paragraphe en `Standard` ni ligne vide superflue.

> [!check]- Remarques méthodologiques et pièges à éviter
> - **Encodage du fichier `.txt` :** Si [[texteDDH.txt\|texteDDH.txt]] est ouvert avec un éditeur configuré par défaut en UTF-8 sans détection automatique, les accents (`Préambule`, `é`, `à`) risquent d'apparaître corrompus ; toujours sélectionner l'encodage `Europe occidentale (Windows-1252 / ISO-8859-1)` lors de l'ouverture ou de l'importation.
> - **Saut de ligne vs nouveau paragraphe :** Utiliser `Maj + Entrée` (et non `Entrée`) pour couper le titre principal en deux lignes tout en conservant un unique paragraphe doté d'une seule bordure et d'un seul arrière-plan.

---

### Exercice 4 : Hiérarchisation des titres, numérotation des alinéas et table des matières sur 2 colonnes
- **Catégorie :** Structuration logique — `Titre principal`, `Titre 1`, `Numérotation 1` et `Index`

> [!abstract] Énoncé synthétique
> Appliquer le style `Titre principal` au premier paragraphe, les styles de niveau de titre (`Titre 1`) à `Préambule` et aux 30 articles, remplacer les numéros saisis en dur (`1.`, `2.`…) par le style de liste `Numérotation 1`, puis insérer la table des matières automatique en 2 colonnes conforme à [[modele.pdf\|modele.pdf]].
>
> **Problématique posée :** Comment configurer la hiérarchie, les listes numérotées et une table des matières sur 2 colonnes fidèle au modèle ?

#### Résolution
1. **Étape 1 - Identification des hypothèses :**
   - Dans [[modele.pdf\|modele.pdf]], `Préambule`, `Article premier` et `Article 2` à `Article 30` apparaissent tous comme signets PDF de niveau 1 (`Arial Bold 18,2 pt`, soit la taille par défaut `130%` de `Titre 1` héritant de `Titre` à `14 pt`).
   - Quatorze articles (`2, 11, 13, 14, 15, 16, 17, 20, 21, 23, 25, 26, 27, 29`) comportent des alinéas numérotés (`1.`, `2.`, `3.`, `4.`) présentant un retrait suspendu exact de `0,5 cm` (numéro à `0 cm` de la marge, texte et retour à la ligne alignés à `0,5 cm`).
2. **Étape 2 - Déroulé de l'argumentation :**
   - **Style `Titre principal` et `Titre 1` :** Placer le curseur sur `Déclaration Universelle / des Droits de l'Homme` et appliquer **`Titre principal`**. Appliquer **`Titre 1`** à `Préambule`, `Article premier` et `Article 2` à `Article 30` (vérifier que le style parent `Titre` utilise `Arial` et que `Titre 1` est en `Arial Bold 18,2 pt` avec `Conserver avec le paragraphe suivant` activé).
   - **Style de numérotation (`Numérotation 1`) :** Dans les 14 articles à alinéas, effacer les préfixes saisis en dur (`1. `, `2. `, `3. `, `4. `), sélectionner les alinéas concernés et leur appliquer le style de liste **`Numérotation 1`** (onglet *Styles de liste* dans `F11`). Paramétrer le niveau 1 de `Numérotation 1` : `Aligné à : 0 cm`, `Suivi par : Tabulation`, `Taquet de tabulation à : 0,5 cm`, `Retrait à : 0,5 cm` (et recommencer la numérotation à `1` au début de chaque nouvel article via `Format > Puces et numérotation > Recommencer la numérotation`).
   - **Table des matières en 2 colonnes :** Placer le curseur juste sous le titre principal. Soit saisir `Table des matières` en style `Titre de table des matières` (`Arial Bold 16 pt`) puis insérer `Insertion > Table des matières et index > Table des matières…` sans titre interne avec l'onglet **Colonnes** réglé sur **`2` colonnes** (espacement `0,7 cm`, ligne de séparation noire `0,75 pt` à `100%`), soit paramétrer directement les 2 colonnes dans le dialogue d'index. Vérifier que le style `Table des matières niveau 1` utilise `Times New Roman 12 pt` avec points de suite jusqu'à la marge de colonne (`8,15 cm`).
3. **Étape 3 - Résultat final et vérification :**
   - Le Navigateur (`F5`) liste exactement les `31` entrées (`Préambule` + `30` articles), les `14` séries d'alinéas s'alignent au demi-centimètre en conservant le style `Corps de texte`, et la table des matières répartit proprement `Préambule`–`Article 15` à gauche et `Article 16`–`Article 30` à droite.

> [!check]- Remarques méthodologiques et pièges à éviter
> - **Ne pas oublier de supprimer les numéros en dur :** Appliquer `Numérotation 1` sans effacer `1. `, `2. ` produit une double numérotation disgracieuse (`1. 1. Chacun…`).
> - **Redémarrage du compteur :** Sans réinitialisation à chaque article (`text:continue-numbering="false"`), l'article 11 poursuivrait à `3.` au lieu de repartir à `1.`.

---

### Exercice 5 : Styles de page, pieds de page, personnalisation du `Titre principal` et export final
- **Catégorie :** Pagination conditionnelle, personnalisation graphique de style et livraison PDF/ZIP

> [!abstract] Énoncé synthétique
> Appliquer le style de page `Première page`, configurer son pied de page avec la mention de source UN, insérer la pagination `N°page/Nombre de page` alignée à droite sur toutes les pages, modifier le style `Titre principal` pour reproduire le modèle et exporter les livrables finaux.
>
> **Problématique posée :** Comment automatiser la différence de pied de page entre la page 1 et les pages suivantes, reproduire exactement l'encadré du titre par le style, et vérifier la conformité du rendu final ?

#### Résolution
1. **Étape 1 - Identification des hypothèses :**
   - La page 1 doit afficher en bas à gauche `"Texte issu de http://www.un.org/fr/universal-declaration-human-rights/index.html"` (avec lien actif) et `1/6` à droite, tandis que les pages 2 à 6 ne doivent afficher que `2/6` à `6/6` à droite.
   - L'encadré du titre de [[modele.pdf\|modele.pdf]] présente : police `Arial Bold 28 pt` centrée, fond bleu clair `#cfe7f5` (`RGB 207, 231, 245`), bordure noire double (`~2,55 pt`), marge interne `0,25 cm`, ombre portée grise `#808080` en bas à droite (`0,18 cm`), et un espacement inférieur suffisant (`~3,2 cm`) pour que `Table des matières` et les `5` premiers paragraphes du `Préambule` tiennent sur la page 1.
2. **Étape 2 - Déroulé de l'argumentation :**
   - **Styles de page et enchaînement :** Placer le curseur sur la page 1, ouvrir `F11` $\rightarrow$ *Styles de page* et double-cliquer sur **`Première page`** (`First Page`). Vérifier dans `Première page > Onglet Gérer` que son *Style de suite* est bien **`Style de page par défaut`** (`Standard`), et activer le pied de page (`Onglet Pied de page > Activer`) sur **les deux styles de page** (marges uniformes de `2 cm`).
   - **Pieds de page et tabulation droite (`17 cm`) :** Dans le style de paragraphe `Pied de page` (`Footer`), fixer un taquet de tabulation droite à `17 cm` (largeur utile `21 - 2 - 2 = 17 cm`).
     - *Page 1 (`Première page`) :* Saisir `Texte issu de http://www.un.org/fr/universal-declaration-human-rights/index.html` (veiller à l'orthographe exacte demandée `Texte issu de` sans `s`), appuyer sur `Tab`, puis insérer `Insertion > Champ > Numéro de page`, saisir `/`, et `Insertion > Champ > Nombre de pages`.
     - *Pages 2+ (`Style de page par défaut`) :* Dans le pied de page de la page 2, appuyer sur `Tab` (ou aligner à droite) et insérer `Numéro de page` `/` `Nombre de pages`.
   - **Modification du style `Titre principal` (`F11` > Modifier) :**
     - *Police / Alignement :* `Arial`, `Gras`, `28 pt`, `Centré`.
     - *Arrière-plan :* Couleur `#cfe7f5`.
     - *Bordures :* 4 côtés actifs, style **Double**, noir `#000000`, largeur `2,55 pt`, espacement au texte `0,25 cm`, **Ombre** en bas à droite gris `#808080` distance `0,18 cm`.
     - *Retraits et espacements :* Espacement au-dessus `0,42 cm`, espacement en dessous `3,20 cm`.
   - **Actualisation, export PDF et archive ZIP :** Lancer `Outils > Actualiser > Tout actualiser` (et vérifier que tous les numéros de la table des matières correspondent aux pages `1` à `6`), exporter via `Fichier > Exporter au format PDF…` vers [[CopiePrénomNom.pdf\|CopiePrénomNom.pdf]], puis compresser [[CopiePrénomNom.odt\|CopiePrénomNom.odt]] et [[CopiePrénomNom.pdf\|CopiePrénomNom.pdf]] dans [[TD_Semaine10_TT5_Rendu.zip\|TD_Semaine10_TT5_Rendu.zip]].
3. **Étape 3 - Résultat final et vérification :**
   - Le contrôle visuel page par page de [[CopiePrénomNom.pdf\|CopiePrénomNom.pdf]] confirme un document exact de **6 pages (`1/6` à `6/6`)**, avec les `5` premiers paragraphes du Préambule sur la page 1, une table des matières en 2 colonnes exacte (`Préambule` p. 1, `Art. 1–6` p. 2, `Art. 7–14` p. 3, `Art. 15–21` p. 4, `Art. 22–26` p. 5, `Art. 27–30` p. 6), des alinéas alignés en `Numérotation 1` et des pieds de page strictement conformes aux consignes.

> [!check]- Remarques méthodologiques et pièges à éviter
> - **Ne jamais modifier le texte directement pour créer l'encadré :** Un surlignage de caractères colore uniquement les lettres (comme chez Paul Ochon), alors que la propriété *Arrière-plan* du style de paragraphe colore toute la boîte délimitée par les bordures.
> - **Actualiser l'index après le réglage de l'espacement du titre :** Comme la modification de `Titre principal` (notamment son espacement inférieur et sa bordure) déplace le début des articles, il faut impérativement effectuer un `Clic droit > Mettre à jour l'index` sur la table des matières avant d'exporter le PDF final.
