# Contribuer

## Branches

- `main` est protégée : on y arrive uniquement par pull request.
- Branches de travail : `feat/nom-court`, `fix/nom-court`, `chore/nom-court`.
- La CI doit être verte avant de fusionner.

## Commits (en français)

Format : `type: description courte`

- 72 caractères maximum, sans point final.
- Un commit = un changement logique, qui compile et dont les tests passent.
- Le corps du commit (facultatif) explique **pourquoi**, pas seulement quoi.

Types : `feat`, `fix`, `test`, `docs`, `ci`, `chore`, `refactor`, `perf`, `build`.

Exemples :

    feat: ajout du transfert entre comptes avec écritures en partie double
    fix: correction du double débit lors de requêtes simultanées
    ci: ajout du workflow GitHub Actions (lint, build, tests)

## Sécurité

Aucune clé, aucun mot de passe, aucune donnée réelle dans Git.
Variables d'environnement uniquement ; `.env` est ignoré, `.env.example` est fourni.