# Run « chronique cryptée » : plan de construction

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal :** remplacer l'onglet Run (billet, carte à pastilles, scène de combat) par une page de chronique cryptée qu'on déchiffre, avec des amas de mots pour rencontres et un panneau qui monte du bas.

**Architecture :** tout reste dans `index.html`. Un nouveau bloc « Chronique » (texte, brouillage, amas) alimente un nouveau rendu de page (`renderRunPage`) qui remplace `renderRunMap` et l'écran de lancement ; les salles existantes (`renderRunRoom`, `renderBossRoom`, fin de run) écrivent dans un panneau (`#run-panel`) au lieu de `#app-main`. La logique de jeu (`enterRunNode`, `advanceRunStep`, `generateActMap`, récompenses) ne change pas.

**Tech Stack :** HTML/CSS/JS sans dépendance, PWA (`sw.js`), tests intégrés `runSelfTests()`.

**Spec :** `docs/superpowers/specs/2026-12-10-run-livre-crypte-design.md` (à lire en entier avant la tâche 1).

## Global Constraints

- Aucune ressource externe dans `index.html` (SVG en data URI permis).
- Clé localStorage `archeo_grecque_v2_state` inchangée ; tout nouveau champ via `defaultState` + `migrateState`, optionnel pour les anciens runs.
- Un test par changement dans `runSelfTests()` (préfixe **P19.x** pour ce chantier) ; mettre à jour la ligne « Tests : … (N tests) » du CHANGELOG.
- Animations < 400 ms pour ce qui répond à un geste, ressorts au toucher ; tout coupé si `!motionOK()` / `runReduced()` et en mode `?test=1`.
- Lignes de timing de la spec §9 recopiées dans DESIGN.md §9 **avant** le code d'animation (tâche 1).
- Vocabulaire exact : « Feuillet I/II/III », « Écho », « Nœud », « Passeur », « Halte », « Fissure », « Sceau ». Aucun emoji ni icône de jeu dans les légendes des amas.
- Chapka n'apparaît nulle part dans l'onglet Run.
- Version visée : `APP_VERSION "0.5.10"`, `APP_CACHE` et `CACHE` de `sw.js` = `"agora-v4.22"`.
- **Pas de commit pendant les tâches** : l'utilisateur committe/pousse seulement sur « Oui, mets en ligne ». Chaque tâche finit par un point de contrôle (tests verts), pas par un commit. Ne jamais ajouter `.agents/`, `.claude/`, `skills-lock.json`.
- Vérifier visuellement à 390 px et 1280 px, clair et sombre (`.claude/launch.json` → serveur `agora`, port 8765).

## Review Focus

1. **Run en cours d'une version précédente, en pleine salle** (`currentRoom` non nul, `v: 3`) : la page s'ouvre au bon feuillet et le panneau s'ouvre directement sur la salle, sans erreur. → test P19.9 (tâche 6).
2. **Double toucher pendant un déchiffrement** (répondre deux fois avant la fin de la vague) : une seule réponse comptée, un seul segment déchiffré. → test P19.7 (tâche 5).
3. **Glyphes de brouillage absents d'une police** (« tofu ») : aucun caractère de `CHRON_GLYPHS` ne doit avoir une largeur nulle ou égale à celle du glyphe de remplacement. → test P19.1 (tâche 1).
4. **Petit écran + paragraphe long + 3 amas** : le départ ne défile pas et les amas ne débordent pas de la page. → test P19.4 (tâche 3).
5. **Encre pâlie en sombre** : le texte des segments ratés reste ≥ 4,5:1 sur le fond en clair et en sombre. → test P19.8 (tâche 5).

## Repères dans le code actuel

- Lancement / page : `renderRun(main)` (≈ l. 9120 ; garde « autre disquette » et « cours trop court » à conserver), billet `#xt-go`, `#chapka-nap`.
- Carte : `renderRunMap` (≈ 9558), `runMapHtml` (≈ 9393), `runNodeLabels`, `runPlaceOf`, `RUN_TYPE_COLORS`.
- Salles : `enterRunNode` (9060), `renderRunRoom` (9697 ; épreuve/élite, agora 9863, repos 9944, événement 10021), `renderBossRoom` (10185), `advanceRunStep` (9639), `renderRunEndScreen` (10350), `runHudHtml(run, compact)` (9438), `runJuice` (9527).
- Départ : `startNewRun(starterItemId)` (8954), `generateActMap(actNum, inv)` (8931).
- Page qui tourne : `.page-flip` / `.page-ghost` (CSS l. 2092, JS ≈ 5946).
- Tests : `runSelfTests()` (10697), aide `t(name, fn)` (retour `true` = OK, sinon texte du détail).

