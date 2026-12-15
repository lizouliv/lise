---
{"dg-publish":true,"permalink":"/references/sujet/","ctime":"2026-12-03T21:26:06.182+01:00","mtime":"2026-12-15T16:26:21.417+01:00","dg-note-properties":{"date created":"2026-12-03, 21 25","date modified":"2026-12-15, 13 06","sector":"[[References]]","semester":null,"class":null,"form":"[[References/Sujet]]","part":null,"tags":[]}}
---


# Sujet

> [!info] Répertoire centralisé des sujets, annales et contrôles continus (L2 AES — S3)
> Cette note et sa base `[[Sujet.base]]` centralisent tous les sujets d'examen, contrôles continus, annales et QCM (images regroupées dans `Attachments/` et PDF dans `Drive/Lise/S3/`), avec leurs transcriptions, images sources et corrigés détaillés.


```base
views:
  - type: table
    name: Sujets
    filters:
      and:
        - form == link("Sujet")
        - '!file.inFolder("References")'
    order:
      - file.name
      - class
      - semester
      - date created
    sort:
      - property: class
        direction: ASC
      - property: file.name
        direction: ASC
    columnSize:
      file.name: 450
  - type: table
    name: Tous les sujets et annales
    filters:
      and:
        - '!file.inFolder("References")'
        - '!file.inFolder("Lexis 360")'
        - or:
            - form == link("Sujet")
            - form == "Sujet"
            - form == "Annales"
            - form == link("Annales")
            - file.name.contains("partiel")
            - file.name.contains("Partiel")
            - file.name.contains("prépa CT")
            - file.name.contains("Correction CC")
    order:
      - file.name
      - class
      - form
      - semester
      - file.path
    sort:
      - property: class
        direction: ASC
      - property: file.name
        direction: ASC
    columnSize:
      file.name: 420
  - type: table
    name: Fichiers sources (Images & PDF)
    filters:
      or:
        - and:
            - file.inFolder("Attachments")
            - file.ext == "jpg"
        - file.inFolder("Drive/Lise/S3/Comptabilité/6 - Entrainement aux partiels")
        - file.inFolder("Drive/Lise/S3/Droit penal/Sujets")
        - file.inFolder("Drive/Lise/S3/Droit du travail/Sujets")
    order:
      - file.name
      - file.ext
      - file.path
    sort:
      - property: file.path
        direction: ASC
      - property: file.name
        direction: ASC
    columnSize:
      file.name: 350

```


---

## Mes épreuves L2 AES S3 (2026–2027)

| Date | Matière | Épreuve | Note / Statut | Fiche Sujet & Corrigé | Fichiers sources (`Attachments/`) |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **23 nov. 2026** | **[[References/Fiscal\|Fiscal]]** | Galop d'essai (1h00) | Archivé + corrigé | [[Sujet - Galop d'essai Fiscalité des entreprises 23 nov. 2026\|Sujet - Galop d'essai Fiscalité des entreprises 23 nov. 2026]] *(corrigé : [[Correction CC Fiscalité 2026\|Correction CC Fiscalité 2026]])* | `sujet cc fisca 2026.jpg` |
| **4 déc. 2026** | **[[References/Travail\|Travail]]** | Contrôle continu (1h00 — M. Thiberge) | Archivé + corrigé | [[Sujet - CC Droit du travail 4 déc. 2026 (Rémi & André - M. Thiberge)\|Sujet - CC Droit du travail 4 déc. 2026 (Rémi & André - M. Thiberge)]] | `20261204_161623.jpg` |
| **14 déc. 2026** | **[[References/Travail\|Travail]]** | Partiel Session 1 (2h00 — M. Thiberge) | Passé (`~14,5–17/20`) | [[Sujet - Partiel Droit du travail 14 déc. 2026 (South Park - M. Thiberge)\|Sujet - Partiel Droit du travail 14 déc. 2026 (South Park - M. Thiberge)]] | `partiel droit du travail 14 dec 2026.jpg` |

---

## Annales et sujets d'entraînement (2019–2025)

