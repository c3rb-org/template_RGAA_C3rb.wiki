**Pour surcharger une view blog dans le dossier html/category :**

1. Copier coller la view : template/html/category/blog.php
2. Modifier le nom du fichier copier en (par exemple) : html/category/blogspecial.php
3. Modifier ce nouveau fichier blogspecial.php comme suit (cela résout des erreurs d'affichage des nouvelles view créée et sélectionnées)  :   

> Ajouter apres le JHtml::_('behavior.caption'); (~L14)   
> `//Add for override blog view`  
> `$params		= $this->params;`  
> `$numLeading	= $params->def('num_leading_articles', 1);`  
> `$numIntro	= $params->def('num_intro_articles', 4);`  
> `$numLinks	= $params->def('num_links', 4);`  
> `foreach ($this->items as $i => $item)`  
> `{`  
> 	`if ($i < $numLeading)`  
> 	`{`  
> 		`$this->lead_items[] = $item;`  
> 	`}`  
> 	`elseif ($i >= $numLeading && $i < $numLeading + $numIntro)`  
> 	`{`  
> 		`$this->intro_items[] = $item;`  
> 	`}`  
> 	`elseif ($i < $numLeading + $numIntro + $numLinks)`  
> 	`{`  
> 		`$this->link_items[] = $item;`  
> 	`}`  
> 	`else`  
> 	`{`  
> 		`continue;`  
> 	`}`  
> `}`  
> `$this->columns = max(1, $params->def('num_columns', 1));`  
> `$order = $params->def('multi_column_order', 1);`  
> `if ($order == 0 && $this->columns > 1)`  
> `{`  
> 	`// Call order down helper`  
> 	`$this->intro_items = ContentHelperQuery::orderDownColumns($this->intro_items, $this->columns);`  
> `}`  
> `//End Add for override blog view`  

Une fois modifié, la view est prete a être utilisé dans la configuration backend de joomla avec toutes les option fonctionnelle.