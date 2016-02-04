## Le rôle des liens d'évitement 
> Ces liens sont connus notamment pour permettre l'accès direct à différentes portions du document, pour les navigateurs vocaux, afin d'éviter (c'est le cas de le dire) de "lire" linéairement tout un contenu qui ne serait pas pertinent, selon ce que l'on cherche, en début de document.  
_source: Alsacréations_

## En image
Dans notre cas, ces liens d'évitement (Aller à la recherche, aller au contenu, etc.) ne sont disponibles et visibles qu'à l'utilisation de la touche tab en top du site.
![liens d'évitement](http://i.imgur.com/hJjrmDP.gif)

## La configuration des liens d'évitement dans le template RGAA_C3rb
Par défaut le template propose 3 liens d'évitement:
* Un vers le contenu
* un vers la recherche 
* un vers le menu principal.

Ces liens doivent être configurés dans l'administration du template et attachés à l'ID des modules correspondants.
Par exemple si mon module de recherche a pour ID 320, la zone de saisie du lien d'évitement doit être renseignée avec 320 (template > c3rb_rgaa > Paramètres > liens d'évitement : saisir l'ID du module de recherche)  
![configurer les liens d'évitement](http://i.imgur.com/f7WzV8t.gif)
