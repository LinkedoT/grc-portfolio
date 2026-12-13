# IAM-04 — Analyse d'une connexion suspecte

## Titre

**Analyser des journaux de connexion synthétiques et rédiger un compte rendu défensif.**

## Objectif

Pratiquer une démarche d'analyse prudente : distinguer faits et hypothèses, établir une chronologie, déterminer les vérifications à effectuer et proposer une réponse proportionnée.

## Méthode

1. Utiliser uniquement le fichier de journaux synthétiques fourni.
2. Normaliser les événements dans une chronologie.
3. Relever les anomalies possibles : échecs répétés, nouvel appareil fictif, heure inhabituelle, succès après échecs.
4. Chercher des éléments corroborants avant de conclure à une compromission.
5. Recommander des actions défensives et des preuves à conserver.

## Comment faire

1. Copier `template-rapport-incident.md` et `logs-synthetiques.csv`.
2. Filtrer les événements par identifiant fictif et par heure.
3. Construire une chronologie, en citant l'ID de chaque événement.
4. Classer chaque énoncé : **fait observé**, **hypothèse**, **information manquante**.
5. Proposer des actions selon le scénario : contacter l'utilisateur par un canal vérifié, révoquer des sessions dans un laboratoire, réinitialiser les facteurs selon une procédure approuvée, surveiller les connexions suivantes.
6. Indiquer ce qui aurait besoin d'une autorisation et ne pas prétendre avoir effectué ces actions.

## Livrable attendu

- `rapport-analyse-v1.md`
- Chronologie liée aux ID d'événements
- Recommandations de réponse et de prévention

## Checklist

- [ ] Journaux synthétiques uniquement
- [ ] Chaque fait est relié à un événement
- [ ] Faits, hypothèses et inconnues distingués
- [ ] Pas de conclusion certaine fondée sur un seul signal
- [ ] Mesures proposées, pas présentées comme déjà exécutées
- [ ] Données fictives et non traçables vers une personne réelle

---

[← Parcours IAM](../README.md)
