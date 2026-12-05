# Décisions techniques

Format : date, décision, raison, alternatives écartées.

## 2026-12 : Montants en entiers (BigInt)

- **Décision** : le XOF n'a pas de centimes, les montants sont stockés en entiers.
- **Raison** : les nombres décimaux flottants introduisent des erreurs d'arrondi.
- **Alternative écartée** : type décimal.