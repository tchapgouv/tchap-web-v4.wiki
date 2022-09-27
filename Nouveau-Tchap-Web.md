Tchap Web sort sa version 4, avec une nouvelle interface et des fonctionnalités à venir !

Nous sommes encore en train de développer Tchap Web v4, et nous le déployons progressivement à un cercle d'utilisateurs réduit, qui s'agrandit avec le temps. Cette version contient encore des problèmes et des petites irrégularités. Voici une liste des principaux ci dessous. Elle est mise à jour régulièrement, au fur et à mesure que nous éliminons les problèmes.

Pour toute difficulté, vous pouvez nous contacter par mail à support@tchap.beta.gouv.fr. 

Si vous pensez avoir trouvé un problème avec le nouveau Tchap Web, vous pouvez regarder [la liste des tickets ouverts](https://github.com/tchapgouv/tchap-web-v4/issues/) et rajouter un commentaire, ou ouvrir un nouveau ticket.

## Communiqué
Tchap Web fait peau neuve !

Tchap Web sort sa version 4, avec une nouvelle interface et des fonctionnalités à venir 🆕

Nous sommes encore en train de développer cette version, et nous la déployons progressivement à un cercle d'utilisateurs réduit, qui s'agrandit avec le temps.

Comment y accéder ? (si vous n’avez pas basculé automatiquement)

Sauvegardez bien vos clés
Allez sur : https://www.tchap.gouv.fr/join-beta
Actualisez (Ctrl + R)
Ré-importez vos clés Tchap si nécéssaire
Cette version contient encore des problèmes et des petites irrégularités.

[Voici une liste des principaux.](https://github.com/tchapgouv/tchap-web-v4/wiki/Nouveau-Tchap-Web) Elle est mise à jour régulièrement, au fur et à mesure que nous éliminons les problèmes.

Pour toute difficulté, vous pouvez nous contacter par mail à [support@tchap.beta.gouv.fr](mailto:support@tchap.beta.gouv.fr).

Si vous pensez avoir trouvé un problème avec le nouveau Tchap Web, vous pouvez également regarder [la liste des tickets ouverts](https://github.com/tchapgouv/tchap-web-v4/issues/) et rajouter un commentaire, ou ouvrir un nouveau ticket.

Merci à toutes et tous pour vos contributions, nous avons hâte de connaître vos retours 🙌

L’Équipe Tchap

## Problèmes connus de Tchap Web v4
Dernière version : 26 sep 2022

### Pas de création de compte
Pour le moment, il n'y a pas de page pour créer un compte sur le nouveau Tchap Web. Vous pouvez utiliser l'application Android ou iPhone pour créer un compte.

### Utilisateurs externes
Les utilisateurs externes, qui n'ont pas accès à certaines fonctionnalités, vont voir beaucoup de fonctionnalités qui ne marchent pas, et c'est normal. Ils verront des messages d'erreur leur disant qu'ils n'ont pas le droit d'exécuter certaines actions.

Dans le futur, nous allons enlever les boutons correspondants aux fonctionnalités auxquelles ils n'ont pas accès, ce qui rendra l'interface plus compréhensible.

### Déchiffrer ses messages
Lorsque vous avez des messages chiffrés sur Tchap Web dont vous ne pouvez pas voir le contenu, vous pouvez obtenir les clés Tchap de vos autres sessions existantes, sur Android ou iPhone. Il peut y avoir des dysfonctionnement avec les iPhone : Tchap Web n'arrive pas à obtenir les clés.

Inversement, si vous avez des message chiffrés sur mobile et que vous voulez les récupérer de Tchap Web, cela ne marche actuellement pas. Tchap Web n'affiche pas le dialogue pour initier l'échange en vérifiant des emojis.

Cas particulier : si vous avez Tchap Web v2 (ancienne version) dans un navigateur et Tchap Web v4 (nouvelle version) dans un autre navigateur, vous pouvez avoir des problèmes lorsque v2 récupère des messages de v4.

### Inviter des utilisateurs externes dans un salon
Cela ne fonctionne pas actuellement.

### Pas de différence d'affichage entre les salons privés et les forums publics
Précédemment ils avaient des icônes différentes. Pour le moment il n'y a plus cette différentiation.

La mention "ouvert aux externes" pour les salons privés ouverts aux externes est aussi absente pour le moment.

### Pas de partage de salon par lien 
Le partage de salon privé depuis un lien n'est pas activable pour le moment. Les liens créés sur l'ancienne version sont toujours actifs.

### Liste rouge
Le bouton pour mettre ou enlever son compte sur la liste rouge est pour le moment absent. 

Les comptes qui sont déjà en liste rouge restent cependant bien cachés des recherches.

### Annuaire des forums publics
Si vous ne trouvez pas le forum public que vous cherchez, c'est peut être qu'il est sur un autre serveur. Lorsqu'on recherche un forum public existant, il faut sélectionner le serveur sur lequel on veut chercher. C'est une action supplémentaire, qui est temporaire, nous allons revenir à la normale ensuite.

![Screen Shot 2022-09-26 at 11 34 52](https://user-images.githubusercontent.com/911434/192244409-7cd63df4-58ed-4ac9-947e-ca0022ccde75.png)

### Répondre à un message contenant une image cause une erreur
On voit "Quelque chose s'est mal déroulé" et la réponse n'est pas créée. Actualisez la page pour effacer l'erreur. On ne peut actuellement pas répondre à un message s'il contient une image.

L'équipe y travaille [ici](https://github.com/tchapgouv/tchap-web-v4/issues/159)

### Inviter une personne par email peut causer des problèmes
Quand vous voulez inviter une personne à commencer une conversation privée, ou à rejoindre un salon, et que vous spécifiez son email, cela peut ne pas marcher ou créer des conversations en double. 
Si vous invitez la personne en tapant son nom et prénom et en la sélectionnant dans les suggestions affichées, cela fonctionne.