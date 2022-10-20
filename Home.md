# Tchap specifics

### Key points
* Theme
  * Faire une demande à l'equipe Android pour les dernières evolutions graphiques (ils ont un Figma)
* Auth
  * Passer par Sydent (IdentityServer) pour obtenir le HomeServer de l'utilisateur, voir ce qui est simplifiable
* Pièces jointe et antivirus
* Tests qui marchent et en CI

### Modifications
[Element Theming](https://github.com/vector-im/element-web/blob/develop/docs/theming.md)
[Element config](https://github.com/vector-im/element-web/blob/develop/docs/config.md)
* Theme et UI
  * Config: brand & branding
  * Config: default_theme
  * FIXME: J'ai pas pu ajouter un thème, 'light' est défini en dur dans le code, ce qui empêche le setting de nouveaux themes normalement
  * Config: embeddedPages ?
  * Config: disable_custom_urls
* Auth
  * Config: default_server_config définition du HS et IS de base
  * 

### Release Process
If we want a new release , let's take the new release of : 4.0.0_1.11.5
where : 
- 4.0.0 is the version for tchap-web-v4
- 1.11.5 is the version for element-web

1.  Change package.json
```
"version": "3.9.9_1.10.3" => "version": "4.0.0_1.11.5"
```
2. Generate the yarn.lock
```
yarn install
``` 
3. Commit your changes with the message "Bump to 4.0.0_1.11.5"
4. Create a new tag from `develop_tchap` and push it to the repo (add the prefix `tchap-`)
```
git tag tchap-4.0.0_1.11.5
git push origin tchap-4.0.0_1.11.5
```

DO NOT CREATE RELEASE BY HAND. The CI should create the release : https://github.com/tchapgouv/tchap-web-v4/releases/tag/tchap-4.0.0_1.11.5 with all assets.

5. For the next steps, go see the wiki in the infra repo.

### Create patch
Create a patch of matrix-react-sdk for a new feature :
```
patch-package --patch-dir patches/myfeature --include path/to/react-sdk/files/modified matrix-react-sdk
```
(the --include arg is so that only your modification is included in your patch. By default, patch-package throws all modifications into the same file, which is harder to keep track.)

This creates the file : `patches/myfeature/matrix-react-sdk+3.53.0.patch` (or whatever version number you are patching)

Then, the postinstall script will apply each patch separately, you don't need to do anything.
It will run: `patch-package --patch-dir patches/myfeature`

Edit : if you are a human, you can view patch files in Vscode with this extension for example :
Diff Viewer
VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=caponetto.vscode-diff-viewer