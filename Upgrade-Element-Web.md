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
git push origin upgrade/element-web-v1.11.30

## create a separate PR to solve conflicts 
git checkout upgrade/element-web-v1.11.30 -b upgrade/element-web-v1.11.30_fix_conflicts

# resolve conflicts in package.json first and refresh yarn.lock
# if needed you unlink the matrix-react-sdk and matrix-js-sdk
yarn unlink matrix-react-sdk
yarn unlink matrix-js-sdk
yarn install

#note : yarn install will fail because of postinstall scripts but the yarn.lock will be created

## Create a PR to merge your conflicts into the upgrade branch upgrade/element-web-v1.11.30

## Next we want to migrate tchap patches

## merge patches with dedicated script
bash ./scripts/tchap/merge-patches.sh merge

## fix patches with dedicated script
bash ./scripts/tchap/merge-patches.sh continue


## Once all patches haven been migrated, reactivate patch-apply and build the app, run the test
`        "postinstall": "./scripts/tchap/apply_patches.sh"`
yarn patches-reapply
yarn test

## push the branch 
git push origin upgrade/element-web-v1.11.30
# Create a pull request to merge your branch into element-rebase. (Dont squash element commits: we want to preserve the git history)test the review app

# When you PR is approved, ( EDIT: you can squash your commits -> this is not possible, because squashing commits means rewriting history, we do not allow this in tchap web); only your merged commits not the element commits.
# merge in develop

# name merge commit like this
name : Bump to 4.3.2_1.11.30 (element-web upgrade)

# When PR was merged you should add a tag on the commit to checkout easily this merge in the future if necessary.
git tag tchap-4.3.2_1.11.30
```

## Testing the new upgrade

Two scopes must be tested in priority
- core features of Tchap
- testing new features, code impacted