---

### Task 1: La chronique (texte, brouillage, segments) + timing DESIGN.md

**Files :** Modify `index.html` (nouveau bloc après `RUN_ART` / fonctions Chapka ; tests en fin de `runSelfTests`), `DESIGN.md` §9.

**Interfaces :**
- Produces :
  - `CHRONIQUE = { feuillets: [ { ouverture: string, paras: string[6] } ×3 ], victoire: string, defaite: string }` — `paras[5]` est le paragraphe du Sceau.
  - `CHRON_GLYPHS: string` — alphabet de brouillage (latin étendu, grec, cyrillique, `▒▓`), sans emoji.
  - `chronRand(seed: string) -> () => number` — PRNG déterministe (mulberry32 sur un hash de la chaîne).
  - `scrambleText(text: string, seed: string) -> string` — même longueur, espaces et ponctuation conservés, chaque lettre remplacée par un glyphe de `CHRON_GLYPHS`.
  - `chronSegments(text: string, n: number) -> string[]` — `n` morceaux, coupés aux espaces, longueurs les plus égales possibles, `join(" ")` redonne le texte.
  - `chronPara(acte: 1|2|3, etape: 1..6) -> string`.

- [ ] **Étape 1 : écrire le texte** (21 paragraphes + 2 fins) dans `CHRONIQUE`, en respectant la spec §5 (1–2 phrases sobres, « je » jamais nommé, aucun nom de lieu ni de croyance réelle, neuf rivières, passeurs, gemmes-mémoire, encre brouillée par les gemmes). Le garder dans un bloc facile à relire pour l'utilisateur.
- [ ] **Étape 2 : recopier les 6 lignes du tableau de la spec §9 dans DESIGN.md §9**, plus une ligne « Panneau qui redescend » si elle n'y figure pas.
- [ ] **Étape 3 : tests (rouges)**
  - `P19.1 Chronique : 3 feuillets × 6 paragraphes + ouvertures + 2 fins ; brouillage déterministe, même longueur, espaces gardés ; segments recollables ; aucun glyphe vide`
    - `CHRONIQUE.feuillets.length === 3 && every(f => f.ouverture && f.paras.length === 6)`
    - `scrambleText(s, "a") === scrambleText(s, "a")`, `!== scrambleText(s, "b")`, même `.length`, positions des espaces identiques, aucune lettre de `s` à sa place d'origine.
    - pour n ∈ {3,4,5,6} : `chronSegments(p, n).length === n` et `.join(" ") === p` pour chaque paragraphe.
    - glyphes : dans un `<span>` hors écran, chaque caractère de `CHRON_GLYPHS` a une largeur > 0 et ≠ largeur de `"￿"`.
    - aucun texte de `CHRONIQUE` ne contient « Chapka ».
- [ ] **Étape 4 : implémenter** les fonctions ci-dessus.
- [ ] **Étape 5 : point de contrôle** — dans la preview `http://localhost:8765/index.html?test=1`, console : `runSelfTests()` → tous verts, P19.1 compris.

### Task 2: Les amas (créatures typographiques)

**Files :** Modify `index.html` (fonctions + CSS `.amas*`).

