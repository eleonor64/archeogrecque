# Guide design d'Agora

Notes tirées des articles que tu m'as envoyés (déc. 2026), triées pour Agora : une appli **pour toi et 1 ou 2 personnes**, pas un produit à vendre. Ce qui sert au marketing, au SEO, aux abonnements ou à « faire payer » est écarté (liste en bas).

---

## 1. Partir d'une idée, pas d'un adjectif

Ne jamais demander « propre », « minimal », « premium ». Partir d'un **objet ou d'un monde** qui colle à l'appli, et en tirer la typo, la mise en page, les couleurs, les dessins et les mouvements.

**La phrase d'Agora** (à relire avant chaque écran) :

> *Une liseuse de disquettes en plexi, alimentée par une gemme, qui range tes cours comme des fiches d'archive : on insère un semestre, on lit, on se teste, on part en expédition.*

Tout ce qui ne sert pas cette phrase est suspect. Exemple de test : « est-ce qu'on pourrait trouver ce composant tel quel dans une appli de banque ? » Si oui, il lui manque un morceau du monde d'Agora (un tampon, un intercalaire, une ombre papier, un ticket…).

**Un symbole doit vouloir dire une chose qu'on peut dire à voix haute.** La gemme = « l'énergie du semestre ». La disquette = « un cours ». Le tampon = « c'est corrigé ». Si l'explication devient « ça représente la connaissance et la croissance », on revient à la phrase.

