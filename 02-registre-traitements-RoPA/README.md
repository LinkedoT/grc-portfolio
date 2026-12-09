# 02 — Registre des traitements (RoPA)

## Titre

**Registre des traitements — service réclamations client (cas fictif).**

## Objectif

Produire le document pivot du RGPD (article 30) et démontrer que tu sais décrire un traitement de données de bout en bout : finalité, données, destinataires, durée, sécurité.

## Méthode

Le registre répond à **6 questions** pour chaque traitement :

| Question | Champ du registre |
|----------|-------------------|
| Pourquoi ? | Finalité + base légale |
| Qui ? | Catégories de personnes concernées |
| Quoi ? | Catégories de données |
| Avec qui ? | Destinataires |
| Combien de temps ? | Durée de conservation |
| Comment protégé ? | Mesures de sécurité + risque associé |

> Un RoPA n'est pas un exercice de style : c'est la **carte** utilisée par le DPO, l'auditeur et le régulateur.

## Comment faire

1. Copier [`template.csv`](template.csv) en `ropa-reclamations-v1.csv`.
2. Décrire **10 traitements** du cas fictif (ex. : réception d'une réclamation, vérification d'identité, remboursement, relance, archivage, pilotage, formation des agents, gestion des litiges, transmission au transporteur, suppression).
3. Renseigner chaque colonne avec des catégories, jamais des noms.
4. Pour la base légale, choisir parmi : consentement, contrat, obligation légale, intérêt légitime, mission d'intérêt public.
5. Pour la durée, être précis : « 3 ans après clôture du dossier » plutôt que « longtemps ».
6. Ajouter une colonne de risque et la relier au livrable 03 (identifiant `RSK-xxx`).
7. Écrire une **note de 10 lignes** : *« Ce que mon expérience back-office m'a appris sur la traçabilité des preuves. »*

## Livrable attendu

- `ropa-reclamations-v1.csv` — 10 lignes complètes.
- `note-tracabilite.md` — 10 lignes maximum.

## Checklist de validation

- [ ] 10 traitements décrits
- [ ] Base légale renseignée pour chaque ligne
- [ ] Durée de conservation précise
- [ ] Destinataires en catégories (pas de noms)
- [ ] Mesures de sécurité associations
- [ ] Lien avec l'analyse de risques (identifiants)
- [ ] Aucune donnée réelle

## Ressources

- CNIL — registre des traitements : https://www.cnil.fr/fr/registre-des-traitements
- CNIL — durées de conservation : https://www.cnil.fr/fr/les-durees-de-conservation
- Modèle CNIL (téléchargeable) : https://www.cnil.fr

---

[← Retour au sommaire](../README.md)
