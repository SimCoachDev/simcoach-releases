# SimCoach — Jeff, ton coach de pilotage (ACC, Le Mans Ultimate, F1 25)

Jeff est un ingénieur de piste qui tourne **sur ton PC**. Il lit la télémétrie du jeu en direct, analyse
chaque virage (freinage, corde, remise des gaz, sortie), te compare à ton meilleur tour et aux IA, propose
des réglages pendant les essais libres, et **te parle à la radio uniquement dans les zones calmes**
(lignes droites, jamais au freinage).


## Installer

1. Télécharge **[SimCoach-Setup.exe](https://github.com/SimCoachDev/simcoach-releases/releases/download/lanceur/SimCoach-Setup.exe)** et lance-le.
2. Windows peut afficher « Windows a protégé votre ordinateur » (le programme n'est pas signé) :
   clique **Informations complémentaires → Exécuter quand même**.
3. Le lanceur installe tout dans ton dossier utilisateur (aucun droit administrateur), crée les raccourcis
   **SimCoach** sur le Bureau et dans le menu Démarrer, puis télécharge ce qu'il faut pour ton PC :
   - le programme (environ 200 Mo) ;
   - la voix de Jeff et la reconnaissance vocale ;
   - avec une **carte NVIDIA** : la reconnaissance vocale précise sur la carte graphique (environ 3 Go en tout) ;
     sans carte NVIDIA : une version plus légère sur le processeur.
4. Ensuite, lance toujours SimCoach par le raccourci. **Les mises à jour sont automatiques** : à chaque
   lancement, le lanceur vérifie s'il y a une nouvelle version et ne télécharge que ce qui a changé.
   Sans Internet, la version installée démarre normalement.

Configuration conseillée : Windows 10 ou 11, un casque avec micro. Une carte NVIDIA récente améliore la
compréhension des phrases libres, mais n'est pas obligatoire.

## Premier lancement

Un **assistant** s'ouvre dans la fenêtre de SimCoach :

1. **Micro** : choisis le micro de ton casque et clique *Tester* (parle 3 secondes) : Jeff te dit si le niveau est bon.
2. **Voix de Jeff** : choisis une voix (les voix « en ligne » sont les plus naturelles, « Tom » marche sans Internet)
   et le volume, puis *Écouter Jeff*. Si le jeu couvre sa voix, monte le volume.
3. **Volant et pédalier** : la marque de ton volant (Fanatec, Logitech, Thrustmaster, Moza, Simucube, Simagic…) et ton type de pédale de frein (load cell ou classique, comme sur un G29) : les conseils de freinage parlent de ton matériel et du bon logiciel. En option, un bouton du volant pour changer d'onglet.
4. **Jeux** : ce que Jeff trouve sur ton PC (jeux, dossiers de setups).

Tu peux rouvrir l'assistant à tout moment : onglet **AFFICHAGE → Assistant de configuration**.

## Préparer les jeux

| Jeu | À faire |
|---|---|
| **Assetto Corsa Competizione** | Rien. Au premier lancement, SimCoach active l'**API de diffusion** d'ACC (fichier `broadcasting.json`) pour enregistrer les tours des IA. **Relance ACC une fois** après le premier lancement de SimCoach : ACC lit ce réglage au démarrage. La pastille « IA ACC : connectée » apparaît en bas de l'écran. |
| **Le Mans Ultimate** | Rien : SimCoach lit la mémoire partagée du jeu. |
| **F1 25** | Dans le jeu : *Réglages → Télémétrie* : UDP **activé**, port **20777**, format **2025**, fréquence **60 Hz**. |

Lance SimCoach avant ou après le jeu, peu importe : Jeff se connecte tout seul, annonce la voiture et le
circuit, puis commence à analyser dès le premier tour complet.

## Ce que fait Jeff pendant que tu roules

- **Après chaque virage important** : l'écart avec ta référence et *le* conseil le plus rentable.
- **En fin de tour** : ton temps, l'écart à ton meilleur, ton **tour idéal** (somme de tes meilleurs virages).
- **Tous les 3 tours**, il propose un **point complet** (réponds « oui » ou « non »). Au stand, le point est automatique.
- **Références** : ton meilleur tour, ton record sur ce circuit et cette voiture, et les **IA** de ta catégorie
  (leurs tours sont enregistrés pendant tes séances avec IA).
- **Incidents** : tête-à-queue et grosses glisses sont expliqués (pilotage ou voiture), et le tour est écarté des analyses.
- **Ingénieur de setup** (essais libres) : quand un problème se répète, Jeff t'appelle au box et écrit un fichier
  de réglages **Jeff_01, Jeff_02…** à côté de ton setup dans le jeu. Charge-le, fais quelques tours, et dis-lui
  si c'est mieux.
- **Course** : rythme, régularité, carburant, pneus. Sur la grille ou au tour de formation, un briefing de départ ;
  à la fin du premier tour, le verdict du départ. Le débrief ajoute les dépassements et le temps perdu dans le trafic.
- **Effet des conseils** : après chaque consigne, Jeff regarde tes passages suivants. Il te dit quand elle a payé, et
  les conseils qui ne te font jamais gagner de temps passent derrière les autres.
- **Fin de séance** : le débrief complet s'ouvre dans ton navigateur (et dans l'onglet BILAN).

## Parler à Jeff

Commence chaque phrase par **« Jeff »** (il comprend aussi « Jef », toujours, et « Chef »). Deux façons de
l'appeler, au choix :
- **d'une traite** : « Jeff, virage trois » ;
- **avec un temps d'arrêt** : « Jeff »… (il se tait, le tableau de bord affiche « Jeff t'écoute… »), puis ta
  demande dans les **7 secondes**, sans répéter son nom.

