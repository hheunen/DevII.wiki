# Synthèse sur la gestion de projet informatique 


`Afin de réaliser un projet informatique il peut être nécessaire d’établir une manière structurée de travailler. Pour répondre à ce besoin, des modèles de cycle de vie de projet ont été instaurés et ont évolué au fil du temps. Cette synthèse aborde trois de ces modèles. Avant d'aborder ces différents modèles, il est important d'étayer les étapes (habituelles) du cycle de développement.

## Cycle du développement 

1. Exigences : Etape qui identifie les besoins du client
2. Analyse : C'est la mise en écrit d'un cahier des charges, une sorte de contrat de ce qui est attendu et va être fait. C'est un document permettant de définir les spécifications du projet
3. Conception : C'est la mise en place de l'architecture des spécifictés techniques du projet (schémas/diagramme, ULM p.e)
4. Développement : Phase de programmation 
5. Test : Etape où l'on effectue une série de test pour vérifier que le produit fonctionne correctement
6. Déploiement : Moment où l'on déploie le projet dans l'environnement de production pour les utilisateurs finaux
Et parfois
7. Amélioration : Amélioration possible du logiciel et donc une nouvelle itération du cycle

Il y a d'autres étapes qui sont plus liés à la gestion du service/produit livré :
 
* Surveillance/Evaluation : Surveiller le logiciel afin de détecter des améliorations/bugs possibles 
* La maintenance : Corriger les problèmes rencontrées par les utilisateurs du logiciel, améliorer les performance ou la sécurité

* Décommissionnement : A la Fin du logiciel, il faut savoir pouvoir transférer les données et fermer le système




## Modèle en Cascade

En premier lieu, dans les années 1970, le modèle en Cascade a été introduit. Ce modèle est simple, il est basé sur une organisation sous forme de phases linéaires et séquentielles. C’est-à-dire que les différentes étapes  du projet s’enchainent les unes après les autres. Chaque étapes ne débutant que lorsque la précédente est terminée. Dans ce système, il n’y a très peu de retour en arrière, ce qui peut rendre le projet moins flexible aux changements. Chaque phase est effectué par une équipe précise.

<img src="https://upload.wikimedia.org/wikipedia/commons/2/23/Mod%C3%A8le_en_cascade_g%C3%A9n%C3%A9rique.png" alt="Modèle en cascade" width="500">

 Une des critiques de ce modèle est que, par son avancement séquentiel, chaque phase est développée par différents corps de métier, souvent sans une vision complète de l'ensemble du projet. Les personnes en charge des premières phases, telles que la définition des exigences, l'analyse et la conception, peuvent ne pas avoir une compréhension approfondie des possibilités techniques ou des contraintes des phases suivantes. Cela peut entraîner des problématiques futures, telles qu'une incompréhension entre les exigences et leur faisabilité, ou encore une sous-évaluation des coûts en termes de budget et de temps. Ce manque d'information entre les différentes équipes peut amener à ralentir considérablement la réalisation d'un projet, ou en diminuer sa qualité.

De ces faits, il y a eu par la suite plusieurs versions revisitées du modèle en Cascade. 

### Modèle en Cascade revisité

Dans ce modèle ci, on effectue une vérification après chaque phase. Afin de pouvoir être sur que la phase précédente est convenablement réalisée, si ce n'est pas le cas, un retour en arrière est effectué pour apporter les ajustements nécessaires. 


<img src="https://upload.wikimedia.org/wikipedia/commons/e/e3/Mod%C3%A8le_en_cascade_g%C3%A9n%C3%A9rique_avec_livrables.png" alt="Modèle en cascade avec livrables" width="500">


## Le cycle en V

Le cycle en V, crée dans les années 80, ressemble au modèle en Cascade si ce n'est qu'à la fin du processus de réalisation du projet, on effectue une série de test/validation reprenant les étapes une par une dans le sens inverse. Généralement chaque étape est effectué par une équipe différente, que ce soit dans la réalisation que dans la validation.

Le cycle en V se distingue par un modèle ayant deux flux. Un flux descendant représentant les différentes étapes liées à la conception et à la réalisation du projet. Chaque étape de ce flux descendant est ensuite associée à une phase correspondante dans le flux ascendant, qui est dédié à la validation et aux tests. Si un de ces test ou validations échoue, il devient nécessaire de revenir à l'étape correspondante dans le flux descendant et corriger le(s) problème(s). 
Le modèle en V est en quelque sorte une version améliorée du modèle en cascade, mais conserve ses principaux défauts. Le système est toujours linéaire et séparé en divers équipes. Ce qui amène aux mêmes problématiques détaillé précédemment. Bien qu'ayant une meilleure vérification globale du projet.


<img src="https://upload.wikimedia.org/wikipedia/commons/a/a9/Cycle_V_temps_details.JPG" alt="Modèle en cascade avec livrables" width="500">

## Le cycle en spirale

Le modèle en spirale, apparu dans la fin des années 80, répond à la problématique des deux précédents modèles. Le cycle en spirale est une succession d'itération de cycle de projet. C'est-à-dire qu'il y a plusieurs versions du projet qui, au fur et a mesure, ressemble de plus en plus au produit final.
De plus, toutes les équipes sont invités à participer a chaque étape d'un cycle, d'évaluer ensemble les problématiques et les besoins. 
Ce qui permet une meilleure vision globale du projet pour chaque personne et donc une meilleure analyse de ce qu'il faut produire.  

Il y a quatre phase dans un cycle en spirale :
 
1. détermination des objectifs, des alternatives et des contraintes ;
2. analyse des risques, évaluation des alternatives ;
3. développement et vérification de la solution retenue ;
4. revue des résultats et vérification du cycle suivant.

Les grandes différences entre le cycle en spirale et les deux autres modèles réside dans une gestion du projet plus globale en terme de personnel, chaque équipe discute activement avec les autres. Et une approche plus cyclique de la mise en œuvre du projet, en procédant par plusieurs itérations de petit cycle. Cette manière de procéder permet au projet d'être plus adaptable aux différents besoins du client (par exemple s'il veut modifier des fonctionnalités de son application) et de lui fournir des prototypes à de périodes régulières. De plus a chaque cycle, une analyse peut-être effectué sur l'avancement du projet, et donc un recadrage peut être effectué s'il le faut.



<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/69/Spirale_%28Boehm%2C_1988%29.svg/500px-Spirale_%28Boehm%2C_1988%29.svg.png" width="400">





















## Bibliographie :

-	« Citer ses sources », université de Neuchâtel, https://www.unine.ch/files/live/sites/histoire/files/shared/histoire/consignes%20etudiants/CiterSesSources2.pdf  (consulté le 7 août)
	
-	V. Van Den Schrieck,”Notions de projet informatique” ,moodle ephec,  https://moodle.ephec.be/pluginfile.php/608344/mod_resource/content/0/1_notion_projet.pdf (consulté le 7 août)
	
-	V. Van Den Schrieck, “Référebces théoriques – DevOps”, moodle ephec, https://moodle.ephec.be/mod/page/view.php?id=436419  (consulté le 7 août)

-	V. Van Den Scrieck, ”Références théoriques - Pratiques Agile”, moodle ephec, https://moodle.ephec.be/mod/page/view.php?id=436422 (consulté le 7 août)

-	J. Pacquet, 12 septembre 2018, « Manifeste agile – Valeurs agiles », Myagilepartner,   https://blog.myagilepartner.fr/index.php/2018/09/12/manifeste-agile/ (consulté le 7 août)

-	20 juin 2024,"Spiral model", Wikipedia, https://en.wikipedia.org/wiki/Spiral_model  (consulté le 10 août)

-       12 juillet 2024,"Cycle en V", Wikipedia, https://fr.wikipedia.org/wiki/Cycle_en_V  (consulté le 10 août)

-       20 avril 2024,"Modèle en cascade", Wikipedia, https://fr.wikipedia.org/wiki/Mod%C3%A8le_en_cascade  (consulté le 10 août)

-       6 août 2024,"Gestion de projet", Wikipedia, https://fr.wikipedia.org/wiki/Gestion_de_projet  (consulté le 10 août)




Henri Heunen,16 août




