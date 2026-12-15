---
{"dg-publish":true,"permalink":"/script-ti-83-comptabilite-generale/","ctime":"2026-11-23T18:19:16.548+01:00","mtime":"2026-12-15T16:26:21.375+01:00","dg-note-properties":{"date created":"2026-11-23, 18 19","date modified":"2026-12-15, 13 45","sector":"[[References/AES]]","semester":"[[References/S3]]","class":"[[References/Comptabilité générale]]","form":"[[References/TD]]","part":null}}
---


# Script TI-83 Premium CE (sans Python) : `COMPTA.8xp`

Programme TI-Basic tout-en-un (**`13 665 octets`**, compilé nativement pour **TI-83 Premium CE sans Python**), conçu spécialement pour le **Contrôle Terminal de B. Schmitt (`LAE317T`)** en complément de LibreOffice Writer (`.odt`) : [[Plan de révision CT - Comptabilité générale 2026\|Plan de révision CT - Comptabilité générale 2026]], [[Sujet - Partiel Comptabilité Générale déc. 2024 (M. Schmitt)\|Sujet - Partiel Comptabilité Générale déc. 2024 (M. Schmitt)]], [[Comptabilité financière\|Comptabilité financière]], [[Compta - Séance TD 2\|Compta - Séance TD 2]], [[Compta - Séance TD 3\|Compta - Séance TD 3]].

> [!tip] Fichiers générés et prêts à transférer
> - **Fichier binaire `.8xp` (à envoyer à la calculatrice) :** [[Attachments/COMPTA TI-83/COMPTA.8xp|COMPTA.8xp]]
> - **Code source TI-Basic lisible :** [[Attachments/COMPTA TI-83/COMPTA_source_TI_Basic.txt|COMPTA_source_TI_Basic.txt]]

---

## 1. Installation sur la TI-83 Premium CE

