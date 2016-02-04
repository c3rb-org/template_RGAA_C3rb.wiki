> Disponible dans l'onglet paramètres du template c3rb_rgaa 

# GESTION DES TITRES
## Titre du site comme titre principal (H1)
Choix : Non / Oui (Non par défaut).

Affiche uniquement le titre du site joomla dans un H1, par défaut ce titre propose le titre de la page en plus du titre du site.

## Afficher le titre du site
Choix : Non / Oui (Non par défaut)

Par défault, le titre du site n'est pas visible à l'écran, cette option permet de l'afficher.

## Forcer la gestion des titres des modules par le template
Choix : Non / Oui (Oui par défaut)

Affiche un découpage HTML5 et plus du site visible en front-end

Le template réécrit les niveaux de titre des modules à des fins d'accessibilité. Vous pouvez repasser sur un système standard joomla en choisissant Non. voir : [Les niveaux de titre](https://github.com/c3rb-org/template_RGAA_C3rb/wiki/Les-niveaux-de-titre)

## Sémantique des balises de titres

### H1
La balise H1 du template_RGAA_C3rb correspond au titre de la page active.

* Option 1 - il est possible de configurer le titre des pages, cela afin d'y ajouter le titre du site. Dans l'administration (Système > Configuration > Site > Paramètre SEO > Nom du site dans les titres)  
`Résultat :`  
`<h1> titre page </h1>`  
`Ou <h1> titre page + titre site </h1> `  
`Ou <h1> titre site + titre page </h1> `

* Option 2 - il est possible de configurer le titre des pages pour voir afficher uniquement le titre du site. Dans l'administration du template (Extension > Gestion des templates >  C3rb_rgaa > paramètres > Contenu du titre H1)  
`Résultat : `  
`<h1> titre site </h1> `

-
> Par defaut le titre H1 n'est visible que par les lecteurs d'écrans. A partir des paramètres du template, vous pouvez choisir d'afficher le titre sur vos pages (Extension > Gestion des templates >  C3rb_rgaa > paramètres >  Afficher le titre du site)

### H2
La balise H2 du template_RGAA_C3rb correspond aux titres des modules et à l'en-tête de page.
* **Modules** : Par defaut le template inscrit des H2 pour les titres des modules, cela afin de s'inscrire dans un outline logique. il est possible de désactiver cette option pour laisser joomla géré les titres dans )Extension > Gestion des templates >  C3rb_rgaa > paramètres >  titre des modules) 
* **Page blog** : l'en-tête de page est un H2, les titres d'articles de la catégorie sont des H3.  
 Si l’en-tête est masqué, celui-ci reste dans le code mais n'est visible que pour les lecteurs d'écran.  
 Si les titres des articles du blog sont masqués, ceux-ci restent dans le code mais ne sont visibles que pour les lecteurs d'écran.

* **Page article** : l'en-tête de page est un H2 (correspond au titre du lien de menu ), le titre de l'article est un H3.  
 Si l’en-tête est masqué, celui-ci disparaît du code pour laisser place au titre de l'article (en H2).  
 Si le titre est masqué, celui-ci reste dans le code mais n'est visible que pour les lecteurs d'écran (en H2).

* **Page composant (joomla!3)** : l'en-tête de page doit être un H2.
> Un système de gestion du H2 est mis en place pour le premier titre de chaque composant natif joomla!3.  
Dans le cas ou l'en-tête est masqué : Si la page consultée propose plusieurs sous-titres après l’en-tête (ex page blog d'article) alors le H2 de l’en-tête est en class="sr-only" les autres titre en H3. A l'inverse si la page consultée ne propose qu'un titre supplémentaire alors celui-ci prends la place du H2 (équivalent au système Page blog, Page article décrit ci dessus).
* **Page composant externe** : l'en-tête de page doit être un H2.

### H3
La balise H3 du template_RGAA_C3rb correspond aux titres des articles