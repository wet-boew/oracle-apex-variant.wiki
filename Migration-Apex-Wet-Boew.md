## Aperçu
Ce document explique comment utiliser le thème APEX- WETBOEW qui a été conçu pour se conformer aux normes gouvernementales du Canada.
Pour faciliter l’adoption du thème, nous avons créé une application vide (master), sans fonctionnalités. Voir l’annexe 1 pour la liste complète des fonctionnalités de cette application. 
Toutes les applications subséquentes auront leur visuel basé sur cette application vide.

## Scénarios de mise en place
### Subscriptions
APEX dispose d’un mécanisme de “subscription”, qui permet à de multiples applications de s’abonner au thème d’une application “master”. 
Une application qui est abonnée au “master” sera mise à jour automatiquement lorsque des changements seront fait à celui-ci.
Que ce soit pour une nouvelle application (1) ou une application existante (2), il est impératif de garder le mécanisme de “subscription” en place afin d’assurer les mises à jours futures du thème.
Toute modification du thème doit être faite dans le “master” seulement.

### I.	Nouvelle application
Dans le scénario du développement d’une nouvelle application, il est préférable de tout simplement copier l’application “master” du thème: Application ID 998 - Master - Boew.
Cette méthode est la plus rapide pour démarrer du développement et nous bénéficions de toutes les fonctionnalités du thème en quelques minutes.

### II.	Application existante
Ce scénario est considérablement plus long que la création d’une nouvelle application, car nous devons importer ou copier tous les composants du master dans l’application existante.
Voici les étapes:

1.	Éditer l’application existante en question    

2.	Copier l’application ou prendre un backup (optionnel)

3.	Aller dans Shared Components - Themes :

   *      Cliquer sur Create
   *      Choisir As a copy from another application
   *      Choisir Application 156 WET-BOEW Theme Master
   *      Copy from Theme 4023. WET-BOEW
   *      Copy to this Theme ID 4023 (même ID que le master)
   *      Subscribe Theme Yes
   *      Cliquer sur Next
   *      Cliquer sur Copy Theme

4.	De retour dans Shared Components - Themes, cliquer sur Switch Theme
 	Current Active Theme Choisir le thème courant (le seul):
    *	to Theme 4023 WET
    *	Reset Grid Keep current region and item grid settings
    *	Match Template Switch Classes Yes
    *	Cliquer sur Next
    *	Associer les template logiques ensemble. Exemples:

         * WET - No Label → Item - No Label
         * WET - Required → Item - Required
         * WET - Text only → Region - Empty
         *	…
   *	Cliquer sur Next
   *	Cliquer sur Switch Theme

5.	Aller dans Shared Components - Lists
        Cliquer sur Create :

   *	As a copy of an Existing List
   *	List in another application
   *	Copy From Application 998 Master - Boew
   *	Copy List Navigation Bar
   *	New List Name Navigation Bar
   *	Cliquer sur Copy
   *	Refaire la même chose pour le nouveau Navigation Menu

6.	Aller dans Shared Components User Interface Attributes
        Changer l’attribut Logo pour le titre de l’application

7.	Aller dans Shared Components User Interface Attributes Details
 	Navigation Menu List - Choisir l’autre que nous avons créé (copié) :

   *	Position Top
   *	List template List - Navigation Menu
   *	Navigation Bar implementation List
   *	Navigation Bar List Navigation Bar
   *	List Template Navigation Bar
   *	Cliquer sur Apply Changes

8.	Supprimer l’ancien thème (optionnel)

9.	Aller dans Edit Application Definitions, ajouter les 3 chaines de substitution :

   *   	WET_BOEW_PATH → /i/wet-boew/
   *    THEME_PATH → /i/theme-gcwu-fegc/
   *    APP_DATE_MODIFIED → Date du jour
   *    APP_AJAX_MENU_FR → emplacement du menu FR
   *    APP_AJAX_MENU_EN → emplacement du menu EN