1. Ouvrir **TI Connect CE** sur ordinateur et brancher la calculatrice en USB.
2. Aller dans l'onglet **Explorateur de calculatrice** (icône de dossiers à gauche).
3. Glisser-déposer `Attachments/COMPTA TI-83/COMPTA.8xp` dans la fenêtre de **TI Connect CE** (destination : **RAM**, pour l'exécuter directement).
4. Sur la calculatrice : `prgm` $\rightarrow$ sélectionner **`COMPTA`** $\rightarrow$ `entrer` deux fois.

> [!note] Réflexes clavier sur TI-83 Premium CE (en français)
> - Les instructions binaires s'affichent automatiquement en français (`EffÉcr`, `Si`, `Alors`, `Menu(`, `arrondi(`, etc.).
> - Chaque champ `Input` accepte les expressions (tu peux taper directement `25480+7596` pour additionner plusieurs montants sans quitter le programme !).
> - Sur une valeur négative saisie à la main (ex. variation `-13000` dans `5.3`), toujours utiliser la touche **`(-)`** en bas du clavier (pas la soustraction `−`).
> - L'affichage par grille `Output(` (`26 × 10`) affiche tout un tableau sans faire défiler l'écran : appuie sur **`entrer`** pour passer à la page suivante ou revenir au menu.

---

## 2. Détail complet des 6 menus (`COMPTA`)

### `1` : Facture & `Net → Brut` (`Lbl 10` à `17`)
- **`1:FACTURE DE DOIT` (`Lbl 11`) :** Saisie soit par lignes (`Qté × PU HT`), soit directement par Brut HT, puis `Remise 1 %`, `Remise 2 %` (en cascade), `Escompte %`, `Port HT`, `TVA %`, et `Acompte TTC`. Affiche sur 2 écrans toute la facture de doit complète (`Brut`, `Rem 1`, `Rem 2`, `Net com.`, `Escompte`, `Net fin.`, `Port HT`, `Total HT`, `TVA`, `TTC`, `Acompte`, `Net à payer`) + en bonus le **HT et TTC sans escompte** (utile quand l'escompte est conditionnel *"sous huitaine"* !).
- **`2:REMONTER NET->BRUT` (`Lbl 12`) :** Pour les factures à trous (ex. *Cardonnel `25/11`*, *Blanc `6.3`*) à partir de 4 entrées au choix :
  - `1:NET COM` (`Lbl 14`) $\rightarrow$ retrouve `Brut HT`, `Rem 1`, `Rem 2`.
  - `2:NET FIN` (`Lbl 15`) $\rightarrow$ retrouve `Net com.`, `Escompte`, `Brut HT`.
  - `3:TTC FINAL` (`Lbl 16`) $\rightarrow$ retrouve `Total HT`, `TVA`, `Net fin.`, `Net com.`, `Brut HT`.
  - `4:MNT REDUC -> BRUT` (`Lbl 17`) $\rightarrow$ retrouve la base et le brut avant réduction quand seul le montant d'une remise ou d'un escompte est donné (*Ballet*, *Cachemaille*).
- **`3:CONVERSION HT<->TTC` (`Lbl 13`) :** Conversion rapide dans les deux sens à taux libre (`20 %`, `10 %`, `5,5 %`, `2,1 %`).

### `2` : Emprunts — 3 modes & `164` (`Lbl 20` à `25`)
- **`1:ANNUITES CONSTANTES` (`Lbl 21`) :** Calcule `Annuité a`, `Total échéances`, `Total intérêts`, puis affiche chaque échéance (`Cap deb`, `Int 661`, `Amo 164`, `Ann 512`, `Cap fin` ajusté à `0,00` à la dernière ligne + rappel `D 164/661 | C 512`).
- **`2:AMORT. CONSTANT` (`Lbl 22`) :** `A = C / n`, récapitulatif et tableau complet échéance par échéance.
- **`3:IN FINE` (`Lbl 23`) :** Intérêts annuels constants, dernière annuité `C + I`, total des intérêts et schémas d'écritures.
- **`4:AMORT=ANN-INT (JEB)` (`Lbl 24`) :** Quand le sujet donne *"échéance totale `X` dont `Y` d'intérêts"* (piège *JEB `31/10`*), calcule directement `D 164 = X - Y`, `D 661 = Y`, `C 512 = X`.
- **`5:SOUSCRIPTION 164` (`Lbl 25`) :** À partir du capital emprunté, des frais de dossier HT et du taux de TVA, affiche l'écriture exacte (`D 512`, `D 627`, `D 44566` / `C 164`).

### `3` : TVA / CA3 / Acompte (`Lbl 30` à `32`)
- **`1:DECLARATION TVA CA3` (`Lbl 31`) :** Au choix par **bases HT** (*JEB Annexe B*, *Dunoy*) ou par **soldes `445x`** (*Laloze*), avec crédit antérieur `44567`. Calcule `TVA à décaisser (44551)` ou `Crédit à reporter (44567)` et affiche toute l'écriture de liquidation.
- **`2:CALCUL ACOMPTE + TVA` (`Lbl 32`) :** Calcule l'acompte TTC à partir du HT ou TTC (ou décompose un acompte TTC donné) en donnant `Base HT` et `TVA 4458` + les écritures Client (`4091`/`238`) et Vendeur (`4191`) avec rappel règle CM (`4458`).

### `4` : Écritures CM de B. Schmitt (`Lbl 40` à `45`)
- **`1:ACHAT / VENTE (B/S)` (`Lbl 41`) :** Gère Achat vs Vente, Bien vs **Prestation de service** (bascule automatiquement la TVA à crédit en **`4458`** !), `R1`/`R2`, port (`608/624` vs `7085`), escompte comptant (`765`/`665`), acompte TTC et TVA déjà régularisée.
- **`2:IMMOBILISATION + VT` (`Lbl 42`) :** Intègre automatiquement les frais de livraison/mise en service HT dans le **`21xx`**, sépare la **carte grise (`6354`) hors TVA**, impute l'acompte `238` + TVA `4458`, bascule en **TTC sans TVA déductible** pour un **véhicule de tourisme (`VT`)**, et alerte si `< 500 € HT` (charge `606`).
- **`3:AVOIR RRR / ESCOMPTE` (`Lbl 43`) :** Calcule HT, TVA et TTC depuis une base HT ou TTC (RRR/retour `609`/`709` ou escompte `765`/`665` avec `4097`/`4197`).
- **`4:CREDIT-BAIL / TITRES` (`Lbl 44`) :** Redevance `612` + dépôt `275` + rappel levée d'option ; ou acquisition de **titres `261` (participation) vs `503` (VMP)** avec frais `622/627` et TVA sur frais uniquement.
- **`5:PAIE / ACOMPTE SAL` (`Lbl 45`) :** Affiche sur 2 écrans les **5 écritures complètes du bulletin de paie** (`641/421`, `421/431+437`, `645+633/431`, `645/437`, `421/512`) + l'écriture d'acompte salarié (`425/512`).

### `5` : Contrôles & Synthèse (`Lbl 50` à `53`)
- **`1:VERIF EQUILIBRE D=C` (`Lbl 51`) :** Saisie en boucle des débits puis crédits (`0` pour terminer) $\rightarrow$ vérifie `Total Débit = Total Crédit` avant de valider ton `.odt`.
- **`2:SENS D/C D UN COMPTE` (`Lbl 52`) :** Saisis n'importe quel n° de compte (`1` à `7`, y compris `609`, `709`, `4091/4097`, `4191/4197`, `425`, `4456x`, `4457x`, `129`, `28..59`) + hausse/baisse $\rightarrow$ `DEBIT` / `CREDIT` + `BILAN` / `RESULTAT`.
- **`3:VARIATION STOCKS` (`Lbl 53`) :** `SI - SF`, stockage/déstockage et coût d'achat des marchandises vendues.

### `6` : Mémos & Pièges B. Schmitt (`Lbl 60` à `63`)
- **`1:PLAN COMPTES CM` (`Lbl 61`) :** 3 écrans compacts des numéros à 3/4/5 chiffres attendus au CT.
- **`2:JUSTIFS TYPE Q4 (CM)` (`Lbl 62`) :** Modèles express de justification (`4091` vs `238`, `4458` service, `< 500 HT`, simple commande = prudence, VT TTC, carte grise `6354`).
- **`3:10 PIEGES B. SCHMITT` (`Lbl 63`) :** Checklist express des 10 points de vigilance avant de rendre ton fichier `.odt`.