**Viser le précis, pas le bizarre.** « Rends-le unique » donne de l'étrange pour l'étrange. Un détail vrai (le n° d'inventaire d'une œuvre, la date du CM, la cote d'une fiche) vaut mieux qu'un effet.

## 2. Méthode de travail (toi + moi)

1. **Concept** : la phrase ci-dessus, ou une sous-phrase pour la nouvelle fonction.
2. **Trois directions** avant d'en choisir une. Je ne dois pas construire tout de suite sur la première idée : je montre 3 pistes vraiment différentes, je recommande une, tu choisis.
3. **Dessin / code**.
4. **Rendu réel** : capture à 390 px (iPhone) et 1280 px, clair et sombre. Jamais juger depuis le code.
5. **Critique** : le test à l'aveugle (§6) + la liste des tics (§3).
6. **Affiner**. Si c'est trop générique, on refait un passage.

## 3. Les tics « appli générée » à éviter

- Les mêmes cartes arrondies répétées partout, en grille.
- Les dégradés doux partout (fond, boutons, bannières).
- La mise en page « tableau de bord » : 3 chiffres en tuiles + une liste.
- Une hiérarchie faible : tout à la même taille, la même graisse.
- Des espacements irréguliers.
- Le logo « goutte abstraite », le nom en minuscules arrondies.
- Une couleur vive par élément.

Agora a déjà ses antidotes, à garder : coins de 2 px, ombres nettes décalées, intercalaires, tickets, gros chiffres façon affiche suisse, dessins faits main.

## 4. Couleur

### Règles retenues

| Règle | Dans Agora |
|---|---|
| **Une couleur de marque, beaucoup de neutres** | Aqua Splash (Pantone 2027) est LA couleur. Le reste : Cloud Dancer (Pantone 2026), papier, encre teintée d'aqua. |
| **60 / 30 / 10** | 60 % fond (Cloud Dancer ; noir complet en sombre), 30 % encre et surfaces (#14262A), 10 % accent (Aqua Splash). L'accent marche parce qu'il est rare. |
| **Une échelle au lieu d'inventer des teintes** | Chaque couleur a ses marches 50 → 900. Pour un survol ou un fond clair, on prend une marche, on n'invente pas un nouveau code hex. |
| **Nommer par rôle** | `--accent`, `--text-2`, `--danger`, pas `--orange` ou `--gris-500`. Le mode sombre et les changements deviennent faciles. |
| **Une seule couleur pour ce qui se touche** | Aqua Splash = ce qui se touche (bouton principal, progression). Ne pas la mettre sur un titre décoratif ou une icône au hasard. |
| **Rouge = erreur, vert = réussite, rien d'autre** | Ne pas les réutiliser pour décorer une disquette. |
| **Contraste ≥ 4,5:1 pour le texte** | Surtout les petits textes gris sur Cloud Dancer. L'aqua est clair : texte foncé dessus, et un aqua foncé (#1F6F75) quand il sert de texte. |
| **Jamais la couleur seule** | Bonne/mauvaise réponse = couleur + ✓/✗ + mot. Déjà en place, à garder pour tout nouvel écran (Run, gemme, stats). |
| **Juger en place, pas en nuancier** | Une couleur se choisit sur la vraie capture, à côté de ses voisines. |
| **Atténuer presque tout, un seul moment vif** | Par écran, une seule chose a le droit d'être saturée. Avec la gemme, c'est elle. |

### Petits détails qui comptent

- **Jaune et bleu à même « luminosité » ne se voient pas pareil.** Le jaune terre paraît plus clair qu'il ne l'est, le bleu de Delft plus foncé. Régler à l'œil.
- **Teinter les gris.** Nos neutres tirent légèrement vers l'aqua (encre #14262A) : pas de gris pur #808080.
- **Teinter les ombres.** Nos ombres papier restent nettes et décalées (3 px 3 px 0), mais dans l'encre teintée #14262A plutôt qu'en noir pur ; sur un fond coloré, l'ombre prend la teinte du fond.
- **Le test en noir et blanc.** Passer l'écran en gris : si on ne voit plus ce qui est important, on compte trop sur la couleur.

### Mode sombre

**Fond noir complet #000000**, comme Twitter/X, TikTok, YouTube et Livres d'Apple que tu utilises tous les jours (choix du 2026-12-09, contre le conseil « pas de noir pur » des articles). La profondeur vient des surfaces gris Apple (#1C1C1E, #2C2C2E), le texte est #F5F5F7 et le secondaire #98989F. Les ombres papier décalées deviennent gris foncé #3A3A3C, sinon elles disparaissent sur le noir. L'aqua reste pleine sur le noir, avec du texte noir posé dessus.

**Dégradés granuleux (2026-12-10).** Pas de marbre ni de dégradé en fond, ni dans l'appli ni au lancement (essayé en v0.4.98, retiré à la demande). Les dégradés granuleux de la famille M1b vont sur les boutons d'interface (v0.4.98), une famille par rôle : **Aurore** (pêche → Very Peri) pour les actions principales, **Lagune** (Aqua → lavande) pour la révision, Entraîner et les interrupteurs, **Braise** (Illuminating → pêche → rose) pour le Run. Sombre : saturé, texte blanc avec une légère ombre. Clair : pastel, texte encre, **sans contour noir** (ombre décalée seule). Les boutons secondaires restent sobres.

**Stats en carnet de bord (v0.5.00).** Les blocs de Stats sont des pages lignées, tenues par un bout de scotch en dégradé. Les grands chiffres sont surlignés au marqueur (une famille par tuile : Lagune, Braise, Aurore, Aqua→Peri). Les barres de séance prennent le dégradé de leur intercalaire ; le meilleur jour des 14 derniers est en Braise. Trois annotations manuscrites en Very Peri, calculées sur les données (tuiles, séance la plus faible, meilleur jour), jamais inventées.

**Classeur C1 et disquettes (v0.4.99).** Intercalaires : une seule coulée Aqua → Very Peri → rose → pêche → Illuminating, chaque intercalaire en prend une tranche, avec du grain ; le tampon de la fiche et la marge suivent leur intercalaire. Numéro en encre ou en blanc selon la teinte du milieu (≥ 4,5:1). Disquettes : un dégradé granuleux par cours, étiquette blanche simple. **Chapka (v0.5.00).** Le personnage dessiné s'appelle Chapka. Sa « forme » (0–100) se calcule sur les 14 derniers jours de `activityLog` : un jour révisé ajoute 8 + nombre de cartes (35 au plus), un jour passé sans réviser retire 12, aujourd'hui ne retire jamais rien. Quatre humeurs, quatre poses déjà dessinées : boude (0–19), assoupie (20–44), en forme (45–79), rayonnante (80–100). Badge B3 : l'avatar dans un anneau Very Peri qui se remplit comme une tirelire, l'icône du rang après le nom. Avatar au choix : Chapka sur cinq fonds de photo, ou un emoji du thème (l'humeur passe alors par l'anneau et la ligne de texte). Papier de Chapka : grain fin, masqué sur sa silhouette. **Trames T1** : grain fin sur un dégradé doux, plus de tramage pixel (Bayer) ni de demi-teinte à points.

### Chaque état se dessine

Bouton et champ : normal, survol, appuyé (enfoncé de 2 px), focus (contour visible au clavier), désactivé. En général, c'est la même couleur une marche plus claire ou plus foncée.

### Palette (Pantone de l'année, 2027 en tête)

| Rôle | Couleur | Pantone |
|---|---|---|
| Fond | Cloud Dancer #F0EEE9 | 2026 |
| Encre | #14262A (teintée d'aqua) | — |
| Ce qui se touche | Aqua Splash #85CED1 (texte : #1F6F75) | 2027 |
| Révision | Very Peri #6667AB | 2022 |
| Stabilo | Illuminating #F5DF4D | 2021 |
| Tickets, autocollants | Peach Fuzz #FFBE98 | 2024 |
| Étiquettes papier | Mocha Mousse #A47864 | 2025 |
| Erreur (réservée, toujours avec ✗) | Viva Magenta #BB2649 | 2023 |

Gemmes des semestres, chacune avec sa taille (toujours anguleuse) : S1 Mocha Mousse en taille émeraude, S2 Peach Fuzz en poire, **S3 Aqua Splash en brillant (semestre en cours, celui des disquettes 01 à 03)**, S4 Cloud Dancer en prisme de quartz (février 2027), S5 Very Peri en marquise, S6 Illuminating en trillion.

Le lecteur doit ressembler à un vrai lecteur : fente en haut d'où dépasse la disquette, mécanique visible à travers le plexi (moteur, rails, tête), voyant « LECTURE », bouton d'éjection. La pierre est sertie à droite dans un chaton octogonal à quatre griffes.

**Lumière de la gemme** (le côté magique) :
- un halo de la teinte de la pierre, qui respire lentement (3,4 s) ;
- un reflet blanc qui traverse les facettes ;
- deux éclats en étoile à 4 branches qui scintillent en décalé.

Seule la pierre choisie a le halo et le reflet ; les semestres à venir sont pâles et sans lumière. Tout s'arrête si l'iPhone demande de réduire les animations. Ces boucles d'ambiance ne sont pas concernées par la règle des 400 ms, qui vaut pour les réponses aux gestes.

## 5. Le monde d'Agora (ce qui doit revenir partout)

Comme une marque qui répète un seul « mouvement de couleur » sur tous ses supports, Agora répète :

- **L'objet** : la liseuse en plexi transparent et ses disquettes.
- **Le papier** : fiches, intercalaires, tickets, tampons, autocollants, découpes anguleuses à ombre nette.
- **Aqua Splash** comme seul accent (plus de terre cuite depuis le 2026-12-09).
- **Les dessins de l'utilisateur** (traits simples) plutôt que des illustrations génériques.
- **Nouveau, à valider : la gemme** (voir §7), seul endroit où les reflets irisés sont permis.

## 6. Vérifier son travail

- **Rendu à la vraie taille** : 390 px et 1280 px, clair et sombre, polices système d'Apple.
- **Test à l'aveugle** : donner une capture à un agent neuf qui ne connaît rien d'Agora et demander « c'est quoi ? pour qui ? qu'est-ce que tu retiens ? qu'est-ce qui fait générique ? ». Si la réponse ne ressemble pas à la phrase du §1, le monde n'est pas encore à l'écran.
- **L'icône à 16 px** : la gemme et la disquette doivent rester lisibles en tout petit (favicon, icône d'appli).
- **Les choses ennuyeuses** : contraste, débordements à 390 px, textes coupés, cibles tactiles ≥ 44 px.

## 7. Piste : la gemme (« gempunk »)

**Idée** : une gemme taillée, posée dans la liseuse, fournit l'énergie qui fait tourner les disquettes. Changer de gemme = changer de semestre. Esprit solarpunk (technologie douce, artisanale, lumineuse), mais l'énergie vient de pierres taillées au lieu du soleil.

**Ce qu'on garde des planches « exante »** : des solides à facettes (low-poly) aux reflets irisés, chaque pierre avec son dégradé propre (cuivre, lilas, bleu-rose…), et des motifs de fines lignes concentriques.

**Comment l'intégrer sans tomber dans les tics du §3** :
- La gemme est le **seul** élément irisé de l'appli : le reste reste papier, plexi et aqua.
- Facettes dessinées en SVG (vrais polygones, arêtes nettes), pas un flou dégradé.
- Une teinte de gemme par semestre ; la couleur d'accent de l'interface reste Aqua Splash.
- Un grain léger sur les dégradés pour éviter le rendu « plastique ».

Piste retenue (2026-12-09) : **cœur de la liseuse**. Gemme dans une fenêtre ronde du flanc ; la toucher ouvre l'« écrin des semestres » (S1 à S6, une pierre par couleur Pantone). Maquette : https://claude.ai/artifact/XSmgdyKLvz9JHrbmmn4yUa

## 8. Écarté (pas pour Agora)

- SEO, page d'accueil marketing, partage social.
- Psychologie du prix, abonnements, « faire riche pour vendre ».
- Analyse des couleurs des concurrents (« prendre la couleur que personne n'a ») : pas de concurrents ici, la palette vient des couleurs Pantone de l'année.
- Charte de marque complète, fichiers de logo pour imprimeur.
- Accessibilité à grande échelle au-delà des bases du §4 et §6 (on garde contraste, couleur jamais seule, focus clavier).

## 9. Mouvement (v0.4.91)

Règles : rien qu'on attend ne dure plus de 400 ms ; **ressorts** pour ce que le doigt touche ou fait arriver, **courbes** pour ce que l'appli fait seule ; entrée, sortie et tap ont des réglages distincts (la sortie est toujours plus courte) ; tout est coupé si l'iPhone demande de réduire les animations.

| Moment | Rôle du mouvement | Ce qui bouge, dans quel ordre | Durée · courbe | Au lieu du défaut paresseux |
|---|---|---|---|---|
| Changer d'onglet | dire « tu es ailleurs » sans faire attendre | les 5 premiers blocs montent de 8 px et apparaissent, l'un après l'autre (+35 ms) | 220 ms · courbe douce | fondu de toute la page, ou rien |
| Accueil : gros chiffres | donner envie, montrer que ça bouge | chaque chiffre compte de 0 à sa valeur, décalés de 60 ms | 380 ms · décélération | chiffre posé d'un coup |
| Accueil : barre de maîtrise | relier le % à la barre | la barre se remplit depuis 0 après les chiffres | 400 ms · décélération, +120 ms | barre déjà pleine |
| Disquette insérée | confirmer la lecture | la disquette descend (existant), puis le voyant clignote 2 fois et la pierre s'allume | 320 ms + 2×120 ms | voyant fixe |
| Ouvrir une fenêtre | faire « sortir » l'objet | fond qui s'assombrit, puis la boîte qui monte de 12 px (feuille du bas : 40 px) | fond 180 ms · boîte 260 ms · ressort | apparition sèche |
| Fermer une fenêtre | rendre la main vite | la boîte descend et s'efface avec le fond | 150 ms · accélération | disparition sèche |
| Écrin : les pierres | montrer qu'il y a 6 objets | les pierres éclosent en cascade (échelle 0,6 → 1), 30 ms d'écart | 260 ms · ressort | grille posée |
| Écrin : pierre non insérable | dire non sans texte rouge | la pierre tremble 3 fois de côté | 240 ms · secousse | message seul |
| Pierre sertie (après choix) | « clac » dans le chaton | la pierre tombe de 14 px, dépasse un peu (1,12) et se pose, le halo flashe | 320 ms · ressort | changement instantané |
| Billet « Prochaine étape » | inviter au tap | le billet glisse de 10 px et se penche à sa place, après les chiffres | 280 ms · ressort, +160 ms | billet statique |
| Onglet actif (barre du bas) | suivre le doigt | le trait au-dessus de l'onglet s'étire depuis le centre | 200 ms · ressort | trait qui apparaît |
| Lancement de l'appli (v0.4.93, « Allumage ») | prolonger l'icône qu'on vient de toucher | fond noir, les 10 facettes du bord du cœur s'allument en faisant le tour (+28 ms), la table puis le halo, puis fondu vers l'appli | 240 ms par facette, ≈ 620 ms puis fondu 200 ms · décélération | écran blanc ou logo figé |
| Onglets Cours, Entraîner, Run, Stats (v0.4.93) | aucun : pas de cascade haut-bas, seuls certains objets bougent | — | — | (décidé à l'usage : la cascade reste propre à l'accueil) |
| Gros chiffres (cartes à revoir, séances, % maîtrisé, 4 tuiles des Stats) | donner envie | comptent de 0 à leur valeur en gardant l'unité (« 12 j »), +40 ms entre tuiles | 380 ms · décélération | chiffre fixe |
| Boîtes de Leitner, barres d'activité | lire une quantité | chaque barre pousse depuis sa base, de gauche à droite (+40 ms ; +15 ms pour les jours) | 320 ms · ressort / 300 ms · décélération | barres déjà hautes |
| Vignettes de modes, succès, reliques, tuiles | montrer qu'il y a des objets à prendre | éclosion 0,85 → 1 en série (+30 ms) | 240 ms · ressort | grille posée |
| Classeur : changer de séance | feuilleter un vrai classeur | la page tourne autour des anneaux : séance suivante, l'ancienne feuille se soulève et part vers la gauche (0 → −100°, elle s'assombrit) ; séance précédente, la feuille revient de la gauche et se rabat ; intercalaires immobiles, page rognée au bord de la feuille (v0.4.95) | 360 ms · courbe en S · intercalaire 200 ms · ressort | feuille remplacée d'un coup |
| Stats : badge de rang | objet suspendu à un cordon | le badge se balance depuis le haut (−4° → −1°, sans sortir des marges) et se stabilise | 400 ms · ressort | badge posé |
| Barres de progression (séance, XP du rang) | relier le % à la barre | remplissage depuis 0 | 400 ms · décélération, +160 ms | barre déjà pleine |
| Run : Chapka dort (v0.5.00) | quelqu'un qui dort en attendant le départ | sous le billet, Chapka respire (corps +1,2 % en largeur, +2,8 % en hauteur, ancré aux pieds) ; trois « z » manuscrits montent de 70 px et s'effacent, décalés de 1,2 s | boucle d'ambiance 3,6 s (pas une réponse au toucher) | posée, immobile, avec ses « zzz » dessinés |
| Run : toucher Chapka / composter | un sursaut | petit saut de 14 px avec −3°, retombe en ressort, puis se rendort | 340 ms · ressort | rien |
| Stats : surligneur des chiffres (carnet, v0.5.00) | un coup de marqueur | sous chaque grand chiffre, la bande de surligneur s'étire de gauche à droite | 300 ms · ease-out · +60 ms par tuile, à +160 ms | bande déjà posée |
| Stats : annotations manuscrites (carnet) | quelqu'un qui écrit dans la marge | la note se dévoile de gauche à droite (rideau), une seule fois à l'arrivée | 360 ms · ease-out · à +260 ms | note déjà écrite |
| Stats : anneau de forme du badge (v0.5.00) | une tirelire qui se remplit | l'anneau autour de l'avatar se remplit de 0 à la forme du jour | 400 ms · ease-out · à +160 ms | anneau déjà rempli |
| Accueil : disquette (D3 + reflet, v0.4.99) | une disquette qu'on enfonce dans le lecteur | à chaque arrivée sur l'accueil, la disquette ressort d'un cran (−12 px) puis le lecteur l'avale (+4 px, retour à 0) ; un reflet blanc balaie le plastique en dégradé ; la diode clignote deux fois | 380 ms · ressort · reflet 360 ms à +120 ms · diode 120 ms × 2 à +320 ms | disquette posée, sans reflet |
| Run : billet de métro (arrivée) | un ticket qu'on pose sur la table | le carton arrive en pivotant (−10° → −2°, monte de 24 px) ; les pastilles I et III éclosent (+200 / +300 ms) ; la carte holo de la relique vient se coller de droite (16° → 5°) | 320 ms · ressort · pastilles 220 ms · carte 300 ms à +240 ms | billet posé |
| Run : choix de la relique | changer de carte | le talon choisi se soulève de 3 px ; la carte holo se rabat sur le billet avec la nouvelle relique (−4°, −10 px, 0,92 → 1) | 160 ms · ressort / 260 ms · ressort | changement immédiat |
| Run : composter et partir | poinçonner un ticket | une perforation ronde apparaît sur le carton (0 → 1) et la carte holo se soulève (9°), puis la carte de l'acte arrive | 220 ms · ressort + 260 ms à +100 ms (total 360 ms) | départ immédiat |
| Run : ligne du record | rappeler le défi | rien : la ligne est posée avec les cases, sans animation à elle | — | — |
| Run (livre crypté, v0.5.10) : amas vivant | une chose qui respire | respiration (échelle 1 → 1,04), oscillation ±2°, halo ; ~10 % des lettres changent de caractère toutes les 140 ms | boucle d'ambiance 2,4 s (pas une réponse au toucher) | immobile, halo fixe |
| Run : toucher un amas | il se réveille | saut à ressort, puis le panneau monte | 120 ms + 320 ms · ressort | panneau direct |
| Run : bonne réponse | l'encre se remet en place | vague de déchiffrement du segment, gauche → droite ; lettres qui quittent l'amas | ≤ 380 ms par segment | texte remplacé d'un coup |
| Run : mauvaise réponse | l'amas frappe | élan vers le bas de l'amas, tremblement de la page, « −N PV » | 340 ms · ressort | « −N PV » seul |
| Run : fin de rencontre | on referme | le panneau redescend, le reste du paragraphe se déchiffre, la page glisse vers le paragraphe suivant | 280 + 380 + 300 ms | direct |
| Run : panneau qui redescend | rendre la page, vite | le panneau descend sous le bord de l'écran et le voile s'efface (sortie plus courte que l'entrée) | 280 ms · accélération | panneau retiré d'un coup |
| Run : Sceau brisé | une page qui tourne | l'amas éclate en lettres, puis la page tourne (`.page-flip`) | 300 + 380 ms | feuillet suivant affiché |

Le lancement est la seule séquence au-delà de 400 ms : rien ne l'attend (l'appli se charge dessous) et un toucher la passe.

Run (livre crypté) : la fin de rencontre et le Sceau brisé enchaînent plusieurs temps, mais chacun reste sous 400 ms et le déchiffrement ne bloque jamais la saisie : on peut répondre à la question suivante pendant qu'il se termine.

(Les lignes « billet de métro », « choix de la relique », « composter », « Chapka dort » et « toucher Chapka » décrivent le Run d'avant la v0.5.10 : elles restent pour mémoire, le Run ne les joue plus.)

## 10. Run : chronique cryptée (v0.5.10)

Phrase : *le Run est un livre trouvé, scellé par des gemmes ; on le lit en le déchiffrant.*

- **Monde.** Une chronique d'un monde creux sous la croûte (gemmes, strates, neuf rivières, passeurs, gemmes qui gardent la mémoire des morts). Un narrateur dit « je », jamais nommé. Ni noms de lieux, ni croyances réelles, ni Chapka : ce n'est pas l'histoire du joueur. Une ou deux phrases sobres par paragraphe ; 3 feuillets × 7 paragraphes (une ouverture lisible + six étapes, la sixième est le Sceau), plus deux fins courtes.
- **Vocabulaire.** « Feuillet I/II/III » pour les actes. Épreuve = **Écho**, élite = **Nœud**, marché = **Passeur**, repos = **Halte**, événement = **Fissure**, boss / siège = **Sceau**. Les légendes disent ces mots en clair (« Écho · 3 questions »), sans emoji ni icône de jeu.
- **Page.** Papier ligné du carnet de Stats, grain, largeur de lecture (≈ 620 px). Passé déchiffré (le mot de la rencontre souligné), étape en cours brouillée avec ses amas vivants, suite brouillée avec ses amas endormis, Sceau en bas. Le départ tient dans un écran : toucher un amas lance le run.
- **Amas.** Des mots du paragraphe, brouillés et empilés en forme ; la forme vient de l'id de la rencontre (même forme au rechargement). Écho petit et rond, Nœud gros et hérissé (Braise), Passeur un mot bordé d'or, Halte un mot qui luit (Lagune), Fissure une ligne fendue avec « ? », Sceau grand et circulaire (Aurore). Vivant : respire, quelques lettres changent ; endormi : gris, immobile. La forme n'est jamais le seul indice : chaque amas a sa légende. Brouillage avec des glyphes présents partout (latin étendu, grec, cyrillique, ▒▓), testés contre le « tofu ».
- **Panneau.** Une rencontre s'ouvre dans un panneau de papier qui monte du bas (≈ 60 % de l'écran, 92 % pour la rédaction et la forge) ; la page reste visible au-dessus. Pas de fuite en plein combat ; il redescend sur « Continuer ». La fin du run s'y affiche aussi : la fin de la chronique sur la page, le bilan dans le panneau, « Rouvrir le livre ».
- **Déchiffrement.** Un segment du paragraphe par question : une bonne réponse le déchiffre en vague (gauche → droite), une mauvaise le laisse brouillé ; à la fin de la rencontre, les ratés se déchiffrent en **encre pâlie** (≥ 4,5:1, trace de l'erreur). Le déchiffrement ne bloque jamais la saisie.
- **Page qui tourne.** Au Sceau brisé, l'amas éclate en lettres, puis la page du feuillet (déchiffrée, encre pâlie comprise) tourne comme une feuille du classeur ; dessous, le feuillet suivant est déjà là, son ouverture lisible.
- **Réduire les animations / mode test.** Amas immobiles, texte remplacé d'un coup, panneau direct, feuillet suivant affiché sans page qui tourne ; une mauvaise réponse montre seulement « −N PV ».
