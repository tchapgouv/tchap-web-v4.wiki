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


## code upgrade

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

--
## If you have conflicts, fix them in a separate branch
CONFLICT (content): ....


## Add all files to merge commit with their conflicts and create a PR with the conflicts
git add .
git merge --continue
git push origin HEAD

## create a separate PR to solve conflicts 
git checkout upgrade/element-web-v1.11.30 -b upgrade/element-web-v1.11.30_fix_conflicts

# resolve conflicts in package.json first and refresh yarn.lock
``package.json``

# yarn.lock will be in conflict, you need to regenerate it.
# To do this, you need to run yarn install, and have the new versions of yarn-linked-dependencies.
# The easiest is to reinstall with the script :
./scripts/tchap/install-yarn-linked-repositories.sh
## note : yarn install will fail because of postinstall scripts but the yarn.lock will be created

## Next we want to migrate tchap patches

## merge patches with dedicated script
bash ./scripts/tchap/merge-patches.sh merge

## fix patches with dedicated script
bash ./scripts/tchap/merge-patches.sh continue

For more information visit [patches/README.md](https://github.com/tchapgouv/tchap-web-v4/blob/develop_tchap/patches/README.md)

## Once all patches haven been migrated, reactivate patch-apply and build the app, run the test
yarn patches-reapply
yarn test
yarn cypress run 

## push the branch 
## Create a PR to merge upgrade/element-web-v1.11.30_fix_conflicts into the upgrade branch upgrade/element-web-v1.11.30
## When you PR is approved, you can squash your commits and name it like this : 
name : upgrade element 1.11.30 fix conflicts and upgrade patches

##update element version in package.json
..
"version-element-web": "1.11.30"
..

## create a PR for the branch upgrade/element-web-v1.11.30
## check that the package version is correct
## have it reviewed
## merge it (don't squash, we want element history) into develop_tchap. TO BE DISCUSSED : a squash and merge is cleaner. History is still available in the PR.
# name merge commit like this
name : upgrade element 1.11.30

# When PR was merged you should add a tag on the commit to checkout easily this merge in the future if necessary.
git tag tchap-4.3.2_1.11.30
```

## Manually testing the new upgrade

Two scopes must be tested in priority
- core features of Tchap
- testing new features, code impacted

- [ ] créer un nouveau compte agent A
- [ ] A. login avec un email
- [ ] A. activer la sauvegarde automatique (il faut envoyer un premier message pour déclencher le dialog
  - [ ] vérifier le vocabulaire utilisé : "Sauvegarde automatique des messages", "code de récupération" (pas de mention de la passphrase)
- [ ] A. inviter avec un interne par email dans un salon, vérifier qu'il peut rejoindre le salon
- [ ] A. rechercher par prenom,nom un autre interne (si possible d'une autre instance) et l'inviter dans ce meme salon, verifier qu'il peut rejoindre le salon
- [ ] A. creer une room disponible pour les externe, inviter un externe E
- [ ] E. créer un nouveau compte externe suite à l'invitation
- [ ] E. login avec email
- [ ] E. envoyer un fichier à travers l'anti-virus
- [ ] E. vérifier que les externes n'ont pas accès à la création de salon et l'annuaire
- [ ] A. exporter les participants de la room
- [ ] A. logout, faire la procédure "Oublié mon mot de passe"
  - [ ] le code de récupération doit être demandé, ensuite les messages sont bien déchiffrés
- [ ] A. expirer le compte, vérifier que les clients affichent un truc cohérent, et qu'on peut réactiver le compte (si l'expiration est active)
- [ ] A. envoyer un message au support (vérifier que les boutons sont tjs au bon endroit dans l'interface, et que le message est bien arrivé)
- [ ] A. supprime son compte
