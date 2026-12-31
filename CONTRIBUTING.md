# Contribuer à MineQuack

Merci de vouloir aider ! MineQuack, c'est un serveur **par la communauté, pour la communauté** —
par les joueurs, pour les joueurs. C'est un projet bénévole : on le fait pour le plaisir,
pour montrer ce qu'on sait faire et pour apprendre ensemble.

Ce guide vaut pour tous les dépôts de MineQuack Studio, sauf ceux qui ont leur propre guide.

> **En bref**
> - Jamais de secret, jamais de donnée de joueur.
> - Une idée ou un bogue : une issue, avec le bon modèle.
> - Une branche par sujet, des commits au format `feat(survie): ce qui change`, un essai sur le banc de test.
> - Quelqu'un relit avant chaque fusion.

## Les deux règles d'or

1. **Jamais de secret.** Pas de mot de passe, de jeton, de clé, de fichier `.env`, d'adresse IP
   ni d'adresse technique de serveur. Dans un fichier de réglages, remplacez la valeur par `<A_REMPLIR>`.
2. **Jamais de donnée de joueur.** Pas d'adresse e-mail, d'adresse IP, de liste d'UUID,
   de base de données, de journal (log), de sauvegarde, de monde ni de fichier `variables.csv`.

Une erreur peut arriver. Si un secret ou une donnée part sur GitHub, **prévenez tout de suite un admin
en privé** (Shamallow_ ou Norath1211). N'essayez pas de le cacher seul : effacer le commit ne suffit pas,
il faut aussi changer le secret, et on le fera ensemble.

Et aussi : ce que vous ajoutez doit être à vous, ou libre d'être réutilisé. Pas de construction,
de musique, d'image, de greffon ou de code pris sur internet sans en avoir le droit.
Ce qui vient de quelqu'un d'autre est noté dans le fichier `TIERS.md` du dépôt.

## Rejoindre l'équipe Communauté

