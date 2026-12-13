# Conception MFA / SSO — laboratoire fictif

> Version : 1.0 · Date : AAAA-MM-JJ · Environnement : fictif / laboratoire isolé

## 1. Périmètre

- Identités concernées :
- Applications :
- Comptes privilégiés :
- Hypothèses :

## 2. Politique proposée

| Persona | Authentification proposée | Exigence MFA | Exception possible | Approbateur |
|---|---|---|---|---|
| Utilisateur standard | | | | |
| Administrateur | | | | |
| Prestataire temporaire | | | | |

## 3. Récupération et exceptions

- Perte du second facteur :
- Vérification d'identité avant récupération :
- Durée maximale d'une exception :
- Journalisation et revue :

## 4. Plan de tests

| ID | Scénario | Résultat attendu | Résultat observé (labo seulement) | Réussite / échec |
|---|---|---|---|---|
| T-01 | Connexion utilisateur avec MFA | Authentification réussie après second facteur | | |
| T-02 | Compte privilégié sans MFA | Accès refusé ou étape MFA imposée | | |
| T-03 | Méthode MFA indisponible | Procédure de récupération contrôlée | | |
| T-04 | Exception expirée | Exception refusée ou revalidation nécessaire | | |
| T-05 | Application non incluse au périmètre | Comportement conforme à la politique | | |
| T-06 | Retour arrière | Accès de laboratoire restauré sans compte oublié | | |

## 5. Retour arrière et risques

- Risque de verrouillage :
- Prérequis avant test :
- Procédure de retour arrière :
- Personne autorisée à déclencher le retour arrière :

## 6. Conclusion

Résumer les résultats, limites et changements qui nécessiteraient une validation de sécurité avant toute utilisation réelle.
