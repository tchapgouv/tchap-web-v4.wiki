## To launch tchap-web-v4 the first time

1. ./scripts/tchap/install-yarn-linked-repositories.sh (if will remove linked repository and reinstall them. yarn install is enough if you already have those repo locally)

2. EDIT not needed anymore : yarn patch-make > which is equivalent to ./tchap-web-v4/scripts/install-yarn-linked-repositories.sh (to link the patches)

3. Create at the root of the repo a config.json file in which you add the content of config.dev.json.

4. yarn start

## To create a patch or a customization

To modify the Element code, you can either choose to change an entire file, and if you do so, you will be doing a customisation, ou just part of a file, and that is a patch. Under is an explanation on how to use both.

### A patch

In order to generate a patch:
1. Edit the desired file in /yarn-linked-dependencies
2. In file patches.json add the name of the patch, with a key name for it, like this:
  "simplify-exchange-key-message": {
    "package": "matrix-react-sdk",
    "files": [
      "src/components/views/dialogs/IncomingSasDialog.tsx",
      // ... > there can be more than one file here
    ]
  },
 
3. Launch the command yarn patch-make

#### NB: to delete a patch
1. Remove the patch path in patches/patches.json
2. Verify the diff in the patch file, ex. à patches/rename-exported-keys/matrix-react-sdk+3.58.0-rc.2.patch, to check that there is no regression or useless remaining code.
3. Delete the patch folder (its name = the patch key) in /patches

### A customisation
1. Create a new file (if possible with the same name and path as the original file in /yarn-linked-dependencies, except this time it will be located in /src)
2. In customisations.json, add the new path for the original path, so that it is read instead of the original file.
Ex:
{
  "src/components/views/dialogs/LogoutDialog.tsx": "src/components/views/dialogs/TchapLogoutDialog.tsx",
  // ...
}

## Objectives for the repo
1. We need to be able to update the forked libs (matrix react et matrix js + element web) and know what was modified and what might have been broken.
2. We must remain independant and safe from too much maintenance.
3. Write the least possible patches.