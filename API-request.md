# requêtes API

## Comment gérer les requêtes

Pour l'app, il serait bon de faire des requêtes qui demandent uniquement le prochain message (sentence) dans les deux langue afin d'éviter d'écrire toute la conversation pour la jeter si l'utilisateur change le message suivant.
Cependant, dû au prompt qui prend bcp de place dans la requête API (et coute donc 90% de la requête), on va tenter de minimiser les requêtes un maximum.

### Le problème

Les requêtes API auront toutes besoin d'un prompt pour que ça nous sorte une réponse cohérente et au bon format.
Le prompt peut faire ~1000 tokens ou plus, ça coûte donc déjà 0.5+ centimes par requête.
Il n'est actuellement pas possible de garder le contexte en mémoire si on fait plusieurs requêtes de suite.

### Solution idéale

Dans un monde idéal, on pourrait garder lle prompt entrte les requêtes et donc faire nos requêtes dans ce format:
```REQ 1
[Prompt]
Q: "bonjour", "Hello"
-> R: "comment allez-vous?", "How are you doing?"
-> Q: "Bien et vous?", "Good, and you?"
```
```REQ 2 (on a changé la Q "Bien et vous?")
Q: "mal et vous?"
-> Q: "mal et vous?", "Bad, and you?"
-> R: "Quest-ce qui va pas?", "Whats so bad?"
-> Q: "Non rien", "Nothing much"
```
On repartirait donc d'ou on s'est arrêté (ou une ligne avant si on change la sentence).$
Ce n'est pas possible actuellement, il faut faire la requête en incluant le prompt et la conversation jusqu'au point où la complétion commence.

### Solution actuelle

#### Conv complètes

On va générer des conv entières jusqu'à la fin, comme ça on fera en général 1 requête à l'API au lieu de 10 par conv. Ca coûtera genre 1 centime par conv si l'utilisateur change un seul message. Si il change 10 messages, ça coûterait genre 5 centimes.

#### Fine tuning

On pourra faire un model fine tuné pour ne pas avoir à retapper le prompt à chaque fois. Ca permettrait de mettre des example de plein de réponses API et donc de pas à avoir à mettre le prompt, ou alors un prompt tout simple.