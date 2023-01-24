## 💫 Tchap Web publie sa version 4, avec une nouvelle interface et des fonctionnalités à venir !

Après une phase de beta-test de deux mois, le mercredi 14 décembre 2022 à partir de 16h, tout les utilisateurs auront accès à la nouvelle version de Tchap Web.

Merci à tous nos beta-testeurs pour les riches retours d'expérience qu'ils nous ont partagés.

## Quoi de neuf sur Tchap web ? 

### Une nouvelle interface épurée et intuitive

* Nouvelles couleurs
* Mise à disposition d'un mode sombre

![Capture d’écran 2022-10-11 à 17 04 01](https://user-images.githubusercontent.com/45665538/195139130-de622efb-113b-45ae-b215-e77638a3e673.png)

![Capture d’écran 2022-10-11 à 18 00 10](https://user-images.githubusercontent.com/45665538/195141993-93430724-b10a-41be-a741-66b60e6f2cd5.png)



### Nouvelle organisation des messages

* Présentation des messages sous forme de bulles (modifiable dans les paramètres)
* Un panel étendu de réactions par emojis 


![Capture d’écran 2022-10-11 à 17 58 25](https://user-images.githubusercontent.com/45665538/195141564-97097f55-59c9-408b-b25e-bb6f1c6cbe5b.png)


## Comment y accéder ?

Tous les utilisateurs de Tchap Web sont automatiquement migrés sur la nouvelle version. Cette migration est transparente et ne provoque normalement pas de déconnexion.

[https://www.tchap.gouv.fr](https://www.tchap.gouv.fr/)

Cette version contient encore quelques petites irrégularités dont voici une liste. Cette liste est régulièrement mise à jour au fur et à mesure de l'élimination des problèmes.

Pour toute difficulté, vous pouvez nous contacter par mail à support@tchap.beta.gouv.fr. 

Vous pouvez également parcourir [la liste des tickets ouverts](https://github.com/tchapgouv/tchap-web-v4/issues/) afin de connaitre l'avancé du traitement des anomalies.

Merci à toutes et tous pour vos contributions, nous avons hâte de connaître vos retours 🙌

## Problèmes connus de Tchap Web v4
Dernière version : 14 décembre 2022 - Version 4.1.4

### Utilisateurs externes
Les utilisateurs externes, qui n'ont pas accès à certaines fonctionnalités, vont voir beaucoup de fonctionnalités qui ne leur paraitront ne pas fonctionner. cette situation est normale. Des messages d'erreur les avertirons en leur indiquant qu'ils n'ont pas le droit d'exécuter certaines actions.

Dans le futur, nous allons enlever les boutons correspondants aux fonctionnalités auxquelles ils n'ont pas accès, ce qui rendra l'interface plus compréhensible.

N'hésitez à faire des retours si des fonctionnalités qui ne marchent pas sont bloquantes : support@tchap.beta.gouv.fr.

### Déchiffrer ses messages
Lorsque vous avez des messages chiffrés sur Tchap Web dont vous ne pouvez pas voir le contenu, vous pouvez obtenir les clés Tchap de vos autres sessions existantes, sur Android ou iPhone. 


### Vos interlocuteurs n'arrivent pas à lire vos messages (ils sont encryptés)
Vous voyez vos messages et ceux de vos interlocuteurs, mais vos interlocuteurs voient vos messages encryptés (ne voient pas le contenu).

Ce problème est en cours d'investigation, nous cherchons activement des retours ! Si vous le voyez arriver, vous pouvez nous envoyer vos journaux pour que nous comprenions ce qui se passe, en allant dans Paramètres > Aide et A propos > Envoyer les journaux de débogage. Vous pouvez également nous en parler sur le [forum des beta-testeurs](https://www.tchap.gouv.fr/#/room/#TchapBtatesteursWebUW04vo6AmAs:agent.dinum.tchap.gouv.fr) ou à support@tchap.beta.gouv.fr.

Le problème est souvent résolu en rechargeant la page (Ctrl+Shift+R). Si ce n'est pas suffisant, essayez Paramètres > Aide et A propos > Vider le cache et recharger. Dans tous les cas laissez-nous une petite note pour nous dire ce qui a fonctionné pour vous.

### Vous n'arrivez pas à lire les messages d'un de vos contacts
Les messages d'un de vos contacts sont encryptés. Il se peut que cet utilisateur se retrouve dans le bug décrit ci-dessus. Envoyez lui les recommandations ci-dessus afin de débloquer la situation.

### Les notifications de bureau ont disparu
Les notifications sonores et visuelles dans le coin de l'écran ont disparu pour certains de nos utilisateurs. 
Suivi du problème : https://github.com/tchapgouv/tchap-web-v4/issues/267

### Pas de partage de salon par lien 
Le partage de salon privé depuis un lien n'est pas activable pour le moment. Les liens créés sur l'ancienne version sont toujours actifs.

### Liste rouge
Le bouton pour ajouter ou enlever son compte de la liste rouge n'est pas présent dans la nouvelle version web. Cette option existe toujours  dans les versions mobile Android ou Apple. 

Les comptes qui sont déjà en liste rouge restent cependant bien cachés des recherches.

### Annuaire des forums publics
Si vous ne trouvez pas le forum public que vous cherchez, c'est peut être qu'il est sur un autre annuaire. Lorsqu'on recherche un forum public existant, il faut sélectionner l'annuaire sur lequel on veut chercher. C'est une action supplémentaire, qui est temporaire, nous allons revenir à la normale ensuite.

![Screen Shot 2022-09-26 at 11 34 52](https://user-images.githubusercontent.com/911434/192244409-7cd63df4-58ed-4ac9-947e-ca0022ccde75.png)

### Invitation en masse
Il est possible d'inviter en masse en copiant et collant une liste d'emails séparé par une virgule : 
prenom1.nom1@beta.gouv.fr,prenom2.nom2@beta.gouv.fr,prenom3.nom3@beta.gouv.fr

<img width="727" alt="Screenshot 2022-10-21 at 18 08 33" src="https://user-images.githubusercontent.com/3725676/197240900-95adcfc0-9574-434e-90e2-fbee193f014e.png">

### Cookies autorisés
Comme mentionné sur https://tchap.beta.gouv.fr/faq#tcq02_008, Tchap Web nécessite obligatoirement l'utilisation des cookies pour fonctionner.
- Sur Firefox : il faut autoriser les `Cookies de pistage intersites`

Voici un exemple de configuration permettant l'usage de Tchap :

![image](https://user-images.githubusercontent.com/3725676/214269289-80a4b5bf-03e9-4fcd-b40b-e3d75cc9f547.png)



