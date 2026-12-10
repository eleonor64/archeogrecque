# Run d'Agora : la chronique cryptée (design)

Date : 2026-12-10 · Statut : à valider · Version visée : 0.5.10 (cache agora-v4.22)

## 1. Intention

Depuis la refonte d'Agora (lecteur de disquettes, classeur, carnet de Stats), l'onglet Run n'est plus à sa place : un billet, des accordéons, une carte à pastilles, puis des écrans de questions. On le remplace par **un livre crypté qu'on déchiffre en descendant de paragraphe en paragraphe**. Les rencontres sont des **amas de mots cryptés** qui prennent vie. Bien répondre déchiffre le texte, ligne après ligne, de gauche à droite. Changer d'acte, c'est **tourner la page**.

Le but est que l'onglet **donne envie** : on lance un run sans défiler sur téléphone, rien ne rebute, et ce qu'il faut toucher bouge.

## 2. Objectifs, non-objectifs, anti-objectifs

**Objectifs**
- Départ du run **sans défilement** à 390 × 844 (barre du bas comprise), et beau à 1280 px.
- La page cryptée sert à la fois de carte et de décor ; les salles s'ouvrent dans **un panneau de papier qui monte du bas**, la page restant visible au-dessus.
- Chaque bonne réponse déchiffre un morceau du paragraphe en cours, de gauche à droite.
- Les rencontres qu'on peut toucher bougent ; les autres sont calmes.
- Le lore reste **secondaire** : on peut l'ignorer et jouer quand même.

**Non-objectifs**
- Pas de changement d'équilibrage : nombre de questions, récompenses, reliques, ascensions, sets, boss par œuvre (Grèce) ou siège (Nantes, Égypte) restent ceux d'aujourd'hui.
- Pas de nouveaux dessins : les créatures sont typographiques.
- Pas de texte de lore propre à chaque cours : une seule chronique pour tous.

**Anti-objectifs** (ce qui rendrait la refonte ratée même si elle marche)
- Le départ demande de défiler, ou montre des accordéons, des règles en vrac, des éléments d'interface peu accessibles.
- Le texte cryptographique devient un mur de signes illisible qui fatigue les yeux.
- Le lore prend le dessus (longs textes, ton enfantin, noms ronflants).
- Chapka apparaît dans le livre : ce n'est pas son histoire.
- Un run en cours est perdu ou cassé par la mise à jour.

## 3. Contraintes (permanentes du projet)

- Un seul `index.html`, aucune ressource externe (SVG en data URI permis), `sw.js` pour le hors-ligne : incrémenter `CACHE` et `APP_CACHE` (prochain : agora-v4.22).
- Clé localStorage `archeo_grecque_v2_state` inchangée ; tout nouveau champ passe par `defaultState` + `migrateState`.
- Tests intégrés (`?test=1`, `runSelfTests()`), un test par changement ; CHANGELOG en tête d'`index.html` ; DESIGN.md à jour.
- Animations < 400 ms pour tout ce qui répond à un geste, ressorts au toucher ; **tableau de timing dans DESIGN.md §9 avant de coder** ; tout coupé si « réduire les animations » (et en mode test).
- Vérifier à 390 px et 1280 px, clair et sombre.
- Palette Pantone et familles de dégradés existantes (Aurore, Lagune, Braise), grain `--gr-noise`, police manuscrite `--hand` pour les annotations.

## 4. Approches envisagées