10.	Aller dans Edit Security Attributes
 	Section Database Session, Initialization PL/SQL Code:

              *  pkg_poc_boew.p_init_lang;

11.	Éditer n’importe quelle page
 	Cliquer sur le +, Page as Copy
   *	Copy From Application 156 WET-BOEW Theme Master
   *	Copy From Page 0 Global Page
   *	Copy To New Page N’importe quel page ID (elle sera temporaire)
   *	Cliquer sur Next
   *	Do not associate this page with a navigation menu entry
   *  	Next
   *	Copier toutes les listes (6)
   *	Next
   *	Finish

12.	Copier les 6 régions de la nouvelle page vers la page 0
 	Clique droit sur les régions
   *    Copy to other page
   *	To Page 0
   *	Next
   *	Copy

13.	Supprimer la nouvelle page temporaire, elle n’est plus nécessaire puisqu’on a tout copié vers la page 0

14.	Ajouter les 6 Text Messages (3 french, 3 english) en les copiants de l’application 156 (Shared Components -           Text Messages)


## Objets de base de données
Pour assurer le dynamisme des menu ainsi que la traduction, ces objets ont été créés dans le schéma POC:
   *	Sequence poc_s_boew_menu
   *	Table poc_boew_menu
   *	Trigger poc_boew_menu_biu_trg
   *	Package pkg_poc_boew
Note: Il faut s’assurer que la table poc_boew_menu et le package pkg_poc_boew sont bien “granted” au parsing schema des applications qui utilisent le thème.

## Amélioration du thème
La version actuelle du thème master n’implémente pas la totalité du WET-BOEW. Il est donc possible qu’une application future nécessite un composant du WET-BOEW qui n’est pas actuellement couvert par le master.
Ce document couvre les différentes façon de modifier ou d’améliorer le thème master.
Templates
Dans APEX, les templates sont là où on place le code HTML. Le CSS s’occupe de mettre du style sur la page, mais rien ne s'affiche dans la structure de base en HTML.
Il existe 7 type de templates et nous avons implémenté 36 templates suivant la WET-BOEW:
   *	Breadcrumb
   *	Button
   *	Item (Blockquote, no label, optional, required)
   *	List (dynamic footer regions, ordered, unordered, navigation bar, navigation menu, secondary menu, etc.)
   *	Page (modal, standard, secondary menu)
   *	Region (alert, collapsible, empty, navigation, section, tabs)
   *	Reports (collapsible, standard)
Par exemple, si nous voulons créer un nouveau type de rapport (comme DataTable), nous avons qu’à créer un nouveau template de type rapport et remplir les champs HTML correspondant, selon le code que fournit WET-BOEW.

## Template Options
Souvent, on retrouve plusieurs templates pratiquements identiques, qu’avec une seule classe HTML qui différencie un et l’autre.
Les template options servent à alterner des classes HTML à l’intérieur d’un même template, réduisant ainsi la complexité du code du thème.
Par exemple, dans le template “Region - Alert”, nous avons créé un template option group nommé “Alert Style”. Dans ce groupe, nous avons ajouté 4 templates options (danger, info, success, warning). Ces quatre templates options sont associés à une classe HTML (alert-danger, alert-info, alert-success, alert-warning). Le choix que le développeur fait dans le Page Designer influence le rendement du template, en ajoutant une des quatre classes à la structure HTML.

### Template Options Groups
Certain templates options doivent être groupés, comme l’exemple ci dessus. Ce template option s’affichera sous forme de select list dans le Page Designer. 
D’autres n’ont pas besoin d’être groupés, comme un template option “Hide Title”, qui s'affiche sous forme de checkbox dans le page designer.
Pour créer des groupes, il faut aller dans Shared Components - Theme Details - Edit Template Option Groups. Plus tard, on pourra associer les template options aux groupes.