**Interfaces :**
- Consumes : `scrambleText`, `chronRand` (tâche 1).
- Produces :
  - `RUN_LIVRE = { epreuve: "Écho", elite: "Nœud", agora: "Passeur", repos: "Halte", evenement: "Fissure", boss: "Sceau" }`.
  - `amasLegend(node, run) -> string` — ex. « Écho · 3 questions », « Nœud · 5 questions · relique rare », « Passeur · échanges », « Halte · repos », « Fissure · ? », « Sceau · 6 questions » (nombre de questions selon la logique actuelle : ascension ≥ 4 → 4 pour un Écho ; Sceau = siège 6 ou boss 4 étapes).
  - `amasHtml(node, run, state: "awake"|"asleep"|"gone") -> string` — `awake` : `<button type="button" class="amas amas-<type> is-awake" data-pick-node="<id>" aria-label="<légende longue>">` ; `asleep` : `<span class="amas … is-asleep" aria-hidden="true">` ; `gone` : chaîne vide. Le contenu des lettres est `aria-hidden`, la légende courte visible en clair sous l'amas (`.amas-cap`).
  - `amasTick(root: Element) -> void` — lance le frémissement (≈10 % des lettres des amas `.is-awake` changent toutes les 140 ms) ; un seul intervalle global, arrêté quand plus aucun `.is-awake` n'est dans le DOM ; ne fait rien si `!motionOK()`.
- Formes (spec §8) : Écho 3 lignes courtes arrondies ; Nœud 5–6 lignes irrégulières, lettres débordantes, teinte Braise ; Passeur un mot bordé d'or (Illuminating) ; Halte un mot, lueur Lagune ; Fissure une ligne fendue + « ? » ; Sceau grand et circulaire, dégradé Aurore discret. Graine = `node.id`.

- [ ] **Étape 1 : tests (rouges)**
  - `P19.2 Amas : 6 formes, légendes au vocabulaire du livre sans emoji, déterministes ; vivant = bouton nommé, endormi = inerte`
    - pour chaque type : `amasHtml(n, run, "awake")` contient `data-pick-node` et un `aria-label` qui commence par `RUN_LIVRE[type]` ; deux appels donnent la même chaîne.
    - `amasHtml(n, run, "asleep")` ne contient ni `<button` ni `data-pick-node`.
    - aucune légende ne matche `/\p{Extended_Pictographic}/u`.
- [ ] **Étape 2 : implémenter** `RUN_LIVRE`, `amasLegend`, `amasHtml`, `amasTick` et le CSS (respiration 2,4 s, oscillation ±2°, halo sur `.is-awake` ; gris immobile sur `.is-asleep` ; tout figé sous `@media (prefers-reduced-motion: reduce)` et `body.reduce-motion` si cette classe existe).
- [ ] **Étape 3 : point de contrôle** — `runSelfTests()` vert.

### Task 3: La page du feuillet + le départ sans défilement

