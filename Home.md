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