| Matière | Fiches Sujets & Corrigés | Ressources / Prépas complémentaires | Fichiers sources bruts (`Attachments/` & PDF `Drive/`) |
| :--- | :--- | :--- | :--- |
| **[[References/Comptabilité générale\|Comptabilité générale]]** | [[Sujet - CC Comptabilité Générale 14 nov. 2025 (Mme Le Garrec)\|Sujet - CC Comptabilité Générale 14 nov. 2025 (Mme Le Garrec)]]<br>[[Sujet - Partiel Comptabilité Générale déc. 2024 (M. Schmitt)\|Sujet - Partiel Comptabilité Générale déc. 2024 (M. Schmitt)]] | [[Drive/Josepha/S3/comptabilité générale/partiel L2S3 dec 2024\|Partiel déc. 2024 (transcription)]] · [[Reprise révisions CC Compta\|Reprise révisions CC Compta]] | `compta 1.jpg`, `compta 2.jpg`, `partiel L2S3 dec 2024.pdf`, `20261203_150540.jpg`, `20261203_150636.jpg`, `20261203_150642.jpg`, `20261203_150548.jpg` |
| **[[References/Travail\|Travail]]** | [[Sujet - Partiel Droit du travail 18 déc. 2025 (Cogip - M. Thiberge)\|Sujet - Partiel Droit du travail 18 déc. 2025 (Cogip - M. Thiberge)]]<br>[[Sujet - Cas pratique Droit du travail (Pizza Bunga)\|Sujet - Cas pratique Droit du travail (Pizza Bunga)]] | [[Drive/Lise/S3/Droit du travail/Sujets/Boost Annales M. Thiberge - Corrigés & Sujets Types\|Boost Annales M. Thiberge - Corrigés & Sujets Types]] | `droit du travail 1.jpg`, `droit du travail wtf.jpg` |
| **[[References/Pénal\|Pénal]]** | [[Sujet - Partiel Droit pénal 2025-2026 (M. Jacopin)\|Sujet - Partiel Droit pénal 2025-2026 (M. Jacopin)]]<br>[[Sujet - Prépa examen Droit pénal (M. Jacopin)\|Sujet - Prépa examen Droit pénal (M. Jacopin)]]<br>[[Sujet - CC Droit pénal général 2019-2020 (Mme Cerf)\|Sujet - CC Droit pénal général 2019-2020 (Mme Cerf)]] | [[PLAN DE COURS - Droit pénal\|PLAN DE COURS - Droit pénal]] · [[Droit pénal - méthodo\|Droit pénal - méthodo]] | `droit penal.jpg`, `L2 AES pénal prépa examen.pdf`, `CC Pénal S3 2019-2020.pdf` |
| **[[References/Fiscal\|Fiscal]]** | [[Sujet - Partiel Fiscalité des entreprises 16 déc. 2025 (M. Lamulle)\|Sujet - Partiel Fiscalité des entreprises 16 déc. 2025 (M. Lamulle)]]<br>[[Sujet - CC Fiscalité des entreprises 19 nov. 2025\|Sujet - CC Fiscalité des entreprises 19 nov. 2025]] | [[Correction CC Fiscalité 2026\|Correction CC Fiscalité 2026]] · [[Entraînement Fiscalité - BIC, IS, IR\|Entraînement Fiscalité - BIC, IS, IR]] | `fisca 1 .jpg`, `fisca 2.jpg`, `fisca 3.jpg`, `fisca wtf.jpg`, `sujet cc fisca 2026.jpg` |
| **[[References/GRH\|GRH]]** | [[Sujet - Partiel GRH 2025-2026 (M. Detalle)\|Sujet - Partiel GRH 2025-2026 (M. Detalle)]] | [[GRH - Plan\|GRH - Plan]] · [[Partie 1 - La gestion des ressources humaines\|Partie 1 - La gestion des ressources humaines]] | `grh.jpg` |
| **[[References/Micro\|Micro]]** | [[Sujet - Partiel Microéconomie de la production 2025-2026 (M. Danau)\|Sujet - Partiel Microéconomie de la production 2025-2026 (M. Danau)]] | [[prépa CT microéconomie\|prépa CT microéconomie]] · [[Microéconomie de la production -Méthodo\|Microéconomie de la production -Méthodo]] | `micro 3.jpg`, `micro 4.jpg`, `micro 2.jpg`, `micro 1.jpg` |
| **[[References/CCPE\|CCPE]]** | [[Sujet - Partiel CCPE 2022 (Exemple QCM)\|Sujet - Partiel CCPE 2022 (Exemple QCM)]] | [[Méthodo - CCPE\|Méthodo - CCPE]] · [[Introduction générale\|Introduction générale]] · [[Karl Marx et la Révolution Marginaliste\|Karl Marx et la Révolution Marginaliste]] | `CCPE L2 AES partiel exemple.pdf` |
