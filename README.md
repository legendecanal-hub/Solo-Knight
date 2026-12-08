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
- **A** ou le **bouton 🌀 en bas à gauche de l'écran** : **attaque rotative** — utilisable **à volonté**, mais suivie de **1,25 s de recharge pour toute nouvelle attaque** (épée, rotative et arc). Elle élimine **tous les ennemis** (y compris les zombies, qu'elle met à terre d'un seul coup) et **repousse les flèches ennemies** (donc les détruit) dans un rayon égal à **deux fois la portée de l'attaque normale**, sur **360°** ; les ennemis hors du cercle sont **repoussés jusqu'à la bordure** de l'arène.
- **E**, **clic droit** ou le **bouton 🏹 en bas à gauche de l'écran** : tir à l'arc — **3 usages maximum** par partie. Pendant 3 secondes, le chevalier décoche une flèche **toutes les 0,12 s** sur le brigand le plus proche, et ses flèches **détruisent aussi les flèches ennemies** sur leur passage : de quoi survivre même entouré de tous côtés.
- Au lancement, un **écran d'accueil** montre le chevalier en pleine bataille : des **hordes se précipitent sur lui à la vitesse de la difficulté maximale** et il les abat les uns après les autres, **en utilisant aussi ses deux attaques spéciales** (rotative et tir à l'arc). Un **score caché** y progresse deux fois moins vite : la démo traverse **le cycle complet jour → crépuscule → nuit (zombies) → aube → jour** avec les chevaliers maléfiques ; **Entrée** (ou un clic ailleurs que sur les médaillons) lance le **Mode Hardcore** ; les touches **1 à 4** (ou un clic sur un médaillon) lancent directement le niveau choisi, avec la difficulté qui repart du minimum et augmente normalement.
- Le coup d'épée frappe un **arc de 45°** autour du chevalier, à **courte portée**, avec un **geste très rapide**.
- **Coup raté** → 1 seconde de recharge (anneau de progression affiché).
- **Coup réussi** → aucune pause : enchaînez les attaques !
- Les brigands apparaissent aléatoirement à distance, **tournent d'abord autour du chevalier** sur un anneau, puis lancent leur **attaque en ligne droite**, avec une **vitesse variable** qui peut changer en cours de route.
- Les brigands arrivent **progressivement plus vite** (+2 %/s) — la vitesse maximale a été augmentée.
- Certains brigands sont des **archers** (environ **1 sur 15** au début, jusqu'à **1 sur 2** en difficulté maximale). Ils restent **très éloignés du héros** (ils s'arrêtent à **environ 700 pixels** de lui, bien au-delà de la portée de l'épée), puis décochent leur salve prédéfinie avec **5 secondes de cooldown entre chaque flèche** : **1 flèche** (75 % → 50 %), **2 flèches** (18 % → 30 %) ou **3 flèches** (7 % → 20 %) — les proportions évoluent avec la difficulté. Une fois leurs flèches épuisées, ils **lâchent leur arc, redeviennent des brigands normaux et foncent au corps à corps**.
- Les **flèches ennemies peuvent être parées** d'un coup d'épée dans leur direction (+5 points chacune) — elles sont **volontairement grosses** (fût allongé, grande pointe, couleurs vives) pour être bien visibles malgré la distance. Les archers étant loin, la parade est votre principale défense contre eux — ou le tir à l'arc, dont les flèches les atteignent.
- L'**écran d'accueil** met aussi en scène les archers : ils tirent depuis la distance et le chevalier démo pare leurs flèches.
- Un brigand qui vous touche **se replie rapidement en arrière** sur sa trajectoire, puis **revient à l'attaque**.
- **À partir de 350 points, la nuit se prépare** : plus aucun monstre n'apparaît, et la partie continue jusqu'à ce que le dernier ennemi en jeu soit vaincu. Le **ciel s'assombrit alors progressivement** jusqu'à la nuit complète, et les **zombies sortent de terre** avec une **animation d'émergence** (butte de terre et poussière). Ils déferlent **sans réfléchir** droit sur le héros, sont **1,5 fois plus rapides** que les brigands et encaissent **deux coups normaux** au lieu d'un ; lorsqu'ils se prennent un coup, ils **reculent jusqu'à leur position d'apparition** avant de recharger. L'attaque rotative reste leur pire ennemi : elle les met à terre d'un seul coup.
- **À partir de 750 points, le soleil se lève** : les **zombies meurent sur place**, le ciel s'éclaircit progressivement, et **5 secondes plus tard les brigands reviennent**, accompagnés de **chevaliers maléfiques**.
- Les **chevaliers maléfiques** n'apparaissent qu'**après la première nuit** (**1 ennemi sur 10**). Ils ont **la taille du héros**, encaissent **cinq coups normaux** (la rotative en vaut **deux** et les **étourdit 1,5 s**) et sont **repoussés à chaque coup reçu**. Ils **se déplacent librement autour du héros**, vont **au moins à la vitesse des zombies** (avec une vitesse qui varie énormément), **peuvent se téléporter à une position aléatoire** et chargent régulièrement. En cas d'attaque à l'arc du héros, ils **reculent et se protègent derrière un bouclier** qui **bloque la flèche** : seuls l'épée et l'attaque rotative viennent à bout d'eux.
- **Deux cœurs perdus en moins d'une seconde** déclenchent une **immunité de 1 seconde** (halo bleuté) : le chevalier encaisse alors sans dégât, le temps de souffler.
- **Dès la deuxième journée**, les brigands apparaissent **moins souvent** (intervalle d'apparition multiplié par ~1,7) : entre les chevaliers maléfiques et les archers, le joueur n'est pas surmené. Pendant cette journée (juste après le lever du soleil), **plus aucun événement de cycle n'a lieu** — pas de nouveau crépuscule ni de nouvelle nuit — **tant que les cinq chevaliers maléfiques n'ont pas été vaincus et que le seigneur noir n'est pas arrivé** ; la nuit suivante ne revient qu'après sa défaite.
- Le héros **récupère un cœur** à chaque grand événement : **tombée de la nuit**, **lever du jour** et **arrivée du seigneur noir** (jusqu'à 5 cœurs).
- **Lorsque cinq chevaliers maléfiques ont été vaincus**, un message **« Le seigneur noir arrive ! »** s'affiche, **le ciel devient rouge** et apparaît un chevalier **1,5 fois la taille du héros**, en **armure noire bien distincte** (cuirasse biseautée aux liserés d'acier sombre, **épaulières à pointes**, **gemme rouge pulsante**, grand heaume à **cornes d'acier** et **visière rouge luisante**, **lame géante au fil incandescent**, **aura rouge menaçante**) avec une **cape déchirée**. Son combat se déroule en plusieurs actes :
  - **Introduction** : il **tourne autour du héros en se téléportant au hasard** pendant quelques secondes pour le déstabiliser.
  - **Duels** (3 fois) : il se **téléporte juste devant le héros**. S'il n'est pas contré en **1,5 s** (attaque rotative, ou **deux coups normaux enchaînés**), il porte une **attaque lourde qui coûte un cœur** puis se téléporte hors de portée.
  - Il invoque alors **deux chevaliers maléfiques** qui combattent à sa place ; quand ils sont morts, il en invoque **un nouveau** puis reprend ses duels, à contrer **trois fois**.
  - **Sphères maudites** : il invoque **3 sphères** qui envoient des **rayons toutes les 10 à 25 secondes** (un cœur de dégât). Chaque rayon peut être **contré d'un coup normal d'épée** (+5 points). Pendant ce temps, le boss reprend ses duels, mais **attaque aussi frontalement** : il **charge le héros** à **1,5 fois la vitesse d'un chevalier maléfique** (un cœur en cas de contact).
  - Il faut le contrer **trois fois encore** pour le vaincre : **« Le seigneur noir est vaincu ! »**, **+150 points**, les sphères disparaissent et les brigands reviennent.
- En haut à droite de l'écran d'accueil et de l'écran de défaite, une **chaîne de 4 médaillons** affiche la progression des niveaux : **Niveau 1 — Brigands** (jusqu'à 350 points), **Niveau 2 — Zombies** (jusqu'à 750 points), **Niveau 3 — Deuxième journée** (brigands accompagnés de chevaliers maléfiques), **Niveau 4 — Le seigneur noir**. Le niveau en cours est surligné en or, les niveaux à venir restent grisés ; sur l'écran de défaite, la chaîne montre jusqu'où vous êtes allé. **Enchaîner les 4 niveaux dans une même partie, c'est le Mode Hardcore** (chaîne dorée) — mais chaque niveau est aussi **indépendant** : choisissez-le au menu (touches **1, 2, 3 ou 4**, ou un clic directement sur son médaillon) et il se termine dès que sa condition est atteinte (écran de victoire, puis retour au menu principal). **Entrée** ou un clic ailleurs lance le **Mode Hardcore**, l'enchaînement complet des 4 niveaux, qui se termine à la victoire sur le seigneur noir.
- Survivez aux vagues, qui deviennent de plus en plus rapides. 5 vies.
- Décor : une **clairière** avec un **arbre** dans un coin et un **chariot** dans l'autre.
