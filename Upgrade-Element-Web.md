### Mise à jour de Element-web dans Tchap

When merging Element-web, at least three components are updated : 

- element-web : https://github.com/vector-im/element-web/releases
- matrix-react-sdk : https://github.com/matrix-org/matrix-react-sdk/releases
- matrix-js-sdk : https://github.com/matrix-org/matrix-js-sdk/releases

Before going to the merge operation, it is important to inspect the release notes of those components in order to list which impacts can be expected : 

- UX impacts :
    - new feature that will be deployed to users
    - feature changes that should be explained to users
    - features that we don’t want to deploy. In this case, additionnel tchap customisations may apply
- Technical impacts :
    - tchap patch that can be removed
    - tchap patch can be broken
    - regression bugs
        - in the past we had several regressions with the update of the matrix-js-sdk

<aside>
🔑 This study might help us choose which element-web version we want to migrate to.

</aside>

<aside>
💡 Element developers might also have good inputs on the matter.

</aside>

Olivier : ce sont mes notes du dernier “merge” de element web 1.11.9-rc.2 dans tchap web v4

```yaml
## Add element remote repository if you don’t have it
git remote add element git@github.com:vector-im/element-web.git --no-tags

## Fetch specific tag from element repository
git fetch element tag v1.11.9-rc.2

## Create a new branch from tchap_develop 
git checkout origin/develop_tchap -b upgrade/element-web-v1.11.9-rc.2

## Merge the last element-web release in Tchap-web
git merge v1.11.9-rc.2

--
## resolve conflicts 

# This part is a bit touchy, the idea is to merge in two commits :
# - 1) first the none conflicts files
# - 2) then conflicted and fix build files
# We do it with stashing the modification in 2) 

# Please RESOLVE conflicts or/and FIX build issue then stash to apply them later.

<resolve conflicts>
#execute automatic tests
yarn test

# execute manual tests, when conflicts are resolved you can go on

##if using yarn links, unlink the repo to test if the patch are in conflicts
yarn unlink matrix-react-sdk
yarn unlink matrix-js-sdk
yarn install --force

##
#in case of conflicts with patch recreate it "yarn patch-make <patch-name>"

git stash -u (stash only your modification, not the merge modifications)
git merge --continue
 
git merge v1.11.9-rc.2 -m "Merge vector-im/element-web v1.11.9-rc.2 into element-web"

## Apply your changes and add them
git checkout stash -- .
git add .
git commit -m 'explain your changes here'

# you should reach this kind of history : 
<element commit>
<element commit>
<element commit>
<element commit>
<Merge vector-im/element-web v1.11.9-rc.2 into element-web>
<explain your changes here>

##push the branch 
git push origin upgrade/element-web-v1.11.9-rc.2
# Create a pull request to merge your branch into element-rebase. (Dont squash element commits: we want to preserve the git history)test the review app

# When you PR is approved, you can squash your commits; only your merged commits not the element commits.
# merge in develop

# When PR was merged you should add a tag on the commit to checkout easily this merge in the future if necessary.
git tag tchap-4.0.3_1.11.9-rc.2
```