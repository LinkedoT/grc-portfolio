# IAM-03 — MFA, SSO et conception des règles d'accès

## Titre

**Concevoir une politique d'authentification proportionnée et son plan de validation.**

## Objectif

Comprendre les fonctions du MFA et du SSO, différencier authentification et autorisation, puis spécifier des règles de sécurité testables sans modifier de configuration de production.

## Méthode

1. Décrire les personas fictifs et les applications du scénario.
2. Définir les exigences selon le risque : utilisateur standard, administrateur, accès distant.
3. Décrire le MFA, les méthodes de récupération et le traitement des exceptions.
4. Écrire des scénarios de test positifs et négatifs.
5. Documenter les risques de blocage, le retour arrière et les approbations nécessaires.

## Comment faire

1. Copier `template-politique-et-tests.md`.
2. Pour un portfolio sans tenant, remplir la conception et le plan de test sur papier.
3. Si tu as accès à un tenant de démonstration personnel, vérifie d'abord que c'est bien un environnement isolé et que tu en es l'administrateur autorisé.
4. N'ajoute aucune identité réelle, aucun secret et aucune donnée personnelle.
5. Ne change pas de politique avant d'avoir documenté les impacts, la méthode de test et le retour arrière.
6. Présente les résultats comme un exercice de laboratoire, jamais comme une implémentation en entreprise.

## Livrable attendu

- `politique-auth-v1.md`
- `plan-de-tests-v1.md` avec au moins six scénarios et résultats attendus
- Schéma simple du flux d'authentification (optionnel)

## Checklist

- [ ] Authentification et autorisation distinguées
- [ ] MFA exigé pour les comptes à privilèges dans le scénario
- [ ] Récupération de compte et perte du second facteur traitées
- [ ] Exceptions approuvées, limitées dans le temps et revues
- [ ] Tests de réussite, échec et récupération prévus
- [ ] Retour arrière et risque de verrouillage documentés

## Précaution

Tout test réel est limité à un tenant personnel de laboratoire ou explicitement autorisé. Ne teste jamais ces changements sur un tenant d'employeur ou un environnement de production.

---

[← Parcours IAM](../README.md)
