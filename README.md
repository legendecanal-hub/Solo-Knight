# Solo Knight 🛡️

Petit jeu d'action dans le navigateur : un chevalier fixe doit se défendre contre des brigands avec son épée.

## Lancer le jeu

Ouvrez simplement `index.html` dans un navigateur (double-clic), ou servez le dossier :

```bash
python3 -m http.server 8000
```

puis ouvrez http://localhost:8000.

## Comment jouer

- **Visez** avec la souris : l'épée suit le curseur.
- **Cliquez** ou appuyez sur **Espace** pour frapper.
- Le coup d'épée frappe un **arc de 45°** autour du chevalier, à **courte portée**.
- **Coup raté** → 1 seconde de recharge (anneau de progression affiché).
- **Coup réussi** → aucune pause : enchaînez les attaques !
- Les brigands apparaissent aléatoirement à distance et avancent en **ligne droite** vers vous, avec une **vitesse variable** qui peut changer en cours de route.
- Surivez aux vagues, qui deviennent de plus en plus rapides. 5 vies.
