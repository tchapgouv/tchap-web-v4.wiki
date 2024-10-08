We maintain this fork using matrix-react-sdk as a subtree. The sdk was historically maintain using patches. Now only the matrix-js-sdk is maintain is patches (since there are rarely any modification on this repo).

When we want to upgrade to a newer version of element, we need to also update the subtree. To do that there are multiple solutions.

## The direct update
This solution is the one described in the [wiki page](https://github.com/tchapgouv/tchap-web-v4/wiki/Upgrade-Element-Web). We just pull the existing subtree with 
```
git subtree pull --prefix linked-dependencies/matrix-react-sdk org-35118060@github.com:tchapgouv/matrix-react-sdk-tchap.git develop_tchap
```

and push with 
```
git subtree push --prefix linked-dependencies/matrix-react-sdk org-35118060@github.com:tchapgouv/matrix-react-sdk-tchap.git develop_tchap
```

It is possible to add a new remote so you dont need to pass all the location everytime 
```
git remote add subtree org-35118060@github.com:tchapgouv/matrix-react-sdk-tchap.git
```

The advantages of this method is that it is very simple and easy to do. However, the push command will take a really long time (~25min) to finish since he has to reindex all the history. 
If you want to avoid that, you can try the other method below.

## Using subtree split and a new branch

