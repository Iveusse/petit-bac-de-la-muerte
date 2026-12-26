# Petit bac de la muerte

Petit bac à plusieurs : une lettre, 5 thèmes, chacun écrit sur son téléphone. Même principe que [Quiz de la muerte](https://github.com/Iveusse/quiz-de-la-muerte).

**Jouer** : https://iveusse.github.io/petit-bac-de-la-muerte/

- **Avec une télé** : ouvre la page sur l'écran relié à la télé, les joueurs scannent le QR code (16 maximum).
- **Sans télé** : un joueur lance la partie, partage le QR code ou le lien, et joue aussi. Son téléphone fait tourner la partie, il doit garder le jeu ouvert.

## Règles

- 5 thèmes sont tirés au sort à chaque manche. Avant la manche, on peut en changer : au hasard sur la télé, ou au choix dans la liste sur le téléphone du premier arrivé.
- La lettre tombe au dernier moment, sans redite dans la partie. Les 26 lettres peuvent sortir.
- Une réponse valide vaut 500 points, plus jusqu'à 500 selon la rapidité. L'heure retenue est celle de la dernière modification du mot.
- **Doublon** : si deux joueurs ont la même réponse, elle vaut 0 pour tous. Accents, majuscules, articles et pluriels ne comptent pas.
- **Mauvaise lettre** : 0, vérifié automatiquement. L'article peut être ignoré (Le Havre va pour L ou H), et pour une personne on accepte le prénom ou le nom.
- **Validité** : après la manche, on passe les thèmes un par un. Une réponse est refusée si plus de la moitié des autres joueurs sont contre. Le nombre de refus qu'il faut est affiché à l'écran (1 à deux joueurs, 2 à trois ou quatre, 3 à cinq ou six). Un mot reconnu demande un refus de plus à partir de quatre joueurs, sans dépasser l'unanimité.
- **Avis du jeu** : « Mot reconnu » (bonne lettre, pas de doublon, trouvé sur Wikipédia ou le Wiktionnaire), « Mot inconnu » (trouvé nulle part) ou « À vous de juger » (thème trop libre, ou pas de réseau). Le jeu ne sait pas si le mot colle au thème : cet avis ne donne pas de points, il rend juste la réponse plus dure à refuser.

- **Voler** : une fois par partie, au lieu de répondre à un thème, on choisit un joueur sans voir son mot. Si son mot est valide, on prend ses points et il a 0. Sinon le vol est perdu. Plusieurs voleurs sur le même mot se partagent les points, et on ne peut rien voler à un voleur.
- **Rien à dire ?** On laisse vide. Un thème où personne n'a répondu est sauté à la vérification.

## Technique

- Thème clair ou sombre au choix sur chaque appareil, réglage partagé avec Quiz de la muerte.
- Site statique sans étape de build. L'écran de la télé (ou le téléphone de celui qui lance) tient la partie, sauvegardée dans son navigateur.
- Les échanges passent par Supabase Realtime (messages éphémères, aucune table), réglé dans `js/config.js`.
- Les réponses à vérifier sont envoyées à Wikipédia et au Wiktionnaire, sans nom de joueur (`js/lookup.js`).
- Thèmes dans `js/themes.js`, une ligne chacun. Points, lettres et doublons dans `js/rules.js`.
- `npm test` vérifie les règles.
- `vendor/` : @supabase/realtime-js (MIT), qrcode-generator (MIT), polices Nunito et Ribeye (OFL).
