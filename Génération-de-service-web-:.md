<p>C’est le module le plus important de l’application puisqu’il est chargé de générer le code des service web RESTful à partir des spécifications exprimées. Comme illustré dans le diagramme de classe, les spécifications de l’API REST sont symbolisées au sein d’une entité projet. Aussi, quelques soit le langage de programmation, un service web REST est composé des mêmes éléments. On a :</p>
<ul>
<li>Une méthode http : GET pour récupérer, PUT pour créer ou modifier, DELETE pour supprimer etc…</li>
<li>Une URL : qui pointe vers l’emplacement des données en respectant une certaine architecture</li>
<li>Les données à renvoyer</li>
</ul>
<p>D’une part on s’appuie sur le modèle de données découlant des entités décrit dans le diagramme de classe, pour mettre en place l’architecture du code du service web REST. Par exemple, pour accéder aux données du capteur 4 situé dans le couloir numéro 1, du troisième étage du bâtiment numéro 1, le programme génère l’URL :</p>
	&nbsp; <p><strong>GET</strong>  	/buildings/1/floors/3/corridors/1/sensors/4</p>
<p>En effet, comme vous le constatez, la structure de l’URL est très fidèle à notre modèle de données et reprend les différentes classes ainsi que les relations entre ces derniers. 
D’autres part, on a utilisé Freemarker. C’est un moteur de template open source proposée par la fondation apache. Ce dernier permet de générer un fichier à partir d’un template, et d’un modèle.</p>
*************************************** <strong> Fonctionnement de Freemarker photo </strong> ****************************