### Template Options Globaux
Avant de créer un template option, il faut se demander si cette fonctionnalité peut s’appliquer à un seul template ou tous les templates. Si le template option se doit d’être global, on doit le créer dans les Shared Components - Theme Details.
Par exemple, le template option global “Title Size” avec les choix (Hidden, H1, H2) pourrait s’appliquer à tous les templates de région.

### Template Options Privés
Si un template option n’a pas besoin d’être global, nous allons le créer dans les templates directement. Dans chaque page d’édition de template, il y a une section pour ajouter des template options.
Lorsqu’on choisit un template option dans le Page Designer, la valeur de la classe du template option sera substitué par la chaîne de substitution #CSS_CLASSES# du template correspondant.

## Fichiers statiques
La meilleure manière de gérer du code CSS et JavaScript dans APEX est par des fichiers statiques qui sont référencés par l’application.
On peut “uploader” les fichiers statiques dans les Shared Components - Application Static Files. Ces fichiers seront alors attachés à l’application et feront également parti du fichier d’export, ce qui les rend d’autant plus portatifs.
On peut référencer les fichiers statiques à différents endroits, et chaque endroit possède une sa propre utilité. Les template de page font références aux chaînes de substitution suivantes:
   *	#APEX_CSS# Ceci représente le CSS de base d’APEX. Il n’est pas possible de le modifier.
   *	#THEME_CSS# Représente le CSS du thème courant. On peut y ajouter du code dans les Shared Components - Theme Details
   *	#THEME_STYLE_CSS# Représente le CSS du theme style courant. On peut y ajouter du code dans les Shared Components - Theme Details - Styles
   *	#TEMPLATE_CSS# Représente le CSS du template de page courant. Chaque template peut comporter du CSS propre à lui.
   *	#APPLICATION_CSS# Représente le CSS de l’application. On peut y ajouter du code dans les Shared Components - User Interface Attributes
   *	#PAGE_CSS# Représente le CSS de la page courante. On peut y ajouter du code dans les propriétés de page, dans le Page Designer.
   *	#APEX_JAVASCRIPT# Ceci représente le JavaScript de base d’APEX. Il n’est pas possible de le modifier.
   *	#THEME_JAVASCRIPT# Représente le JavaScript du thème courant. On peut y ajouter du code dans les Shared Components - Theme Details
   *	#TEMPLATE_JAVASCRIPT# Représente le JavaScript du template de page courant. Chaque template peut comporter du JavaScript propre à lui.
   *	#APPLICATION_JAVASCRIPT# Représente le JavaScript de l’application. On peut y ajouter du code dans les Shared Components - User Interface Attributes
   *	#PAGE_JAVASCRIPT# Représente le JavaScript de la page courante. On peut y ajouter du code dans les propriétés de page, dans le Page Designer.
Il est important de choisir le bon endroit pour placer du CSS ou du JavaScript. Dans tous les cas, il faut éviter de placer du code directement dans les régions, les items, etc. afin de préserver une bonne maintenabilité. 

## Annexe 1
L’application Master - Boew (App ID 998) comporte les composants suivants:
   *	CSS et JavaScript WET-BOEW
   *	Templates WET-BOEW
       *   Breadcrumb
       *   Items
            *	Blockquote
            *	Hidden
            *	Optional
            * Required
       *   Page
 	    *   Modal
	    *   Standard
	    *   Secondary Menu
       *   Region
	   *   Alert
	   *   Collapsible
           *   Empty
	   *   Section (H1 to H6)
	   *   Tabs
       *   Reports
           *   Collapsible
           *   Standard
   *	Application Substitution Strings
       *   WET_BOEW_PATH
       *   THEME_PATH
       *   APP_DATE_MODIFIED
   *	Security
       *   Initialisation de la langue par défaut
   *	Page 0
       *   Breadcrumb universel
       *   Footer dynamique
       *   Gestion du changement de langue (dynamic action)
   *	Page 1 (vide)
   *	Listes
       *   Navigation Bar (top right)
       *   Navigation Menu (main menu)
       *   Dynamic footers (About, contact us, news, stay connected)







