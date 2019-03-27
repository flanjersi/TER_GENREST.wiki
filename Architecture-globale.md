<p>Pour bien découper les responsabilités, nous avons opter pour une architecture en 3-tiers qui est composé de: </p>
<ul>
<li>Une couche présentation : fournit l’interface utilisateur (IHM) avec <a href="https://github.com/flanjersi/TER_GENREST_FRONT_END"> une application web en Angular.</a></li>
<li>Une couche traitement : c’est la logique applicative. Elle correspond à la mise en œuvre de l’ensemble des règles métiers et est développé en JavaEE.</li>
<li>Une couche donnée : qui correspond à l’ensemble des données à persister et leur accès. Nous avons utilisé JPA/Hibernate pour accéder aux données et HSQLDB, qui est une base de données relationnelle embarquée, pour les stocker.</li>
</ul>
<p>
![](https://github.com/flanjersi/TER_GENREST/blob/master/wiki/Modules.png?raw=true)
</p>