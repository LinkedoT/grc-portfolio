# IAM-05 — Gouvernance IAM et contrôles GRC

## Titre

**Relier les opérations IAM aux risques, aux contrôles et aux preuves d'audit.**

## Objectif

Faire le pont entre la pratique IAM et ton orientation GRC : montrer comment une organisation peut démontrer que les accès sont approuvés, limités, revus et retirés.

## Méthode

1. Choisir cinq contrôles de gouvernance IAM : politique, identité, accès, privilèges, revue/départ.
2. Pour chacun, écrire le risque couvert et le propriétaire du contrôle.
3. Définir une preuve vérifiable et sa fréquence de revue.
4. Proposer des indicateurs de fonctionnement (KPI/KRI).
5. Identifier une faiblesse et une action d'amélioration par contrôle.

## Comment faire

1. Copier `template-controles-IAM.csv`.
2. Compléter cinq lignes minimum à partir des projets IAM-01 à IAM-04.
3. Associer les références ISO 27001 avec prudence et vérifier leur libellé dans une source officielle/licenciée avant de publier.
4. Décrire des preuves fictives (ex. extrait anonymisé de revue, procédure approuvée) sans joindre de données d'entreprise.
5. Définir trois indicateurs avec formule, cible indicative, propriétaire et fréquence.
6. Rédiger une conclusion sur les tâches répétitives automatisables et les décisions qui requièrent un responsable humain.

## Livrable attendu

- `matrice-controles-IAM-v1.csv`
- `indicateurs-et-conclusion.md`

## Checklist

- [ ] Cinq contrôles et risques associés
- [ ] Propriétaire de contrôle et fréquence définis
- [ ] Preuve d'audit explicitée
- [ ] Indicateurs mesurables, sans inventer de résultats
- [ ] Références de contrôle vérifiées avant publication
- [ ] Distinguer proposition de conception et contrôle réellement testé

## Exemple d'indicateurs

- **Taux de revues terminées** = revues terminées à l'échéance / revues prévues.
- **Délai de désactivation** = temps entre événement de départ et confirmation de désactivation.
- **Accès temporaires expirés** = accès temporaires retirés à la date prévue / accès temporaires échus.

Les cibles doivent être justifiées par le scénario, pas présentées comme une norme universelle.

---

[← Parcours IAM](../README.md)