Un **bip radio** (deux tons courts, façon radio d'équipe à la télé) confirme qu'il t'a compris : à **chaque**
appel (« Jeff » seul, « Jeff, virage trois », coupure de parole) et dès l'appui sur le bouton du volant, dans
ton casque, sur la même sortie que sa voix. Pas de bip = Jeff ne t'a pas entendu : répète. Chaque bip laisse
une ligne « 🔔 Jeff t'écoute » dans le journal. Pour le couper :
`"wake_sound": false` dans `voice_input` de `config.json` (volume : `"wake_sound_volume"`, de 0 à 1).

S'il parle, dis « Jeff » pour lui couper la parole, ou « stop » pour qu'il se taise. Tout reste sur ton PC : aucun son n'est envoyé sur Internet.

**Infos sur ton tour**

| Tu dis « Jeff, … » | Jeff répond |
|---|---|
| répète · pardon | le dernier message |
| chrono · dernier tour · mon temps | ton dernier temps et l'écart |
| écart · delta · mon meilleur · tour idéal | meilleur tour, tour idéal, temps à gagner |
| virage 3 (ou virage trois) | l'écart et la consigne pour ce virage |
| conseil · où je perds · comment progresser | la priorité du moment |
| comparaison · référence · plus rapide | où tu perds le plus face à la référence |
| comment fait l'IA au virage 5 | comment la référence passe ce virage, par rapport à tes repères |
| comment prendre le virage 4 | la méthode pour ce virage (type, corde, vibreurs) |
| vibreurs · vibreur virage 2 | ton usage des vibreurs |
| pourquoi · pourquoi j'ai fait un tête-à-queue · qu'est-ce qui s'est passé au virage 9 | l'explication de ta dernière erreur |
| pneus · pressions | pressions et températures |
| essence · carburant · conso | carburant, consommation, tours restants |
| stratégie · fenêtre d'arrêt | position, carburant, et le plan pneus et arrêts conseillé (avec l'écart sur le suivant) |
| mon départ | ton dernier départ ou ta dernière relance : régime, patinage, réaction au vert, places au premier tour |
| bilan de la course · mes dépassements | places, dépassements faits et subis (et où), temps perdu dans le trafic |
| sorties | tes sorties de piste |
| objectif · palier · mon niveau | ton niveau et le prochain objectif de chrono |
| détail · point complet · débrief | le point complet |
| récap · bilan | le récapitulatif de ce circuit |
| est-ce que tes conseils marchent · bilan des conseils | les consignes que tu as appliquées et ce qu'elles t'ont fait gagner |
| mes réglages · répartiteur · antipatinage | les réglages au volant lus dans le jeu |

**Coaching**

| Tu dis « Jeff, … » | Effet |
|---|---|
| guide-moi · coaching · annonce les virages | il annonce chaque virage juste avant, avec la consigne (passe avant le reste de la radio) |
| arrête le guide · stop coaching | fin du guide |
| ménage les pneus · économise le carburant | où gagner, ce que ça coûte |
| sous-virage · survirage · traction · mieux freiner · je bloque | la cause probable et le remède |
| explique le freinage · explique le sous-virage · explique la trajectoire… | l'explication du principe |
| question | il écoute une phrase libre pendant 8 secondes |

