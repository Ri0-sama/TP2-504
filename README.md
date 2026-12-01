# TP2 R5.04 : chiffrement par décalage et tests unitaires en Python

Travaux pratiques du BUT Réseaux et télécoms (module R5.04, 2024). L'objectif était d'écrire du code Python simple et de le valider avec des tests unitaires.

## Contenu

| Fichier | Rôle |
|---|---|
| `cryptage.py` | Classe `Cryptage` : chiffrement et déchiffrement par décalage (type César) sur les lettres, chiffres et caractères imprimables |
| `test_cryptage.py` | Tests `unittest` du chiffrement et du déchiffrement |
| `fizzbuzz.py` | Exercice FizzBuzz sous forme de classe |
| `test_fizzbuzz.py` | Tests `unittest` de FizzBuzz |

## Lancer les tests

```bash
python3 -m unittest -v
```

## Limites

Le chiffrement par décalage est un exercice pédagogique : il ne protège pas réellement un message, car il se casse en essayant tous les décalages possibles.

## Auteur

Mario SOSSOE, étudiant en Master 2 Cyberdéfense (INSA Hauts-de-France).