1. Créez un compte GitHub (gratuit) et activez la double authentification.
2. Ouvrez un ticket sur le [Discord](https://discord.gg/s2ph8ktvMQ) :
   donnez votre pseudo GitHub et dites-nous ce que vous aimez faire.
3. Un admin vous invite dans l'organisation MineQuack Studio (vous recevez un e-mail de GitHub à accepter),
   puis dans l'équipe **Communauté**.
4. Vous voyez alors les dépôts ouverts à la communauté et le tableau de suivi.
   Quelques dépôts restent réservés à l'équipe, parce qu'ils protègent le serveur : c'est normal.

Pas besoin de savoir coder : les constructeurs et les testeurs sont les bienvenus.

## Proposer une idée ou signaler un bogue

- **Vous jouez ?** En jeu : `/suggestion`, `/bug` ou `/report`. Ou sur le Discord.
  Un problème avec un joueur (triche, insulte, objet volé) passe toujours par `/report`, jamais par une issue.
- **Vous êtes dans l'équipe Communauté ?** Ouvrez une issue dans le bon dépôt, avec le modèle
  **« Bogue »** ou **« Idée ou demande »**. Une issue = un seul sujet. Regardez d'abord si elle n'existe pas déjà.
- **Une faille** (un moyen de tricher, de faire planter un serveur, de prendre des droits…)
  ne s'écrit **jamais** dans une issue, même dans un dépôt privé :
  lisez [comment signaler une faille](https://github.com/MineQuack-Studio/.github/blob/main/SECURITY.md).

## Suivre les projets : le tableau « MineQuack — suivi »

Tous les projets sont sur le tableau **« MineQuack — suivi »**, dans l'onglet
[Projects](https://github.com/orgs/MineQuack-Studio/projects) de l'organisation.

| Colonne | Ce que ça veut dire |
|---|---|
| **Idées** | proposée, pas encore décidée : on en discute |
| **À faire** | acceptée, personne dessus : vous pouvez la prendre |
| **En cours** | quelqu'un travaille dessus |
| **À relire** | une demande de modification attend sa relecture |
| **Fait** | terminé et en ligne sur le serveur |

Chaque carte indique aussi le **serveur** concerné, sa **catégorie** (mini-jeu, bogue, outil…)
et qui l'a proposée.

**Prendre une tâche :** écrivez « Je prends » sur l'issue et dites-le sur le Discord.
On vous l'attribue et la carte passe dans « En cours ». Si vous ne pouvez plus avancer,
dites-le simplement : quelqu'un d'autre reprendra, et ce n'est pas grave.

## Travailler en groupe

1. **Mettez-vous d'accord sur le Discord** avant de commencer un gros morceau :
   qui fait quoi, et comment.
2. **Une branche par sujet**, partie de `main`, nommée `pseudo/sujet` (par exemple `zarivox/spleef`).
   On ne travaille jamais directement sur `main`. Si vous ne pouvez pas créer de branche dans le dépôt,
   faites d'abord votre copie avec le bouton **Fork**, et travaillez dedans.
3. **Des commits petits et clairs**, au format `type(portée): ce qui change`, en français :
   `feat(survie): fusion des élytres et du plastron`. Le détail est juste en dessous,
   dans [Le message d'un commit](#le-message-dun-commit).
4. **Testez sur le banc de test** (dépôt `minequack-dev-env`), jamais sur le vrai serveur.
5. **Ouvrez une demande de modification** (pull request) vers `main` et remplissez le modèle.
   Écrivez `Closes #12` pour relier l'issue 12 : le mot doit rester en anglais pour que GitHub
   ferme l'issue tout seul. La carte passe dans « À relire ».
6. **Relecture :** au moins une autre personne relit. On discute dans la demande, avec bienveillance :
   on parle du code, pas de la personne. Les corrections se font sur la même branche.
7. **Fusion et mise en ligne :** quand la relecture est bonne, quelqu'un de l'équipe fusionne.
   Personne ne fusionne sa propre demande sans relecture. La mise en ligne sur le serveur est faite
   par un admin, après un essai sur le banc de test.

À plusieurs sur un même sujet : partagez une branche et répartissez-vous les fichiers sur le Discord,
pour ne pas modifier le même fichier en même temps.

## Le message d'un commit

On suit la **convention Angular**, qu'on appelle aussi « Conventional Commits ». Tout le monde
écrit pareil : on voit d'un coup d'œil ce que fait chaque commit, et l'historique reste propre.

```
type(portée): ce qui change
```

- **Le type**, en anglais et en minuscules :

  | Type | Quand l'utiliser |
  |---|---|
  | `feat` | une nouveauté : un script, une commande, un mini-jeu, un objet |
  | `fix` | la correction d'un bogue |
  | `perf` | moins de lag, sans rien changer pour les joueurs |
  | `refactor` | du code réorganisé, sans rien changer pour les joueurs |
  | `docs` | un guide, un README, des commentaires |
  | `chore` | le reste : réglages, rangement, outils |
  | `revert` | l'annulation d'un commit d'avant |

- **La portée**, entre parenthèses et en minuscules : le serveur ou le sujet touché
  (`survie`, `hub`, `crea`, `global`, `echecs`, `votes`…).
- **Deux-points et une espace**, collés à la parenthèse : `feat(survie): `, et pas `feat (survie) :`.
- **Ce qui change**, en français avec les accents, en une phrase courte : une minuscule au début,
  pas de point à la fin.

Par exemple :

```
feat(survie): fusion des élytres et du plastron
fix(poker): cacher au joueur le dos de ses propres cartes
docs(banc): expliquer comment couper les scripts d'exemple
```

Dans GitHub Desktop, cette phrase va dans la case **Summary**, en bas à gauche, avant de cliquer sur
**Commit**. Le titre de la demande de modification suit le même format.
Pour aller plus loin : [conventionalcommits.org](https://www.conventionalcommits.org/fr/v1.0.0/).

## Les scripts Skript : du banc au serveur

Presque tout MineQuack est écrit en Skript (fichiers `.sk`). Un script suit toujours ce chemin :

1. **Sur le banc de test**, rechargez **un seul fichier à la fois** : `/sk reload hub/mon-script.sk`.
   Jamais `/sk reload all` ni `/sk reload scripts` : tout recharger d'un coup fige le serveur,
   et on ne sait plus quel fichier a causé une erreur.
2. **Avant d'envoyer**, lancez le contrôle local, le même que celui de GitHub :
   `mq verifier <serveur>` (par exemple `mq verifier survie`). Il lance `outils/ci/verifier-ci.sh`
   du banc et doit finir par « 0 erreur ». Le contrôle de GitHub a peu de minutes par mois et peut
   être en pause : dites alors dans la demande que le contrôle local est passé.
3. **Dans la demande de modification**, listez les fichiers à mettre en prod, dans l'ordre (d'abord celui
   qui définit les fonctions), avec les serveurs. Le modèle a une case pour ça.
4. **Après la fusion**, un admin met en prod avec `deployer.sh` : il prend la version de `main`,
   voit ce qui change, puis la confirme. Rien ne part tout seul de GitHub vers les serveurs,
   et personne d'autre ne copie de fichier sur un serveur.

Le pas à pas complet, commande par commande, est sur la page
[Bien démarrer](https://github.com/MineQuack-Studio/minequack-dev-env/blob/main/DEMARRER.md) du banc de test.
Ce que vérifie le contrôle est expliqué dans le
[guide des scripts](https://github.com/MineQuack-Studio/minequack-skript/blob/main/CONTRIBUTING.md).
Ces deux pages ne s'ouvrent que pour l'équipe et la Communauté, tant que les dépôts sont privés.

## Écrire

- Les textes que voient les joueurs sont en français, avec les accents, en mots simples.
- Suivez le style du fichier que vous modifiez.
- Expliquez en commentaire ce qui n'est pas évident.

## Vous ajouter aux crédits

Chaque dépôt a un fichier `CONTRIBUTORS.md`. Dans votre demande de modification, ajoutez une ligne
au tableau « Contributeurs » : votre pseudo, votre lien GitHub et ce que vous avez fait.
Pseudo et lien GitHub seulement : jamais de vrai nom ni d'adresse e-mail.

Prenez le `CONTRIBUTORS.md` du dépôt où vous proposez votre modification : sinon, votre ligne ne fait
pas partie de la demande. Pour un script, c'est celui de minequack-skript. Dans l'espace du banc, il est
dans `MineQuack/skript/public/CONTRIBUTORS.md`. Le `CONTRIBUTORS.md` du dossier du banc
(minequack-dev-env) appartient à un autre dépôt : une ligne ajoutée là n'arrive pas dans votre demande.

Vous avez construit ou testé sans toucher au code ? Demandez-le sur le Discord : on vous ajoute.

## Licence

En envoyant une contribution, vous acceptez qu'elle soit publiée sous la licence du dépôt
([CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr)), avec votre nom dans les crédits.

## Le respect avant tout

Lisez notre [code de conduite](https://github.com/MineQuack-Studio/.github/blob/main/CODE_OF_CONDUCT.md).
En résumé : on est gentil, patient, et on aide ceux qui débutent.

## Une question ?

Posez-la sur le [Discord](https://discord.gg/s2ph8ktvMQ). Il n'y a pas de question bête.
