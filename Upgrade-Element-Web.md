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

The procedure below describes a merge of element web 1.11.9-rc.2

```yaml
## Add element remote repository if you don’t have it
git remote add element https://github.com/vector-im/element-web.git --no-tags

## Fetch specific tag from element repository
git fetch element tag v1.11.9-rc.2

## Create a new branch from tchap_develop 
git checkout origin/develop_tchap -b upgrade/element-web-v1.11.9-rc.2

## Merge the last element-web release in Tchap-web
git merge v1.11.9-rc.2

--
## resolving conflicts 
# This part is a bit touchy, the idea is to merge in two commits :
# - 1) first merge all files with their conflicts
# - 2) create PRs to resolve all conflicts in files and patches
##

## Add all files to merge commit with their
//todo add git command

## create a PR to solve conflicts 
//todo add fit command upgrade/element-web-v1.11.9-rc.2-conflicts-solved

# resolve conflicts in package.json first and regenerate node_modules
# remove "postinstall" script in package.json to not apply patches
`        "postinstall": "",`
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

# When you PR is approved, ( EDIT: you can squash your commits -> this is not possible, because squashing commits means rewriting history, we do not allow this in tchap web); only your merged commits not the element commits.
# merge in develop

# name merge commit like this
name : Bump to 4.1.5_1.11.17 (element-web upgrade)

# When PR was merged you should add a tag on the commit to checkout easily this merge in the future if necessary.
git tag tchap-4.0.3_1.11.9-rc.2
```

## Testing the new upgrade

Two scopes must be tested in priority
- core features of Tchap
- testing new features, code impacted