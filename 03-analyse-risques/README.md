# 03 — Analyse de risques

## Titre

**Analyse de risques — matrice probabilité × impact et plan de contrôles ISO 27001.**

## Objectif

Démontrer que tu sais passer d'une menace à un **score**, puis à un **contrôle** : c'est le cœur du métier GRC.

## Méthode

1. **Identifier l'actif** à protéger (données, process, système).
2. **Identifier la menace** et sa cause (interne, externe, accidentelle).
3. **Noter la probabilité** P de 1 à 4.
4. **Noter l'impact** I de 1 à 4.
5. **Calculer le score** : `P × I` (échelle 1 à 16).
6. **Qualifier le niveau** : 1-4 faible, 5-8 moyen, 9-12 élevé, 13-16 critique.
7. **Relier à un contrôle** de l'Annexe A ISO 27001 et prévoir un plan de remédiation.

> Un risque sans contrôle n'est pas une analyse : c'est une inquiétude.

## Comment faire

1. Lire [`matrice-risques.md`](matrice-risques.md) pour comprendre l'échelle.
2. Copier [`template.csv`](template.csv) en `analyse-risques-v1.csv`.
3. Remplir **10 risques** cohérents avec ton cas fictif (reprendre les `TRT-xxx` du livrable 02).
4. Pour chaque risque, indiquer le contrôle **existant** et le contrôle **à ajouter**.
5. Attribuer un responsable (rôle, pas de nom) et une échéance.
6. Classer par score décroissant et rédiger une **synthèse de 10 lignes** :
   - les 3 risques prioritaires,
   - les contrôles manquants,
   - le calendrier proposé.

## Livrable attendu

- `analyse-risques-v1.csv` — 10 risques scorés.
- `synthese-risques.md` — 3 priorités et plan d'action.

## Checklist de validation

- [ ] 10 risques avec cause et actif identifiés
- [ ] Probabilité et impact renseignés (1-4)
- [ ] Score calculé et niveau qualifié
- [ ] Contrôle ISO 27001 associé (référence Annexe A)
- [ ] Responsable = rôle, pas une personne nommée
- [ ] Échéance datée
- [ ] Synthèse de 10 lignes maximum

## Ressources

- ISO/IEC 27001 Annexe A — contrôles : https://www.iso.org/standard/27001
- ISO 27005 — gestion des risques : https://www.iso.org/standard/75173.html
- EBIOS RM (ANSSI) : https://www.anssi.fr

---

[← Retour au sommaire](../README.md)
