# IAM-01 — Cycle de vie des identités et RBAC

## Titre

**Concevoir un processus Joiner–Mover–Leaver (JML) et une matrice RBAC pour une entreprise fictive.**

## Objectif

Montrer comment une identité numérique est créée, modifiée et désactivée en fonction d'un événement RH, avec des droits attribués selon le rôle et le principe du moindre privilège.

## Cas d'étude fictif

Une société imaginaire de 25 personnes possède trois services : service client, finance et informatique. Elle utilise une messagerie, un outil de tickets et un espace documentaire. Les noms et les données du modèle sont fictifs.

## Méthode

1. Définir les services, rôles et applications du scénario.
2. Décrire les événements d'arrivée, de changement de poste et de départ.
3. Construire une matrice rôle → application → niveau d'accès.
4. Définir les validations et la preuve à conserver.
5. Tester le processus avec quelques profils fictifs et documenter les exceptions.

## Comment faire

1. Copier `template-matrice-RBAC.csv` et `template-JML.md`.
2. Créer au minimum quatre rôles métier et trois applications fictives.
3. Pour chaque droit, préciser le besoin métier, le niveau minimal et le valideur.
4. Décrire le traitement des départs : qui déclenche la désactivation, quel délai cible, qui vérifie la fermeture des accès.
5. Ajouter deux exceptions réalistes (ex. accès temporaire, remplacement) avec date d'expiration.
6. Vérifier qu'un compte n'obtient aucun accès par défaut sans justification.

## Livrables attendus

- `matrice-RBAC-v1.csv`
- `processus-JML-v1.md`
- Une synthèse d'une page : risques principaux et améliorations proposées.

## Checklist

- [ ] Trois événements JML décrits
- [ ] Quatre rôles minimum définis
- [ ] Chaque accès a une justification et un approbateur
- [ ] Les accès temporaires ont une expiration
- [ ] La désactivation et sa preuve sont décrites
- [ ] Aucun vrai compte ou nom n'est utilisé

---

[← Parcours IAM](../README.md)
