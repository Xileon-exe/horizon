# Preuve « après » — sélection de texte par glisser dans le chat

Commit testé : `9baa514d7bb46cb0c6e4b034382fe43e114cf54f`
- Branche : `fix/chat-drag-selection` dans `D:\hz\horizon`
- Base : `2da1c007d805b4090fc10812762944a3d1a59667` + patch `chat-drag-selection.patch`
- Message : `fix(chat): select text when dragging in the chat input`
- Auteur/committer : Xileon-exe <193354266+Xileon-exe@users.noreply.github.com>, 2026-12-17 10:36:45 +0000
- Diff : 5 fichiers, +103 / −4 (identique au patch joint)

## Construction
- Outil : Rust 1.99.1 `x86_64-pc-windows-gnu`, copié dans `D:\hz\rust-tc` (chemin ASCII).
  Raison : `ld` GNU n'arrive pas à ouvrir les .rlib sous `C:\Users\Léo\...` (caractère non ASCII).
- Binutils/GCC : MSYS2 mingw64 dans `D:\hz\binutils\mingw64\bin` (binutils 2.47, GCC 16.2).
- Commande : `cargo build --locked --profile fast -p horizon-game --bin horizon-client --jobs 2`
  avec `CARGO_HOME=D:/hz/cargo-home`, `CARGO_TARGET_DIR=D:/hz/target`, `RUSTFLAGS="-C debuginfo=0"`,
  `CARGO_PROFILE_FAST_OPT_LEVEL=1`.
- Résultat : `BUILD EXIT 0`, binaire `D:\hz\target\fast\horizon-client.exe` (313 918 451 octets).
- Limite : profil `fast` avec optimisation niveau 1, pas le profil release du CI.

## Lancement du test
- Client compilé lancé via `horizon-ctl` de la Nightly installée (`nightly-2026-12-13-7ec3f5b`).
- Ressources préparées : `C:/Users/Léo/AppData/Roaming/horizon-launcher/versions/native-7ec3f5b-46cc55e470f9/.local/horizon-client/26.3`.
- Profil isolé : `HORIZON_HOME=D:/hz/after/home` (les sauvegardes/options de Léo ne sont pas touchées).
- Monde : `AfterProof`, graine 42, distance de rendu 4, solo, survie.
- Fenêtre : taille par défaut (1280×720 logique, échelle écran 1,25 → captures 1600×900), GUI 534×300,
  champ de chat `[4, 288, 530, 12]` — mêmes coordonnées que la preuve « avant ».
- Le client compilé répond au protocole `0.1.3` (`hello`), identique à celui de `horizon-ctl`.

## Résultats des vérifications
1. Surlignage de la plage glissée — OK
   - Glisser souris de x=6 à x=48, y=294 : `03-after-drag.png` montre « hello world » surligné (fond clair).
   - Avant (Nightly non patchée) : `../avant/03-after-drag.png` ne montrait aucun surlignage.
   - `01-chat-open.png`, `02-chat-typed.png` : mêmes étapes que l'avant, texte « hello world » tapé.

2. Curseur qui suit — OK
   - Glisser jusqu'à x=20 : « hel » surligné (`04-drag-short.png`).
   - Glisser jusqu'à x=30 : « hello » surligné (`04c-drag-medium.png`).
   - Glisser jusqu'à x=48 : « hello world » entier surligné (`03-after-drag.png`).
   - Limite : `horizon-ctl drag-at` envoie appui, déplacements puis relâchement en une commande.
     Aucune capture « bouton encore enfoncé » séparée ; la fin de sélection qui suit la position
     est démontrée par ces trois points d'arrivée différents.

3. Arrêt au relâchement — OK
   - Après le glisser court, `04b-released-3s-later.png` prise 3 s plus tard montre la même
     sélection « hel » : elle n'a pas continué à s'étendre après le relâchement.

4. Glisser commencé hors du champ — OK
   - `05a-before-outside-drag.png` : après un clic dans le champ, aucune sélection (« hello world » sans fond).
   - Glisser de (6, 250) hors champ jusqu'à (48, 294) dans le champ : `05-outside-drag.png` ne montre
     aucun surlignage ; le texte reste « hello world » et l'écran reste `chat`.

5. Envoi du message — OK
   - Touche Entrée : `06-message-sent.png` montre `<Player61628> hello world` dans le chat.
   - `horizon-ctl chat-log` → `{"chat":["<Player61628> hello world"]}`.
   - `horizon-ctl screen` → `{"buttons":[],"screen":"playing"}`.

## Fichiers
Dossier : `C:\Users\Léo\preuve-chat-drag\apres\`
- `00-world.png` — monde chargé avant ouverture du chat
- `01-chat-open.png` — chat ouvert
- `02-chat-typed.png` — « hello world » tapé
- `03-after-drag.png` — glisser complet 6→48 : « hello world » surligné
- `04-drag-short.png` — glisser 6→20 : « hel » surligné
- `04b-released-3s-later.png` — 3 s après relâchement : même sélection
- `04c-drag-medium.png` — glisser 6→30 : « hello » surligné
- `05a-before-outside-drag.png` — avant glisser hors champ : aucune sélection
- `05-outside-drag.png` — glisser (6,250)→(48,294) : aucune sélection
- `06-message-sent.png` — message envoyé visible dans le chat
- `horizon-client-after.log` — journal du client compilé (copie de `D:\hz\after\home\logs\latest.log`)
- `README.md` — ce récapitulatif

Preuve avant : `C:\Users\Léo\preuve-chat-drag\avant\`
- `01-chat-open.png`, `02-chat-typed.png`, `03-after-drag.png` (aucun surlignage), `04-keyboard-select.png` (sélection clavier OK), `nightly-latest.log`

## Limites et remarques
- Preuve faite avec le client compilé localement (profil fast, optimisation 1) et `horizon-ctl` de la Nightly.
- Le rendu se met en pause quand la fenêtre n'est plus au premier plan ; la fenêtre a été remise au premier plan
  pour les captures. L'option `pauseOnLostFocus` a été passée à `false` via `horizon-ctl options-set` dans le
  profil isolé `D:/hz/after/home` uniquement.
- Le monde et le profil du joueur (`C:\Users\Léo\...\horizon`) n'ont pas été modifiés.
- Aucune PR, aucun ticket, aucun push ni publication GitHub n'a été fait. Aucun fichier personnel supprimé.
- Espace disque après travail : `C:` ~1,4 Go libres, `D:` ~5,1 Go libres.