**Ton ressenti** (Jeff s'en sert pour les réglages) : décris ce que fait la voiture, avec le virage si tu peux.
Exemples : « Jeff, **l'arrière bloque au freinage virage 5** », « Jeff, **la voiture glisse à l'accélération au virage 3** »,
« Jeff, **ça sous-vire en entrée** », « Jeff, **ça patine en sortie** ».

**Ressenti guidé** : une fois par relais en essais (ou quand tu dis « Jeff, **mon ressenti** »), Jeff pose la
question avec les réponses dedans : « ça va, elle sous-vire, elle survire, elle est instable au freinage, ou elle
patine ? ». Réponds d'un mot, **sans dire son nom**. S'il y a un problème, il demande où (entrée, milieu, sortie,
partout) puis la gravité (**léger, moyen, fort**) : plus c'est fort, plus vite il te croit. « passe » ou « plus tard »
l'arrêtent. Pour ne plus être interrogé : `"ask_feel": false` dans `setup.engineer` de `config.json`.

**Réglages (essais libres)**

| Tu dis « Jeff, … » | Effet |
|---|---|
| setup · réglages | les conseils de réglage du moment |
| règle la voiture · propose un setup | il prépare un nouveau setup (fichier Jeff_NN) |
| qu'est-ce qui manque à la voiture · le setup est optimal ? | ta voiture face à la plus rapide de ta catégorie |
| setup agressif · setup doux · setup automatique | gros changements, un cran à la fois, ou selon la situation |
| il est prêt le setup ? · où en est le setup · ça avance le setup ? | combien de tours propres il lui faut encore |
| charge le setup · donne-moi le setup (même pas fini) | il écrit le setup tout de suite avec ce qu'il sait déjà, même après un ou deux tours |
| mieux · pareil · moins bien | ton avis après quelques tours avec un nouveau setup |
| la voiture · le vibreur | ta réponse quand il demande la cause d'un incident |
| séance de développement · développement guidé | il règle la voiture un sujet à la fois : pressions, plateforme, ressorts, barres, géométrie, freins, différentiel, amortisseurs, aéro (un sujet sans besoin est sauté) |
| arrête le développement · où on en est du développement | pause (la progression est gardée pour cette voiture sur ce circuit), ou le point |

Le **journal de l'essai** (onglet SETUP, bouton sous « Historique ») montre chaque setup essayé pendant la séance :
ce qui a changé, pourquoi, ton ressenti, le chrono avant et après, le verdict.

**Stratégie pneus et arrêts (course)** : chaque tour propre, en essais comme en course, apprend à Jeff l'usure de
la gomme montée (LMU : son nom ; ACC : sec ou pluie). En course, il calcule tous les plans d'arrêts possibles
(carburant ou énergie, usure, temps au stand) et annonce le meilleur ; l'onglet RYTHME montre les trois premiers.
La voie des stands est mesurée à ton premier arrêt. Gommes différentes imposées, arrêts obligatoires : section
`strategy` de `config.json`.

**L'application s'adapte à ton écran** : elle est dessinée pour 1920×1080 en plein écran et grandit
avec l'écran (×1,33 en 1440p, ×2 en 4K). Sur un écran ultrawide (3440×1440), un rail fixe à droite garde
le circuit, la radio de Jeff et le chrono visibles sur tous les onglets.

**Télémétrie détaillée (ACC et LMU)** : Jeff lit aussi le débattement des suspensions, la charge et le
carrossage de chaque pneu, la température à cœur, la position au classement ; sur LMU en plus les 3es éléments
et la largeur exacte de la piste (sorties mesurées au centimètre). LMU ne publie pas l'appui aéro ni la traînée
(champs à zéro), et pas les charges des pneus sur certaines catégories (LMP2) : Jeff le sait et s'en passe.
L'onglet SETUP montre le débattement utilisé et l'histogramme des amortisseurs (compression / détente,
lente / rapide) ; l'ingénieur s'en sert pour les butées, la compression rapide et la plateforme.
La vue « Châssis » ajoute le transfert de charge (l'avant pousse ou l'arrière est vif), la roue intérieure
qui se déleste, le roulis et la plongée au freinage, l'essieu sur lequel l'ABS travaille, la glisse des
pneus (LMU), les passages de rapports, l'adhérence de la piste et le vent : l'ingénieur en tire des
réglages (barres, répartiteur, compression lente) et confirme ou non le sous-virage mesuré.

**L'ingénieur (v0.44, onglet INGÉNIEUR)** : Jeff apprend sur tes tours propres l'**enveloppe G-G-V** de la voiture
(ce qu'elle sait faire en freinage, en virage et en accélération, selon la vitesse) et te dit, virage par virage,
quelle part tu en exploites : la marge est-elle au pilotage, ou la voiture est-elle la limite ? Il mesure le
**gradient de sous-virage** en lent, moyen et rapide (mécanique ou aéro), la **courbe de tes pneus** (angle de
dérive où ils donnent le plus, et le temps que tu passes au-delà), simule le **tour théorique** et dit ce que vaut
1 % d'adhérence ou d'accélération sur ce circuit. Chaque verdict de setup alimente la **carte de sensibilité** de
la voiture (ce que vaut un cran de chaque réglage) avec un vrai test statistique (intervalle de confiance).
Télémétrie en voies empilées (zoom, curseur commun, tour A contre B, vitesse théorique) et **export MoTeC i2**.
Sur ACC, les amortisseurs sont mesurés à la fréquence de la physique (~333 Hz).
« Jeff, je suis à la limite ? », « Jeff, équilibre de la voiture », « Jeff, courbe des pneus »,
« Jeff, tour théorique », « Jeff, carte de sensibilité ».

**Passages de rapports (v0.34)** : Jeff compare la poussée de la voiture juste avant et juste après chaque
montée de rapport, à fond et à la même vitesse. Si le rapport suivant pousse nettement plus fort, tu passes
trop tard ; s'il pousse nettement moins fort alors qu'il restait de la marge avant le rupteur, trop tôt.
Il repère aussi le rupteur au même endroit tour après tour et les rétrogradages en sur-régime (si le jeu
publie le régime maxi : ACC, LMU). Une consigne à la radio tous les 3 tours (`coach.shifting_every_laps`),
le détail dans le débrief (section « Passages de rapports »).

**Comparer tes tours (onglet MES TOURS)**

Tu essaies une autre trajectoire ou un autre freinage ? L'onglet MES TOURS montre deux tours côte à côte
(par défaut ton dernier tour contre ton meilleur) : les deux trajectoires sur le circuit, les points de
freinage, la vitesse à la corde, et sur le tour B, en vert là où tu gagnes du temps et en rouge là où tu
en perds. Choisis les tours et la zone (tour, secteur, virage) en haut de l'onglet.

| Tu dis « Jeff, … » | Effet |
|---|---|
| regarde les tours · qu'est-ce qui a changé | ton dernier tour contre ton meilleur, sur tout le tour |
| regarde le secteur 1 | zoom sur le secteur, et ce qui a changé à la radio |
| regarde le virage 5 | zoom sur le virage : freinage, corde, sortie, trajectoire |
| compare le tour 5 et le tour 7 | ces deux tours-là |

Quand tu le demandes, Jeff **montre** : le circuit A s'agrandit et zoome sur le freinage du virage qui compte,
puis le circuit B passe en grand avec les courbes de frein des deux tours. Un clic ou Échap arrête l'animation.
Chaque panneau de l'application s'agrandit d'un **double-clic** (ou bouton ⤢ en haut à droite) ; Échap le referme.

**Largeur de piste et sorties** : avec les positions exactes du jeu (ACC, LMU), Jeff apprend la largeur que tu
utilises et le vrai bord là où tes roues sont sorties. Les cartes montrent la piste avec sa largeur, une croix
rouge à chaque sortie, et Jeff dit de combien tu es passé plus large que sur tes tours propres. Une limite de
piste effleurée (sortie légère) compte pour moitié dans le mode reconstruction. Côté setup, les passages hors
piste ne faussent plus la mesure d'équilibre, et des sorties larges répétées à la remise des gaz renforcent un
sous-virage en sortie mesuré, sinon Jeff te dit que c'est le pilotage.

**Séance et radio**

| Tu dis « Jeff, … » | Effet |
|---|---|
| box (je rentre ce tour) · box box (tout de suite) · stand | prévient Jeff que tu rentres |
| pas de briefing au box | pas de point complet au stand |
| je suis combien · quel est l'écart devant · à combien est le leader | ta place et les écarts dans ta catégorie (LMU) |
| il reste combien · carburant · météo · dégâts · pénalité | la réponse mesurée, tout de suite |
| si je m'arrête maintenant · je ressors où | ce que coûte l'arrêt et, sur LMU, la place où tu ressortirais |
| essais · qualif · course | change le mode de séance (normalement détecté tout seul) |
| silence · tais-toi · chut · reprends | coupe / rétablit la radio |
| sois plus dur · mode sergent · sois plus cool · mode ingénieur · caractère normal | le caractère de Jeff : comment il réagit quand tu refais la même erreur |
| quel est ton caractère | le mode actuel |
| c'est quoi le chantier · sur quoi je bosse | LE point à travailler maintenant, choisi par Jeff |
| moins · encore moins · plus | règle la quantité de messages |
| stop · arrête · ça suffit | coupe la phrase en cours |
| oui · non · plus tard | réponse à ses questions |

**Affichage**

| Tu dis « Jeff, … » | Effet |
|---|---|
| onglet tour · onglet virages · onglet mes tours · rythme · onglet setup · onglet référence · onglet ingénieur · affichage | change d'onglet |
| affichage normal · onglet direct | retour à l'écran principal |
| affichage bandeau · affichage module · affichage coaching · coupe l'affichage | affichage par-dessus le jeu (jeu en plein écran fenêtré) |
| assigne un bouton | apprend un bouton du volant pour changer d'onglet |

## Le tableau de bord

La fenêtre SimCoach affiche le tableau de bord. Tu peux aussi l'ouvrir **sur ton téléphone** (même Wi-Fi) :
l'adresse est affichée en bas à droite. La première fois, tape le **code à 6 chiffres** affiché sur le PC (onglet AFFICHAGE) : le téléphone est ensuite reconnu pendant 90 jours.

Les onglets sont rangés en **quatre espaces** (0.53). L'espace ouvert montre ses onglets ; un clic sur un autre espace
rouvre le dernier onglet que tu y as regardé.

| Espace | Onglet | Contenu |
|---|---|---|
| **EN PISTE** | **DIRECT** | delta en direct, tour en cours, derniers tours, pneus, freins, carburant, dernier message de Jeff ; en course, carte **Ta course** (place dans ta catégorie, écarts et tendance) |
| | **TOUR** | ton tour comparé à la référence (vitesse, frein, gaz) |
| | **RYTHME** | régularité, tendance, carburant, stratégie |
| **ANALYSE** | **VIRAGES** | chaque virage : écart, type, consigne, vibreurs |
| | **MES TOURS** | deux de tes tours comparés zone par zone, carte du circuit colorée selon le temps perdu ou gagné |
| | **RÉFÉRENCE** | ton meilleur tour contre la référence (communauté, IA, ton record), courbes superposées |
| | **PROGRÈS** | tes séances passées : record, erreurs qui reviennent ; **Tes courses LMU**, lues dans les résultats officiels du jeu, même faites sans SimCoach |
| **VOITURE** | **SETUP** | diagnostic de l'ingénieur, réglages proposés, essais de setups |
| | **INGÉNIEUR** | enveloppe G-G, pneus, équilibre, tour théorique, télémétrie |
| | **LIVRÉE** | atelier de livrées pour Le Mans Ultimate et ACC : Jeff dessine selon ta demande, tu retouches à la souris, export direct dans le jeu |
| **RÉGLAGES** | **GÉNÉRAL** | Jeff (voix, micro, IA), mode de séance, apparence (thème clair, couleurs daltonien, taille du texte), sauvegarde, **Mes données** |
| | **AFFICHAGE** | affichage par-dessus le jeu, messages de Jeff à couper ou garder, **journal de Jeff**, assistant de configuration |

**Mes données** (RÉGLAGES → GÉNÉRAL) : la place prise par chaque type de fichier (enregistrements, livrées, séances,
journaux…) et un nettoyage sans risque : garder les enregistrements récents, les dernières sauvegardes de livrées,
les derniers journaux, supprimer les séances de démonstration. Records, références, cartes et profils ne sont jamais
touchés ; la séance en cours non plus.

**Affichage par-dessus le jeu** (onglet AFFICHAGE) : des encadrés à cocher et à placer à la souris. Pour le freinage,
l'encadré **Freinage** compte les mètres jusqu'au point de freinage de ta référence, passe à l'orange à 100 m puis au
rouge au point de freinage, montre ta pression de frein sur celle de la référence, puis le verdict du virage (frein,
corde, gaz). L'encadré **Explication de Jeff** dessine le virage dont il parle : ton freinage, ta corde et ta remise
des gaz face à la référence (la même carte s'affiche sous son message dans l'onglet DIRECT).

En bas de l'écran : *Point détaillé*, *Répéter*, *Objectif*, *Récap*, *Terminer la session* ; à la fin de la
séance : *Nouvelle session*, *Ouvrir le débrief*, *Quitter*. Les informations importantes (connexion au jeu,
nouvelles références IA, incidents, erreurs) apparaissent aussi en notification en bas à droite.

## Livrées (onglet LIVRÉE)

Décris la livrée que tu veux, Jeff la dessine sur le patron de la voiture ; tu retouches ensuite chaque élément à la
souris (bandes, formes, textes, numéro, motifs, images) et tu l'exportes dans le jeu.

- **Ce qu'on peut demander** : des couleurs et un style (« bleu nuit et orange, bande centrale, années 70 »), une
  ambiance ou un concept (« néon Tokyo », « tempête », « samouraï »), ou une livrée autour d'un **personnage**
  (anime, jeu vidéo, film : livrée « itasha »). Jeff écrit d'abord sa direction artistique (palette, motifs,
  composition), puis dessine. *Modifier* retouche la livrée ouverte, *Critique* lui fait regarder le rendu et corriger.
- **Vue voiture…** (LMU) : ta livrée sur la voiture en 3D, à tourner à la souris, avec la finition et la lumière de ton
  choix ; *Enregistrer l'image* en fait un PNG. La forme est relevée dans le jeu puis lissée : les petites pièces (lames,
  écopes, feux) sont simplifiées.
