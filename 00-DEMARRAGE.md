# 00 — Démarrage : conventions et méthode de travail

## Titre

Guide d'utilisation du portfolio GRC — conventions, rythme et checklist globale.

## Objectif

Rendre le portfolio **lisible par un recruteur ou un auditeur** et éviter la dispersion : un seul cas, un seul livrable, une seule méthode à la fois.

## Méthode

### Les 3 règles

1. **Anonymiser** — jamais de nom de client, de numéro de dossier, d'adresse ou de donnée réelle.
2. **Dater** — chaque livrable porte une date de création et de dernière mise à jour.
3. **Justifier** — toute affirmation est appuyée par une référence (article de loi, contrôle ISO 27001, guide ANSSI/CNIL).

### Outils recommandés

- **Notion** : version lisible, présentable, avec sommaire.
- **GitHub** : version structurée, historisée, preuve de rigueur.
- **CSV** : pour les registres (RoPA, risques) — importable dans Excel.
- **Markdown** : pour les notes et plans de conformité.

### Rythme

- 6 à 8 h/semaine.
- 1 livrable tous les 15 jours environ.
- 1 certification socle pendant la formation en cours.
- 1 certification de spécialisation dans les 4 mois suivant le diplôme.

## Comment faire

### Étape 1 — Choisir un cas fictif

Exemple : *« Service réclamations d'un e-commerçant français — 12 agents, 40 000 dossiers/an. »*

### Étape 2 — Créer la structure

```text
01-cartographie-reglementaire/
├── README.md            # titre, méthode, comment faire
├── template.csv         # modèle vide
└── exemple-rempli.csv   # exemple de remplissage
```

### Étape 3 — Remplir le modèle

- Ne pas inventer de chiffres « impressionnants » : un exemple simple et cohérent est crédible.
- Utiliser des identifiants stables : `TRT-001`, `RSK-001`, `CTL-004`.

### Étape 4 — Relire avec la checklist

Une grille de relecture est fournie dans chaque dossier.

### Étape 5 — Publier

- Remplacer le template par la version finale (ou ajouter `-v1`).
- Mettre à jour le tableau de statut du `README.md` racine.

## Checklist globale

- [ ] Aucune donnée réelle ou identifiable
- [ ] Titre clair et daté
- [ ] Méthode explicitée en 5 étapes maximum
- [ ] Références réglementaires présentes
- [ ] Livrable lisible en moins de 5 minutes
- [ ] Lien ajouté au sommaire racine

## Ressources utiles

- CNIL — guides RGPD : https://www.cnil.fr
- ANSSI — NIS2 : https://www.anssi.fr
- ISO 27001 — vue d'ensemble : https://www.iso.org/standard/27001
- EUR-Lex — règlement DORA : https://eur-lex.europa.eu

---

[← Retour au sommaire](README.md)