1. **Tout sur une seule page qui défile** : questions, Passeur et Halte s'ouvrent dans le texte. Le plus immersif, mais il faut réécrire toute la mécanique des salles et gérer le défilement en combat ; sur petit écran, la question et le texte se battent pour la place.
2. **La page + un panneau qui monte du bas** (**retenue par l'utilisateur**) : la page cryptée est la carte et le décor ; une rencontre ouvre un panneau de papier qui reprend la logique actuelle des salles ; le paragraphe reste visible au-dessus et se déchiffre sous les yeux.
3. **Ne changer que le départ et la carte** : le moins de travail, mais le déchiffrement n'est plus relié aux réponses, alors que c'est le cœur de l'idée.

## 5. Le monde et le texte (décidé avec l'utilisateur)

- **Une chronique trouvée** d'un autre monde : un monde creux sous la croûte, avec des gemmes, des strates, neuf rivières, des passeurs, des gemmes qui gardent la mémoire des morts. Nourrie de l'inframonde mésoaméricain, de la Terre creuse et des gemmes, **sans reprendre de noms ni de croyances réels**.
- Le narrateur dit « je » : quelqu'un de ce monde, jamais nommé. Ce n'est **pas** l'histoire du joueur ni de Chapka.
- **Le cryptage** : la chronique a été scellée ; les gemmes ont brouillé l'encre. Les amas de mots sont des souvenirs devenus des créatures.
- **Format** : une ou deux phrases sobres par paragraphe. Ton adulte, sobre, un peu étrange ; pas d'emphase, pas de noms de lieux (l'utilisateur a refusé « la Croûte », « les Galeries de gemmes », « le Soleil noir »).
- **Structure du texte** : 3 feuillets × 7 paragraphes = 21 paragraphes (1 d'ouverture lisible + 6 qui correspondent aux 6 étapes de l'acte, la 6e étant le Sceau). Plus 2 courtes fins : victoire, défaite.
- Exemple de ton validé : « La troisième rivière ne coule pas, elle descend. Ceux qui la suivent perdent d'abord leur nom, puis leur ombre. J'ai gardé la mienne en la cousant à mon manteau. »
- Le texte est écrit par le constructeur (Claude) et relu par l'utilisateur avant la mise en ligne.

## 6. Vocabulaire (décidé avec l'utilisateur)

Les actes sont des **feuillets** : « Feuillet I », « Feuillet II », « Feuillet III ». Aucun autre nom.

| Mécanique actuelle | Dans le livre | Forme sur la page |
|---|---|---|
| Épreuve | un **Écho** | petit amas de lettres qui frémit |
| Élite | un **Nœud** | gros amas serré, hérissé de lettres |
| Marché | le **Passeur** | un mot seul, bordé d'or, qui oscille |
| Repos | une **Halte** | un mot seul, doux, qui luit lentement |
| Événement | une **Fissure** | une ligne fendue d'où sort un « ? » |
| Boss / siège | le **Sceau** | un grand amas circulaire en bas de page |

Les légendes sous les amas utilisent ces mots, sans emoji ni icône de jeu (ex. « Écho · 3 questions », « Passeur · échanges »).

## 7. Les écrans

### 7.1 Départ (aucun run en cours) : tient dans un écran

```
 FEUILLET I                         record · ?      ← une ligne
 ─────────────────────────────────────────────
 [paragraphe d'ouverture, lisible, 2 phrases]
                                                    marque-page :
 ▒ꝏ ɮϟ ⵣ▒ ʘꙮ ▓ɮ ϟꝏ ▒ⵣ ꙮʘ ɮ▒ ϟ ▓ɮ ϟꝏ ▒ⵣ          ▌Sans relique
      ꙮϟꙮ            ɮ▓▒▓ɮ                         (toucher = choisir)
     Écho            Fissure        ← 2 ou 3 amas vivants (étape 1)
 ▒ꝏ ɮϟ ⵣ▒ ʘꙮ ▓ɮ ϟꝏ ▒ⵣ …           ← suite brouillée, en fondu vers le bas
 « Touche un amas pour commencer. »  ← une ligne, discrète
```

