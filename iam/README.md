# Parcours pratique IAM — Identité et gestion des accès

> **Objectif :** acquérir des bases concrètes en IAM, puis les relier à la GRC. Tous les exercices sont prévus pour un cas fictif et un environnement de test autorisé.

## Pourquoi ce parcours ?

L'IAM ne se limite pas à créer des comptes. Il couvre le cycle de vie des identités, les rôles et privilèges, l'authentification, les revues d'accès et les preuves de contrôle. Ces projets t'aident à comprendre le fonctionnement opérationnel avant d'aborder sa gouvernance et son audit.

## Parcours en 5 projets

| Projet | Sujet | Livrable principal | Niveau |
|---|---|---|---|
| [IAM-01](01-cycle-de-vie-identite/README.md) | Cycle de vie des identités et RBAC | Matrice JML + rôles + jeu de données fictif | Débutant |
| [IAM-02](02-revue-des-acces/README.md) | Revue des accès et séparation des tâches | Registre de revue + décisions motivées | Débutant / intermédiaire |
| [IAM-03](03-authentification-MFA/README.md) | MFA, SSO et règles d'accès | Conception + plan de test en environnement de labo | Intermédiaire |
| [IAM-04](04-enquete-connexion-suspecte/README.md) | Analyse d'une connexion suspecte | Chronologie, analyse et rapport d'incident simulé | Intermédiaire |
| [IAM-05](05-gouvernance-IAM-ISO27001/README.md) | Gouvernance IAM et contrôles GRC | Matrice contrôle-preuve + indicateurs | Intermédiaire |

## Ordre et rythme recommandés

Prévoir environ **8 à 12 semaines**, à raison de 3 à 5 heures par semaine :

1. IAM-01 : comprendre les identités, les rôles et les mouvements de personnel.
2. IAM-02 : vérifier les droits et documenter les décisions.
3. IAM-03 : concevoir des contrôles d'authentification et les tester sans toucher à un système réel.
4. IAM-04 : analyser des journaux synthétiques et rédiger un rapport.
5. IAM-05 : relier les opérations IAM aux risques, contrôles et preuves GRC.

## Méthode de réalisation de chaque projet

1. Lire le README du projet et son périmètre fictif.
2. Copier le modèle fourni et le compléter avec des données synthétiques.
3. Décrire les hypothèses, les décisions et les limites.
4. Vérifier la checklist et retirer toute donnée personnelle ou confidentielle.
5. Publier le livrable final en Markdown/CSV et ajouter une courte conclusion : ce que tu as appris, les risques observés, ce que tu améliorerais.

## Règles de sécurité et de confidentialité

- Utilise exclusivement des données inventées et des environnements que tu possèdes ou es explicitement autorisé à administrer.
- Ne publie jamais de noms, courriels, journaux, captures d'écran, identifiants, secrets ou données provenant d'un employeur.
- Ne teste pas de politiques MFA ou d'accès sur un tenant de production. Une mauvaise configuration peut bloquer des utilisateurs.
- Pour IAM-03, un livrable de conception et un plan de test suffisent ; un tenant de démonstration dédié est facultatif.
- Vérifie les conditions et la disponibilité actuelles des offres de laboratoire avant de créer un tenant.

## Ce que le portfolio devrait démontrer

- Tu sais décrire le cycle de vie d'une identité.
- Tu peux expliquer pourquoi un accès est accordé, revu ou retiré.
- Tu distingues authentification, autorisation et gouvernance.
- Tu sais lire des journaux synthétiques et rédiger une chronologie sans tirer de conclusion non étayée.
- Tu sais relier un contrôle IAM à une preuve d'audit et à un risque.

## Critères communs de qualité

- Périmètre et hypothèses écrits.
- Données et systèmes fictifs/isolés.
- Décisions traçables avec responsable et justification.
- Résultat lisible en cinq minutes.
- Limites et prochaines améliorations indiquées.

---

[← Retour au portfolio](../README.md)
