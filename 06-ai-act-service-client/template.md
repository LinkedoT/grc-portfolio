# AI Act & service client — note d'impact

> Date : AAAA-MM-JJ · Version : 1.0

## 1. Périmètre

| Élément | Valeur |
|---------|--------|
| Service étudié | Service client / centre d'appel (cas fictif) |
| Usages IA identifiés | 5 |
| Régimes applicables | AI Act + RGPD + ISO 27001 |

## 2. Cartographie des usages

| # | Usage IA | Classe de risque AI Act | Justification | Obligation principale |
|---|----------|-------------------------|---------------|------------------------|
| 1 | Chatbot de première réponse | Limité | Interaction directe avec une personne | Informer que l'on parle à une IA |
| 2 | Voicebot de routage | Limité | Interaction vocale | Message d'information + sortie vers un agent |
| 3 | Scoring de priorité des dossiers | Élevé (à vérifier) | Peut influencer une décision | Supervision humaine + documentation |
| 4 | Analyse de sentiment des appels | Limité / minimal | Traitement de données personnelles | Base légale RGPD + minimisation |
| 5 | Traduction automatique | Minimal | Aide à la compréhension | Qualité et signaux d'alerte |

## 3. Obligations détaillées (usages à risque)

### Usage 3 — Scoring de priorité
- Transparence : ...
- Supervision humaine : ...
- Documentation technique : ...
- Registre des usages : ...

## 4. Supervision humaine

| Situation | Décision IA | Moment de reprise humaine | Responsable (rôle) |
|-----------|-------------|---------------------------|--------------------|
| Dossier sensible | Priorité basse proposée | Immédiatement | Chef de service |
| Client vulnérable détecté | Routage automatique | Avant toute réponse | Agent référent |
| Doute sur l'identité | Validation proposée | Bloquant | Responsable conformité |

## 5. Liens avec les autres référentiels

- **RGPD** : base légale, minimisation, droit à l'explication.
- **ISO 27001** : ajout d'un contrôle « gouvernance de l'IA » au système de management.
- **NIS2** : formation des personnels à l'usage de l'IA.

## 6. Conclusion (10 lignes maximum)

> Ce que l'IA change dans le métier GRC : plus les interactions sont convaincantes, plus le jugement humain tracé devient un contrôle à part entière.

---

[← Retour au sommaire](../README.md)
