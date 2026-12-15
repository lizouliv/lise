---
{"dg-publish":true,"permalink":"/references/in-olivum/","tags":["gardenEntry"],"ctime":"2026-10-05T11:20:39.560+02:00","mtime":"2026-11-26T18:27:59.672+01:00","dg-note-properties":{"date created":"2026-10-05, 11 20","date modified":"2026-11-04, 10 53","sector":"[[References]]","semester":null,"class":null,"form":null,"part":null,"tags":["gardenEntry"]}}
---


# In Olivum


```base
views:
  - type: cards
    name: S3
    filters:
      and:
        - semester == link("S3")
        - sector == link("In Olivum")
    sort:
      - property: file.ctime
        direction: ASC
    cardSize: 240
    imageAspectRatio: 0.55
    image: note.cover
  - type: cards
    name: S4
    filters:
      and:
        - sector == link("In Olivum")
        - or:
            - semester == link("S4")
            - file.hasTag("S4")
    sort:
      - property: file.name
        direction: ASC
    cardSize: 240
    imageAspectRatio: 0.55
    image: note.cover

```

