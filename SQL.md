---
title: "Fiche SQL"
date: 2026-12-01
draft: false
---
 
# Interroger une base de données
 
```sql
SELECT nom, prenom
FROM etudiant
WHERE classe = 'SIO1'
ORDER BY nom;
```
 
## Ce que je sais faire
 
- [x] Écrire un SELECT
- [x] Filtrer avec WHERE
- [ ] Faire une jointure
 
## De la page à la base
 
```mermaid
flowchart LR
    A[Formulaire] --> B[Script PHP]
    B --> C[Base de données]
```