- **Varier** : une autre version de la même livrée à chaque clic ; les pièces que tu as colorées ne changent pas.
- **3 idées** : trois propositions différentes pour la même demande (fidèle, audacieuse, épurée) ; tu choisis sur les
  vignettes. **Peaufiner** (case à cocher) : après chaque création, Jeff relit son propre rendu et corrige ce qui
  cloche. Activé d'office avec Claude ou un fournisseur en ligne ; avec un petit modèle local, c'est plus lent et moins utile.
- **Personnages et logos** : Jeff ne sait pas dessiner un personnage, il place **ton image**. *Importer une image*
  accepte PNG, JPG et WebP ; un fond uni est détouré tout seul. **Donne-lui son nom** (« Marin Kitagawa »,
  « logo équipe ») : Jeff voit l'image, en tire la palette, et la met en grand sur les flancs, tournée vers l'avant,
  avec un liseré d'autocollant. *Image de référence* joint une image d'inspiration sans la placer sur la voiture.
- **Illustrations peintes par l'IA** (facultatif) : bouton *Peindre…*. La première fois, *Installer le peintre*
  télécharge le peintre local (7 Go, une seule fois, dans `models\imagegen`) : le moteur
  [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) (MIT, cartes NVIDIA, AMD et Intel) et le modèle
  [Animagine XL 4.0](https://huggingface.co/cagliostrolab/animagine-xl-4.0) (CreativeML Open RAIL++-M), orienté
  illustration et anime, qui connaît les personnages par leur nom. Chaque fichier est vérifié ; un téléchargement coupé
  reprend où il s'était arrêté. Il faut une carte graphique de 6 Go au moins (8 Go et plus conseillés), et mieux vaut
  peindre hors piste. Deux modes : **Libre** (Jeff peint ce que tu décris) ou **D'après une image** (il repart de ton
  image, un fichier ou une de tes images, et la redessine en autocollant ; *Fidélité à l'image* règle s'il garde la
  pose ou s'en inspire ; les couleurs de l'image restent, pour en changer passe en mode Libre). Jeff peut aussi peindre une mascotte ou un emblème qui manque à sa livrée
  (2 au plus par demande). Si [Forge / Stable Diffusion WebUI](https://github.com/lllyasviel/stable-diffusion-webui-forge)
  (lancé avec `--api`, port 7860) ou [ComfyUI](https://github.com/comfyanonymous/ComfyUI) (port 8188) tourne déjà sur ton
  PC, SimCoach s'en sert sans rien installer (Forge sait aussi peindre d'après une image). Autre choix : une API d'images compatible OpenAI, dans
  `config.json` → `"livery": {"image_gen": {"provider": "openai", "model": "gpt-image-1", "api_key": "…"}}` (facturée
  par le fournisseur ; `"provider": "off"` coupe tout). Les illustrations arrivent détourées dans tes images.
- **Autre voiture…** : copie la livrée sur une autre voiture (LMU ou ACC). Le dessin suit les zones (capot, toit,
  flancs), même si elles portent un autre nom ; ce qui n'a pas d'équivalent est masqué, à replacer. Jeff peut ensuite
  recaler ce qui dépasse.
- **Partager** : la livrée, ses images et ses polices dans un seul fichier `.simlivree.json`, qu'un autre pilote SimCoach
  ouvre avec *Ouvrir un fichier*.
- **Textes** : *Courbure* pour un texte en arche ou en creux ; *Police → Importer une police…* (TTF, OTF, WOFF) pour
  ta propre typo, que Jeff peut aussi utiliser.
- **Patrons** : Le Mans Ultimate est trouvé tout seul (dossier d'installation). Pour ACC, mets le patron (PSD ou PNG)
  dans `data\livery\sources\acc`. La première ouverture d'un patron prend une dizaine de secondes. Les zones de la
  carrosserie (capot avant, cockpit, capot arrière et leurs moitiés, flancs) sont repérées toutes seules sur le patron ;
  bouton *Zones…* pour les voir, retourner l'avant ou les côtés, ou les placer à la main (ou par l'IA).
- **Export** : LMU → `UserData\Liveries\customskin.tga` (+ carte des matières), puis dans le jeu *Équipe → Livrées →
  Appliquer à une nouvelle voiture* et *RELOAD*. ACC → `Documents\Assetto Corsa Competizione\Customs` (livrée + fiche
  voiture, choisis le modèle ACC dans l'onglet). Les fichiers remplacés sont d'abord copiés dans `data\livery\backups`
  (un petit .zip par export, les 20 derniers sont gardés).
- **À la voix** : « Jeff, fais-moi une livrée rouge et noire avec des flammes » ; il prévient quand elle est prête.
- **Sans IA**, *Créer*, *3 idées* et les retouches simples marchent avec des mots simples : couleurs, style, pièces,
  sponsors, numéro (« violet et noir, capot jaune, sponsors Motul et Brembo »). Pour une demande plus libre, une image à
  imiter ou *Critique*, il faut une IA (voir *IA* plus bas) ; **Claude** donne de bien meilleures livrées que les petits
  modèles locaux, surtout pour les personnages.
- Réglages facultatifs dans `config.json`, rubrique `livery` : `lmu_dir` (dossier de LMU s'il n'est pas trouvé),
  `acc_customs` (dossier Customs d'ACC), `image_gen` (générateur d'illustrations, voir plus haut).

## Tes données

Tout reste sur ton PC, dans `%LOCALAPPDATA%\SimCoach` : tes tours, records, enregistrements de séances,
références des IA, cartes de circuits, journal de setups et réglages (`config.json`). Les mises à jour ne
touchent jamais à tes données.

**Ce qui passe par Internet**, et seulement ça :
- les **mises à jour** (le lanceur lit la fiche de version et télécharge les fichiers) ;
- les **voix « en ligne »** : le texte que Jeff prononce part au service de synthèse vocale (choisis « Tom » pour
  tout garder en local) ;
- les **références** (dépôts GitHub publics) : les tours de la communauté, que SimCoach te propose avant de les
  télécharger, et pour ACC des setups publics de ta voiture, téléchargés tout seuls une fois par semaine ; rien
  de toi n'est envoyé ;
- **ce que tu choisis de partager**, après confirmation à chaque fois : ton meilleur tour en fin de séance et tes
  setups (publics), un rapport de problème (dans un dépôt privé, sans clé, ni mot de passe, ni e-mail) ;
- l'**IA en ligne**, si tu en as réglé une : tes questions et le résumé de la séance partent chez ce fournisseur.

Jamais ta voix (sauf si tu choisis toi-même une transcription en ligne dans `config.json`), ni tes fichiers.

**Sauvegarde** : au lancement qui suit une journée de pilotage, et au moins une fois par semaine, SimCoach copie tes
données dans `Documents\SimCoach\Sauvegardes`. Le fichier .zip est relu avant d'être gardé. Il en reste cinq : les plus
récentes, une d'environ une semaine et une d'environ un mois. Les enregistrements bruts de télémétrie n'y sont pas.
Onglet **GÉNÉRAL** : *Sauvegarder* maintenant, ou *Restaurer* une sauvegarde (faite au prochain lancement, après une
copie de l'état actuel). Si tu changes de PC, copie ce dossier : ta clé d'IA sera à ressaisir (elle est chiffrée pour
ton PC).

**Enregistrements** : SimCoach garde l'enregistrement complet de tes 20 dernières séances. Pour qu'une belle course ne
s'efface jamais : *Garder l'enregistrement* dans le BILAN, ou *Choisir ceux à garder* dans **Mes données**.

## Dépannage

| Problème | Solution |
|---|---|
| Jeff ne m'entend pas | AFFICHAGE → Assistant → Micro → *Tester*. Vérifie le volume du micro dans Windows (*Paramètres → Son*). Commence bien par « Jeff ». |
| Je n'entends pas Jeff | Assistant → Voix → *Écouter Jeff*, monte le volume. Vérifie la sortie audio de Windows. |
| Le jeu n'est pas détecté | Lance une séance (pas seulement le menu). F1 25 : vérifie les réglages UDP. Le panneau « Avant de rouler » indique ce qui manque. |
| Pas de pastille « IA ACC » | Relance ACC une fois après le premier lancement de SimCoach. |
| Une mise à jour a échoué | Relance SimCoach : le téléchargement reprend où il s'était arrêté. Si une nouvelle version ne démarre pas, le lanceur revient tout seul à la précédente. |
| SimCoach se ferme tout seul, ou « Programme introuvable » | L'antivirus (Windows Defender) a sans doute supprimé un fichier de SimCoach. Relance SimCoach : le fichier manquant est retéléchargé. Si ça recommence : *Sécurité Windows → Protection contre les virus → Historique de protection* → **Restaurer**, puis ajoute le dossier `%LOCALAPPDATA%\SimCoach` aux exclusions. |
| L'affichage par-dessus le jeu n'apparaît pas | Mets le jeu en *plein écran fenêtré* ou *fenêtré sans bordure* (Windows n'affiche rien au-dessus du plein écran exclusif). |

Le **journal de Jeff** (onglet AFFICHAGE) montre tout ce que fait le programme : utile pour comprendre un problème.

## IA (facultatif)

Une IA peut répondre aux questions que Jeff ne connaît pas (« Jeff, question… ») et écrire le débrief de fin
de séance (avec une IA locale, il est rédigé une fois le jeu fermé, pour lui laisser la carte graphique). Assistant → étape **IA** : choisis le fournisseur, puis *Enregistrer* et *Tester*.

- **Ollama** (gratuit, sur ton PC) : installe [Ollama](https://ollama.com), puis dans un terminal
  `ollama pull qwen2.5:7b` (ou un modèle qui tient dans ta carte graphique).
- **Claude** (Anthropic) : colle ta clé API ([console.anthropic.com](https://console.anthropic.com)).
- **Autre fournisseur compatible OpenAI** (OpenAI, Mistral, OpenRouter, LM Studio…) : adresse de l'API,
  nom du modèle et clé.

La clé reste sur ton PC. Avec un fournisseur en ligne, chaque question est facturée par lui.

## Désinstaller

*Paramètres Windows → Applications → Applications installées → **SimCoach** → Désinstaller.*

SimCoach efface alors tout ce qu'il a installé : le programme, les raccourcis, tes réglages et tes données
(tours, records, références, setups de Jeff, enregistrements), les voix et la reconnaissance vocale. Il propose
ensuite, si tu en as :
- de supprimer les **modèles d'IA** téléchargés pour Jeff dans Ollama (réponds *Non* si tu t'en sers ailleurs ;
  Ollama lui-même se désinstalle à part) ;
- de supprimer tes **sauvegardes** (`Documents\SimCoach`).

Les setups déjà copiés dans les dossiers des jeux ne sont pas touchés. Pour garder tes données, fais d'abord une
sauvegarde (onglet GÉNÉRAL → *Sauvegarder*). SimCoach apparaît dans la liste des applications dès qu'il a été
lancé une fois avec un lanceur à jour.

## Licence

**Utilisation gratuite, tous droits réservés.** Tu peux télécharger et utiliser SimCoach gratuitement
depuis cette page. Toute reproduction, redistribution, modification ou revente, totale ou partielle, est
interdite sans l'accord de l'auteur : pour faire découvrir SimCoach, partage le lien de cette page plutôt
que les fichiers. Les composants libres utilisés (Python, pygame-ce, Vosk, Piper, Whisper…) restent sous
leur propre licence. Texte complet : [LICENSE](LICENSE).

© 2026 SimCoachDev
