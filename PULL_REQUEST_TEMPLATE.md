<!-- Merci ! Ce modèle aide la personne qui relit votre code. Les consignes comme celle-ci
     restent cachées une fois la demande envoyée : vous pouvez les laisser. -->

## Ce qui change

<!-- En quelques mots : ce que fait votre modification. Listez les fichiers touchés,
     avec une phrase pour chacun si ce n'est pas évident. -->

## Pourquoi

<!-- Le problème réglé ou l'idée ajoutée. Reliez l'issue avec « Closes #12 »
     (le mot « Closes » reste en anglais pour que GitHub ferme l'issue tout seul). -->

## Comment c'est vérifié

<!-- Sur le banc de test : quel serveur, ce que vous avez tapé, ce que vous avez vu en jeu.
     Pour des scripts Skript, recopiez la dernière ligne du contrôle local (« 0 erreur »). -->

## À regarder de près

<!-- Facultatif : un passage délicat, un doute, une question pour la relecture. -->

## Mise en prod

<!-- Seulement si vous touchez des scripts Skript (.sk). Un fichier par ligne, dans l'ordre où ils
     doivent partir (d'abord celui qui définit les fonctions), avec les serveurs. Par exemple :
     1. global/afk.sk : partout
     2. hub/billiards.sk : hub -->

## Avant d'envoyer

**Pour toutes les demandes**

- [ ] Aucun secret ni adresse IP dans le code : ni mot de passe, ni jeton, ni clé, ni fichier `.env`,
      ni adresse technique de serveur (`<A_REMPLIR>` à la place).
- [ ] Aucune donnée de joueur : ni e-mail, ni liste d'UUID, ni base, ni journal, ni monde.
- [ ] Les textes sont en français, avec les accents (é, è, à, ç…), en mots simples.
- [ ] Tout ce que j'ajoute est à moi ou libre d'être réutilisé (sinon, c'est noté dans `TIERS.md`).
- [ ] Essayé sur le banc de test, pas sur le vrai serveur.

**Si je touche des scripts Skript (`.sk`)**

- [ ] Le contrôle local est passé : `mq verifier <serveur>` (il lance `outils/ci/verifier-ci.sh` du banc)
      finit par « 0 erreur ».
- [ ] J'ai rechargé un seul fichier à la fois (`/sk reload hub/mon-script.sk`), jamais tous les scripts
      d'un coup (`/sk reload all` ou `/sk reload scripts`).
- [ ] La mise en prod se fait après la fusion, par un admin, avec `deployer.sh` : je ne copie rien
      moi-même sur un serveur.

**Pour finir**

- [ ] Je me suis ajouté au `CONTRIBUTORS.md` de ce dépôt, dans cette demande (si je le souhaite).
      Pour un script : `MineQuack/skript/public/CONTRIBUTORS.md`, pas celui du dossier du banc.
