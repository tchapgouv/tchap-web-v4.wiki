# Upgrade Element-web in Tchap

## technical study

When merging Element-web, at least three components are updated : 

- element-web : https://github.com/vector-im/element-web/releases
- matrix-react-sdk : https://github.com/matrix-org/matrix-react-sdk/releases
- matrix-js-sdk : https://github.com/matrix-org/matrix-js-sdk/releases

Before going to the upgrade operation, it is important to inspect the release notes of those components in order to list which impacts can be expected : 

- UX impacts :
    - **new feature** that will be deployed to users
    - **warnings** feature changes that should be explained to users, features that we don’t want to deploy. In this case, additionnel tchap customisations may apply
- Technical impacts :
    - tchap patch that can be removed
    - tchap patch can be broken
    - regression bugs
        - in the past we had several regressions with the update of the matrix-js-sdk

<aside>
🔑 This study might help us choose which element-web version we want to migrate to.
</aside>

<aside>
💡 Element Developers might also have good inputs on the matter.
</aside>

## code upgrade with subtrees and patches

Before taking actions in the react-sdk fork you will need to make sure all the latest changes from tchap-web subtree are pushed
  
### Matrix-react-sdk fork
- Check the version of matrix-react-sdk vA.B.C against the version of element you want to upgrade
- If not done yet clone matrix-react-sdk-tchap
- Checkout to the branch vA.B.C
- From this branch, merge with the branch `develop_tchap`
- Fix all the conflicts and push the changes
- Merge inside `develop_tchap`

### In tchap-web
- After you have merged, you can follow the legacy code upgrade below, which are the same processes.
- Once merged with the new element version, you can pull the changes from the subtree
- And finally apply the merge patche for matrix-js-sdk only


## code upgrade - Legacy

The procedure below describes a merge of element web 1.11.30

```yaml
## Add element remote repository if you don’t have it
git remote add element https://github.com/vector-im/element-web.git --no-tags

## Fetch specific tag from element repository
git fetch element tag v1.11.30

## Create a new branch from tchap_develop 
git checkout origin/develop_tchap -b upgrade/element-web-v1.11.30

## Merge the last element-web release in Tchap-web
git merge v1.11.30

# Resolve the conflicts. 
# You will need to update element version in package.json :
..
"version-element-web": "1.11.30"
..


# yarn.lock will be in conflict, you need to regenerate it.
# To do this, you need to run yarn install, and have the new versions of yarn-linked-dependencies.
# The easiest is to reinstall with the script :
./scripts/tchap/install-yarn-linked-repositories.sh
## note : yarn install will fail because of postinstall scripts but the yarn.lock will be created

# Commit the merge.
git commit

## Next we want to migrate tchap patches

## Try to upgrade patches with merge-patches.sh. 
# For patches which don't conflict, it will recreate the patch. For those with conflict, it will write in patches_temp/ (see script file for docs on how to use)
bash ./scripts/tchap/merge-patches.sh merge

## Fix conflicted patches in /patches_temp (see script file for docs on how to use), then run : 
bash ./scripts/tchap/merge-patches.sh continue

For more information visit [patches/README.md](https://github.com/tchapgouv/tchap-web-v4/blob/develop_tchap/patches/README.md)

## Once all patches files haven been migrated, apply the patches and run the app :
yarn patches-reapply
yarn start 


## Create a PR for the branch upgrade/element-web-v1.11.30

## Run and fix the tests
yarn test
yarn cypress run 

## Manually testing the new upgrade (todo : where is the checklist in notion ? I think we have multiple checklists)

Two scopes must be tested in priority
- core features of Tchap
- testing new features, code impacted

- [x] créer un nouveau compte agent A
- [x] A. login avec un email
- [x] A. activer la sauvegarde automatique (il faut envoyer un premier message pour déclencher le dialog
  - [x] vérifier le vocabulaire utilisé : "Sauvegarde automatique des messages", "code de récupération" (pas de mention de la passphrase)
- [x] A. inviter un interne dans un salon, vérifier qu'il peut rejoindre le salon
  - [x] inviter en cherchant par nom, prenom
  - [x] inviter par email 
- [x] A. essayer d'inviter un externe dans un salon sans externe, ca doit être impossible
- [x] A. creer une room disponible pour les externe, inviter un externe E
- [x] E. créer un nouveau compte externe suite à l'invitation
- [x] E. login avec email. Rejoindre le salon dans lequel on est invité.
- [x] E. envoyer un fichier à travers l'anti-virus
- [x] E. vérifier que les externes n'ont pas accès à :
  - [x] la création de salon
  - [x] la liste des forum
  - [x] l'annuaire (chercher qqn ne donne aucun résultat)
- [x] A. exporter les participants de la room
- [x] A. logout, faire la procédure "Oublié mon mot de passe"
  - [x] le code de récupération doit être demandé, ensuite les messages sont bien déchiffrés
- [x] A. expirer le compte, vérifier que les clients affichent un truc cohérent, et qu'on peut réactiver le compte (si l'expiration est active)~
- [x] A. supprime son compte

En remplacement des cypress tests s'ils ne marchent pas : 
 - dans le message composer, on ne peut pas partager sa position
 - dans les settings, on ne voit pas "Expérimental/Labs"
 - in a public room
   - green icon in sidebar, header, room info
   - you cannot enable encryption
   - you cannot invite externs
 - in a private room
   - red icon in sidebar, header, room info
   - you cannot disable encryption
   - you can switch to allow-externs
 - in a private room with externs
   - orange icon in sidebar, header, room info
   - you cannot disable encryption
   - you cannot disallow externs
   - room header displays "ouvert aux externes"

## Merge the PR after review (don't squash, we want element history) into develop_tchap. TO BE DISCUSSED : a squash and merge is cleaner. History is still available in the PR.
# name merge commit like this
name : upgrade element 1.11.30
