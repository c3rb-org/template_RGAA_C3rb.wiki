EditorConfig aide les développeurs à définir et maintenir des styles de codage cohérents entre les différents éditeurs et IDE . Le projet se compose de EditorConfig un format de fichier pour définir les styles de codage et une collection de plugins d'éditeur de texte qui permettent aux éditeurs de lire le format de fichier et d'adhérer aux styles définis . EditorConfig fichiers sont facilement lisibles et ils travaillent bien avec les systèmes de contrôle de version .

EditorConfig helps developers define and maintain consistent coding styles between different editors and IDEs. The EditorConfig project consists of a file format for defining coding styles and a collection of text editor plugins that enable editors to read the file format and adhere to defined styles. EditorConfig files are easily readable and they work nicely with version control systems.

**.editorconfig est un fichier de configuration pour vos éditeurs, merci de respecter ces quelques configurations pour le bon maintien de notre projet.**

## Configurer son editeur

Creer un fichier .editorconfig, copier coller ce contenu :
```
# EditorConfig is awesome: http://EditorConfig.org
# top-most EditorConfig file
root = true
# Unix-style newlines with a newline ending every file
[*]
indent_style = tab
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
```

Puis pour votre éditeur, suivre les instructions sur ce site : 
http://EditorConfig.org