- Toucher un amas de l'étape 1 **lance le run et entre directement dans cette rencontre** (il n'y a plus de bouton « Composter et partir »). La carte de l'acte I est donc générée avant le départ et doit être celle utilisée par `startNewRun` (paramètre ou variable de transit, au choix du constructeur).
- **Relique de départ** : un marque-page dans la marge droite montre la relique choisie ; le toucher ouvre le panneau avec la liste des reliques (logique actuelle : verrouillées sous le seuil d'XP, description). Choix par défaut : **« Sans relique »**, comme aujourd'hui.
- **Record** : une seule ligne courte en haut (« plus loin : Feuillet II, § 3 »), d'après `bestRunReach`.
- **« ? »** ouvre une fenêtre avec les règles actuelles, réécrites avec le nouveau vocabulaire.
- Disparaissent : le billet, la carte holo, les accordéons « Règles du run » et « Aperçu de la carte », la ligne « Premier départ », **et Chapka endormie** (elle n'est pas dans le livre).

### 7.2 La page pendant un run

- **En haut**, une barre fine d'une ligne : PV, drachmes, fragments, savoir × multiplicateur, sac (reprend `runHudHtml(run, true)`), plus « Feuillet II · § 3 ».
- **La page** du feuillet en cours, largeur de lecture (max ~620 px à 1280), papier ligné léger comme le carnet de Stats, grain :
  - paragraphes des étapes passées : **déchiffrés**, lisibles ; le mot de la rencontre choisie est remis dans la phrase, souligné discrètement ;
  - paragraphe de l'étape en cours : brouillé, avec ses **2 ou 3 amas vivants** (les rencontres au choix) ;
  - paragraphes suivants : brouillés, amas **endormis** (visibles, gris, immobiles, non cliquables) pour qu'on devine la route ;
  - le **Sceau** en bas de la page.
- À l'arrivée sur la page et après chaque rencontre, la page amène doucement le paragraphe en cours dans le tiers haut de l'écran (défilement instantané si animations réduites).
- La carte actuelle (`runMapHtml`, les six fonds dessinés, la bande des actes, la légende) **n'est plus affichée**. Les dessins de cartes peuvent rester dans le code pour l'instant.

### 7.3 Le panneau (une rencontre ouverte)

- Panneau de papier qui monte du bas, coins hauts arrondis, ombre ; **hauteur ~60 % de l'écran** pour que le paragraphe reste visible au-dessus ; **jusqu'à ~92 %** quand le contenu l'exige (rédaction du boss, Passeur avec forge). Défilement à l'intérieur du panneau si nécessaire, jamais de la page derrière.
- En-tête du panneau : nom de la rencontre (« Nœud »), ses « lettres restantes » (remplace la barre de vie du gardien), et pour un Écho/Nœud/Sceau la question en cours.
- Le contenu reprend **la logique et les contrôles actuels** de chaque salle (questions, indices, lampe, objets, Passeur, Halte, Fissure, boss en 4 étapes ou siège), restylés en papier. Les fonctions de rendu des salles écrivent dans le panneau au lieu de `#app-main`.
- La **scène de combat dessinée** (fond, gardien, poses de Chapka) **disparaît** : c'est l'amas sur la page qui encaisse et frappe.
- Le panneau ne se ferme pas en plein combat (pas de fuite) ; il se ferme à la fin de la rencontre, sur « Continuer ».
- À 1280 px, le panneau a la largeur de la page (≈ 620 px), centré sous elle, et monte jusqu'à ~60 % de la hauteur (choix du constructeur).
- Le sac, le « ? » et le choix de relique s'ouvrent dans des fenêtres existantes (`openModal`), pas dans le panneau des rencontres (choix du constructeur).

### 7.4 Déchiffrer

- Le paragraphe d'une rencontre de questions est découpé en autant de **segments** que la rencontre a de questions (3, 4 ou 5 ; 6 pour le siège ; 4 pour le boss par étapes), en coupant aux espaces.
- **Bonne réponse** : le segment suivant se déchiffre de gauche à droite (chaque caractère crypté se change en sa vraie lettre, en vague) ; des lettres quittent l'amas (il rétrécit).
- **Mauvaise réponse** : l'amas se jette en avant, la page tremble, « −N PV » ; le segment reste brouillé pour l'instant.
- **Fin de rencontre** : ce qui reste brouillé se déchiffre, mais en **encre pâlie** pour les segments ratés (trace de l'erreur, lore toujours lisible).
- Passeur, Halte, Fissure : le paragraphe se déchiffre entièrement à la sortie.
- **Sceau brisé** : le dernier paragraphe se déchiffre, puis **la page tourne** (animation du classeur `.page-flip`) vers le feuillet suivant, avec son paragraphe d'ouverture déjà lisible.

### 7.5 Fin du run

Victoire ou défaite : la page montre la courte fin (victoire : la chronique s'ouvre ; défaite : « l'encre se referme »), puis le bilan actuel (savoir, record, succès) dans le panneau, et « Rouvrir le livre ».

## 8. Les amas (créatures typographiques)

- Fabriqués avec **les mots du paragraphe**, brouillés, empilés en forme : Écho petit et rond (3 lignes courtes), Nœud gros et irrégulier, hérissé (5–6 lignes, lettres débordantes), Passeur et Halte un seul mot, Fissure une ligne fendue avec « ? », Sceau grand et circulaire.
- Couleurs : encre du thème ; Nœud teinté Braise ; Passeur bordé d'or (Illuminating) ; Halte lueur Lagune ; Sceau dégradé Aurore discret. Grain sur les lueurs, pas sur le texte.
- Forme déterministe (graine = id du nœud) : la même rencontre a la même forme après un rechargement.
- **Vivant** (prochaines rencontres seulement) : quelques lettres changent de caractère en continu, l'amas respire, il oscille légèrement, halo. **Endormi** : immobile, gris.
- **Alphabet de brouillage** : seulement des caractères présents sur iOS, Android et macOS sans police externe (latin étendu, grec, cyrillique, éléments de bloc ▒▓). À vérifier : aucun carré vide (« tofu ») sur Safari iOS.
- La forme ne doit **jamais** être le seul indice : chaque amas a sa légende en clair.

## 9. Mouvement (à inscrire dans DESIGN.md §9 avant de coder)

| Moment | Ce que ça évoque | Ce qui bouge | Durée / courbe | Animations réduites |
|---|---|---|---|---|
| Amas vivant | une chose qui respire | respiration (échelle 1 → 1,04), oscillation ±2°, halo ; ~10 % des lettres changent de caractère toutes les 140 ms | boucle d'ambiance 2,4 s | immobile, halo fixe |
| Toucher un amas | il se réveille | saut à ressort, puis le panneau monte | 120 ms + 320 ms · ressort | panneau direct |
| Bonne réponse | l'encre se remet en place | vague de déchiffrement du segment, gauche → droite ; lettres qui quittent l'amas | ≤ 380 ms par segment | texte remplacé d'un coup |
| Mauvaise réponse | l'amas frappe | élan vers le bas de l'amas, tremblement de la page, « −N PV » | 340 ms · ressort | « −N PV » seul |
| Fin de rencontre | on referme | le panneau redescend, le reste du paragraphe se déchiffre, la page glisse vers le paragraphe suivant | 280 + 380 + 300 ms | direct |
| Sceau brisé | une page qui tourne | l'amas éclate en lettres, puis la page tourne (`.page-flip`) | 300 + 380 ms | feuillet suivant affiché |

Le déchiffrement ne bloque jamais la saisie : on peut répondre à la question suivante pendant qu'il se termine.

## 10. Accessibilité

- Les caractères brouillés et les amas sont `aria-hidden` ; chaque paragraphe déchiffré expose son vrai texte ; un paragraphe encore brouillé est annoncé « paragraphe scellé ».
- Chaque amas vivant est un `button` avec un nom clair (« Nœud, 5 questions, relique rare à la clé »).
- Le panneau est une fenêtre modale (`role="dialog"`, focus piégé, retour du focus sur la page), comme `openModal`.
- Contrastes ≥ 4,5:1 pour tout texte lisible ; le texte brouillé est décoratif.

## 11. Données et migration

- Pas de nouvelle clé ; `activeRun` garde sa structure (`acte`, `etape`, `map`, `currentRoom`…). La position dans le texte se déduit de `acte` et `etape`.
- Champs éventuels ajoutés au run (ex. segments ratés de la rencontre en cours) : optionnels, absents des anciens runs, valeurs par défaut sûres.
- Un run commencé avant la mise à jour s'ouvre directement sur la nouvelle page, au bon paragraphe, avec sa rencontre en cours dans le panneau.
- `bestRunReach` est réutilisé pour la ligne de record.

## 12. Tests à ajouter (au minimum)

- Départ : aucun défilement à 390 × 844 (hauteur du contenu ≤ hauteur visible), pas d'accordéon, bouton « ? » présent, marque-page de relique présent.
- Toucher un amas de l'étape 1 démarre le run et ouvre la bonne rencontre.
- Les rencontres de l'étape en cours sont des boutons vivants, les autres sont inertes.
- Une bonne réponse déchiffre exactement un segment ; une mauvaise n'en déchiffre aucun.
- Fin d'un acte : le feuillet suivant s'affiche et la carte de l'acte suivant est utilisée.
- Un ancien `activeRun` (v3) s'affiche sans erreur.
- Animations coupées si mouvement réduit ; aucun « tofu » mesurable (largeur des glyphes non nulle).
- Les tests existants du Run sont adaptés là où ils visaient le billet, la carte ou la scène.

## 13. Laissé au constructeur

- Le découpage exact du code (nouvelles fonctions de rendu, réutilisation des salles dans le panneau).
- L'alphabet de brouillage précis et l'algorithme de forme des amas (dans le respect du §8).
- Le texte des 21 paragraphes et des deux fins (dans le respect du §5), soumis à l'utilisateur avant la mise en ligne.
- Les dimensions fines du panneau, tant que le départ tient sans défilement et que le paragraphe reste visible pendant un combat.
- Le découpage en étapes de livraison (par exemple : page et départ d'abord, puis panneau et déchiffrement, puis transitions).