**Files :** Modify `index.html` (`renderRun`, `startNewRun`, nouvelle `renderRunPage`, CSS `.livre*`, suppression du billet et de `#chapka-nap` de l'onglet Run).

**Interfaces :**
- Consumes : tâches 1–2 ; `runHudHtml(run, true)` ; `generateActMap(1, inv)`.
- Produces :
  - `startNewRun(starterItemId, map?)` — si `map` est fourni, il devient `run.map` de l'acte I (sinon comportement actuel).
  - `runDraft: { map, starterId } | null` — variable de module : la carte de l'acte I tirée pour la page de départ, gardée tant qu'on reste sur l'onglet (régénérée si `null`).
  - `renderRunPage(main, run|null) -> void` — rend `.livre` : barre (`runHudHtml` si run, sinon ligne « Feuillet I · record » + `?`), puis la page `.livre-page` avec, pour l'acte courant : ouverture lisible, paragraphes `etape < courante` déchiffrés (`.lp-done`, mot de la rencontre choisie souligné `.lp-word`), paragraphe courant brouillé avec ses amas `awake`, suivants brouillés avec amas `asleep`, Sceau en bas. Chaque paragraphe brouillé porte `aria-label="paragraphe scellé"` et son texte brouillé `aria-hidden`.
  - `runScrollToCurrent(main) -> void` — amène `.lp-current` au tiers haut (instantané si animations réduites).
- Départ (pas de run) : `renderRunPage(main, null)` avec `runDraft.map` ; toucher un amas `awake` → `startNewRun(runDraft.starterId, runDraft.map)`, `runDraft = null`, `enterRunNode(node)`, puis rendu (le panneau s'ouvrira à la tâche 4 ; d'ici là, le rendu actuel de la salle suffit).
- Relique : marque-page `.livre-bm` dans la marge (« Sans relique » par défaut, sinon nom de la relique) ; toucher → `openModal("Relique de départ", …)` avec la liste actuelle des reliques de départ (verrouillages identiques à l'écran actuel), choix → `runDraft.starterId`.
- `?` → `openModal("Comment se joue la chronique", …)` : règles actuelles réécrites avec le vocabulaire du livre.
- Record : une ligne d'après `bestRunReach` (`acte*10+etape`) → « plus loin : Feuillet II, § 3 » ; absent si 0.
- `renderRun` : garder les deux gardes en tête (autre disquette, cours trop court) ; ensuite `run && run.currentRoom` → salle, `run && run.finished` → fin, sinon `renderRunPage(main, run)`. `renderRunMap` n'est plus appelé (le laisser dans le code pour l'instant).

- [ ] **Étape 1 : tests (rouges)**
  - `P19.3 Départ : page de chronique, aucun billet ni accordéon ni Chapka ; ? et marque-page présents ; 2–3 amas vivants ; toucher un amas lance le run sur la carte affichée et entre dans la bonne rencontre`
    - sans run : `!#xt-go`, `!.xt-more`, `!#chapka-nap`, `.livre-help` et `.livre-bm` présents, `.lp-current .amas.is-awake` entre 2 et 3.
    - mémoriser `runDraft.map`, cliquer le 1er amas : `appState.activeRun.map === carte mémorisée` (comparer `JSON.stringify`), `currentRoom.type === node.type`.
  - `P19.4 Départ sans défilement à 390 × 844` — le départ vit dans `.livre-start`, dimensionné en CSS à `height: calc(100dvh - var(--nav-h) - var(--top-h))` et `overflow: hidden`, mise en page en flex qui laisse le texte brouillé de fin s'effacer en fondu plutôt que pousser. Le test clone `.livre-start` dans un conteneur hors écran de `390px × (844 − navH − topH)px` (hauteurs lues sur la barre du bas et l'en-tête réels ; `--nav-h` et `--top-h` n'existent pas encore : les poser sur `:root` depuis JS au rendu, et à la rotation de l'écran, d'après ces deux éléments), y met l'ouverture la plus longue des 3 feuillets et 3 amas, et vérifie : bouton `?`, marque-page et les 3 amas entièrement dans le conteneur (`getBoundingClientRect`), et `scrollHeight <= clientHeight + 1`.
  - `P19.5 Pendant un run : passé déchiffré, étape en cours vivante, suite endormie, Sceau en bas ; brouillage masqué aux lecteurs d'écran`
    - run d'essai à l'étape 3 : 2 `.lp-done`, `.lp-current` contient des `.amas.is-awake`, `.lp-next .amas` tous `.is-asleep`, dernier paragraphe contient `.amas-boss` ; tout élément au texte brouillé est `aria-hidden="true"`.
  - adapter **P9.1, P18.11, P18.13 (partie dodo), P13.5, P12.1** et tout test qui visait `#xt-go`, `.rmap-*`, `#chapka-nap` ou `.run-scene` : ils vérifient désormais l'équivalent dans la page (ou sont retirés si l'objet a disparu par décision de la spec — l'indiquer dans le nom du test).
- [ ] **Étape 2 : implémenter.**
- [ ] **Étape 3 : point de contrôle** — `runSelfTests()` vert ; preview à 390 × 844 : rien ne défile au départ.

### Task 4: Le panneau des rencontres

**Files :** Modify `index.html` (`renderRunRoom`, `renderBossRoom`, `renderRunEndScreen`, `runJuice`, CSS `.run-panel*`).

**Interfaces :**
- Consumes : `renderRunPage` (tâche 3).
- Produces :
  - `openRunPanel(main) -> Element` — rend la page derrière (`renderRunPage(main, run)`), puis ajoute/réutilise `#run-panel` (`role="dialog"`, `aria-modal="true"`, `aria-labelledby` vers son titre) et renvoie son conteneur de contenu `.rp-body`. Hauteur 60 dvh ; classe `.rp-tall` (92 dvh) pour la rédaction du boss et le Passeur avec forge. À ≥ 900 px : largeur de la page (≈ 620 px), centré. Focus piégé, retour du focus sur l'amas à la fermeture.
  - `closeRunPanel(main, then: () => void) -> void` — redescend (280 ms, direct si réduit), puis `then()`.
  - `renderRunRoom(main, run, hudHtml)` et `renderBossRoom(...)` : même logique, mais écrivent dans `openRunPanel(main)` ; le HUD reste celui de la page. En-tête du panneau : `RUN_LIVRE[type]` + « lettres restantes » (remplace la barre de vie du gardien, même valeur `foeHp`).
  - Supprimer de l'onglet Run : `.run-scene`, `RUN_ART.scene`, `RUN_ART.gardien` à l'écran, poses de Chapka (garder les dessins dans `RUN_ART`, ils servent ailleurs pour les poses).
  - Pas de bouton de fermeture pendant un combat ; « Continuer » → `closeRunPanel(main, () => { advanceRunStep(run); renderRun(main); })`.
  - Sac, `?`, relique : restent dans `openModal`.

- [ ] **Étape 1 : tests (rouges)**
  - `P19.6 Rencontre dans un panneau : dialogue nommé au vocabulaire du livre, page visible derrière, aucune scène dessinée ni Chapka ; pas de fermeture en plein combat ; Continuer referme et avance`
    - `enterRunNode` sur un Écho puis `renderRun` : `#run-panel[role=dialog]` présent, son titre contient « Écho », `.livre-page` présente, `!.run-scene`, aucune `img` dont `alt` matche `/personnage|Chapka/i` dans `#app-main`.
    - aucun bouton de fermeture dans `#run-panel` tant que `qIndex < items.length`.
    - forcer la fin de salle, cliquer `#room-continue` : `run.etape` +1 et `#run-panel` absent après rendu (en mode test les délais sont nuls).
  - adapter **P11.9** (effets de dégât/gain) pour viser le panneau et l'amas au lieu de la scène.
- [ ] **Étape 2 : implémenter.**
- [ ] **Étape 3 : point de contrôle** — `runSelfTests()` vert ; preview : une épreuve, un Passeur, une Halte, une Fissure, un boss Grèce (4 étapes, rédaction en `.rp-tall`) et un siège Nantes jouables de bout en bout.

### Task 5: Déchiffrer

**Files :** Modify `index.html` (rendu du paragraphe courant, gestion de réponse dans `renderRunRoom` / `renderBossRoom`, CSS `.lp-seg*`).

**Interfaces :**
- Consumes : `chronSegments`, `scrambleText`, `openRunPanel`.
- Produces :
  - `runSegmentStates(room) -> Array<"ok"|"miss"|"locked">` — longueur = nombre de questions de la rencontre (épreuve/élite : `room.items.length` ; siège : 6 ; boss : 4 étapes). Épreuve/élite/siège : déduit de `room.items` (`answered && chosen === correct` → ok, `answered` faux → miss). Boss : nouveau champ optionnel `room.stepOk: boolean[]` rempli à chaque étape validée (absent sur un ancien boss → les étapes déjà passées comptent « ok »). Passeur/Halte/Fissure : `[]` (paragraphe entier déchiffré à la sortie).
  - Rendu du paragraphe courant pendant une rencontre : un `<span class="lp-seg">` par segment ; `ok` → texte clair ; `miss` pendant la salle → brouillé ; `miss` après la fin → texte clair en `.lp-seg.is-pale` ; `locked` → brouillé.
  - `decryptSeg(el: Element, text: string) -> Promise<void>` — vague gauche → droite (≤ 380 ms au total pour le segment, caractère par caractère), remplacement direct si réduit ou en test.
  - Mauvaise réponse : classe `.is-strike` sur l'amas (élan 340 ms) + tremblement `.livre-page.is-shake` + « −N PV » (logique `runJuice` existante).
  - Une réponse est ignorée si `item.answered` est déjà vrai (pas de double comptage pendant la vague).
  - Après la fin d'une salle sans question (Passeur, Halte, Fissure) et à la fermeture du panneau : paragraphe en `.lp-done`.

- [ ] **Étape 1 : tests (rouges)**
  - `P19.7 Déchiffrement : une bonne réponse déchiffre exactement un segment, une mauvaise aucun ; double toucher compté une fois ; fin de salle : ratés en encre pâlie`
    - Écho de 3 questions : avant → 0 `.lp-seg` clair ; bonne réponse → 1 ; mauvaise → toujours 1 ; cliquer deux fois la même bonne option sur la question suivante → 2 (pas 3) ; fin de salle → 3 segments lisibles dont 1 `.is-pale`.
  - `P19.8 Encre pâlie lisible : contraste ≥ 4,5:1 en clair et en sombre` — calculer le contraste de `getComputedStyle(.lp-seg.is-pale).color` sur le fond de `.livre-page`, thème clair puis `data-theme="dark"`.
- [ ] **Étape 2 : implémenter** (ajouter `stepOk` au boss, sans toucher à son barème).
- [ ] **Étape 3 : point de contrôle** — `runSelfTests()` vert ; preview : la vague se voit, la page tremble sur une erreur, rien ne bouge en mouvement réduit.

### Task 6: Feuillet suivant, fins, migration, version

**Files :** Modify `index.html` (transition d'acte, fin de run, CHANGELOG, `APP_VERSION`, `APP_CACHE`), `sw.js` (`CACHE`), `DESIGN.md` (section « Run : chronique cryptée »), mémoire `archeogrecque-deploiement.md` après mise en ligne seulement.

**Interfaces :**
- Consumes : tout ce qui précède ; `.page-flip` du classeur.
- Produces :
  - `runTurnPage(main, fromActe: number, then: () => void) -> void` — Sceau brisé : l'amas éclate (300 ms), la page tourne avec un calque `.page-flip` / `.page-ghost` sur `.livre-page` (380 ms), puis `then()` rend le feuillet suivant (ouverture lisible). Direct si réduit ou en test.
  - Appelée quand « Continuer » ferme un Sceau et que `advanceRunStep` a changé `run.acte`.
  - Fin de run : `renderRunEndScreen` affiche d'abord `CHRONIQUE.victoire` ou `CHRONIQUE.defaite` dans la page (déchiffré), puis le bilan actuel dans le panneau ; bouton « Rouvrir le livre » (remplace l'ancien libellé de relance).
  - Migration : aucun champ obligatoire ; `migrateState` ne touche pas `activeRun` au-delà de l'existant. Un run `v: 3` sans `stepOk` fonctionne.

- [ ] **Étape 1 : tests (rouges)**
  - `P19.9 Ancien run en pleine salle : s'ouvre sur le bon feuillet avec la salle dans le panneau, sans erreur` — injecter un `activeRun` v3 sérialisé à l'acte 2, étape 4, `currentRoom` = élite à `qIndex: 2` (forme actuelle, sans champ nouveau) ; `renderRun` : « Feuillet II » visible, `#run-panel` ouvert sur « Nœud », 3 `.lp-done` au-dessus.
  - `P19.10 Sceau brisé : feuillet suivant, carte de l'acte suivant ; fin de run : texte de fin + « Rouvrir le livre »` — forcer la fin du Sceau de l'acte 1, Continuer : `run.acte === 2`, « Feuillet II » et l'ouverture du feuillet II lisibles, amas de `run.map[0]` vivants ; forcer une défaite : `CHRONIQUE.defaite` affiché, bouton « Rouvrir le livre ».
  - `P19.11 Mouvement réduit : aucun amas ni segment animé` — avec `motionOK` forcé à faux, `getComputedStyle(.amas.is-awake).animationName === "none"` et aucune transition sur `#run-panel`.
- [ ] **Étape 2 : implémenter**, puis CHANGELOG (entrée 0.5.10 en tête, nombre de tests mis à jour), `APP_VERSION = "0.5.10"`, `APP_CACHE` et `sw.js` `CACHE` = `"agora-v4.22"`, section DESIGN.md (monde, vocabulaire, amas, panneau, déchiffrement).
- [ ] **Étape 3 : point de contrôle final**
  - `runSelfTests()` : tous verts (attendu : 173 + 11 nouveaux, moins les tests retirés explicitement).
  - Preview à 390 × 844 et 1280 × 800, clair et sombre : départ sans défilement, un acte complet joué jusqu'à la page qui tourne, une défaite, un run Nantes (siège), aucune erreur dans la console.
  - Captures d'écran pour l'utilisateur ; lui soumettre le texte de la chronique pour relecture.
  - **Ne pas committer** : attendre « Oui, mets en ligne ». À ce moment : commit (spec + plan + `index.html` + `sw.js` + `DESIGN.md`, avec « Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com> »), push, mise à jour de la mémoire (en ligne v4.22 / 0.5.10, prochain v4.23).
