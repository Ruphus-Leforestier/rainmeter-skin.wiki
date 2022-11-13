# __1. Installation__

L'utilisation de __*rainru*__, necessite que les applications suivantes fonctionnent en arrière-plan sur votre machine: _Rainmeter_ et _MSIAfterburner_.

### __1.1. Téléchargement du thème__

Le thème __*rainru*__ peut être téléchargé sur mon Github en utilisant [ce lien ](https://github.com/Ruphus-Leforestier/rainmeter-skin).

Ensuite dézippez le fichier téléchargé sur votre PC comme demontré sur les images en-dessous.

<img src="imgs/rainru-01.png">

<br/>

<img src="imgs/rainru-03.png">

Allez dans votre dossier _"Documents"_ et créez un sous-dossier avec le nom _"Rainmeter"_ et copiez le dossier _"Skins"_ du dossier dézippé _"rainmeter-skin-main"_ dans ce nouveau sous-dossier créé comme indiqué dans l'image ci-dessous.

<br>
<img src="imgs/rainru-04.png">

<br>

### __1.2. Téléchargement et installation de Rainmeter__

Vous pouvez télécharger Rainmeter ici [ici](https://www.rainmeter.net/) et l'installer sur votre PC en laissant les options par défaut sélectionnées comme indiqué dans les images ci-dessous.

<br>
<img src="imgs/rainmeter-install-01.png">

<br>
<img src="imgs/rainmeter-install-02.png">

<br>
<img src="imgs/rainmeter-install-03.png">

Si après avoir terminé le processus d'installation de Rainmeter, aucun widget n'apparaît sur votre bureau, ne soyez pas confus. Vérifiez simplement la __*barre de notification*__ pour voir si l'icône Rainmeter s'y trouve (voir l'image ci-dessous).

<br>
<img src="imgs/rainmeter-install-05.png">

<br>

### __1.3. Téléchargement et installation MSIAfterburner__

<br>

La dernière version de MSIAfterburner peut être téléchargée [ici](https://www.msi.com/Landing/afterburner/graphics-cards) et installée sur votre PC. Lors de l'installation de MSIAfterburner, veillez à décocher l'option d'installation __*"RivaTuner Statistics Server"*__, car cette fonction n'est pas nécessaire pour utiliser rainru (voir image ci-dessus).

<br>
<img src="imgs/msiafterburner-09.png">

<br>

~~~
NOTE: Comme le montre l'image ci-dessous, _MSIAfterburner_ propose différentes interfaces que vous pouvez choisir dans ses paramètres après l'avoir installé. La dernière de gauche à droite est celle utilisée dans ce tutoriel. Ainsi, votre interface par défaut après l'installation sera différente de celle du tutoriel, ne soyez pas confus.
~~~
<br>
<img src="imgs/msiafterburner-01.png">

<br>

#### __1.3.1. Configuration de MSIAfterburner__

Comme avec Rainmeter, le thème __*rainru*__ nécessite que _MSIAfterburner_ soit lancé automatiquement après le démarrage du système d'exploitation.

Veuillez activer ce paramètre en localisant l'icône d'engrenage sur l'interface de _MSIAfterburner_ et cliquez dessus.

<br>
<img src="imgs/msiafterburner-02.png">

<br>

La fenêtre suivante s'affichera.

<br>
<img src="imgs/msiafterburner-03.png">

<br>

Dans la section _"Propriétés générales"_ de l'onglet _"Général"_, cochez les options _"Démarrer avec Windows"_ et _"Démarrer en mode réduit"_. Cela permettra de démarrer automatiquement _MSIAfterburner_ avec Windows et de le garder caché dans la zone de notification de Windows (voir image ci-dessous).


<br>
<img src="imgs/msiafterburner-08.png">

<br>


#### __1.3.2. Téléchargement du fichier DLL (plugin) de MSIAfterburner pour Rainmeter__

Si vous chargez actuellement les widgets, certains d'entre eux qui nécessitent MSIAfterburner afficheront __*0*__ comme valeur. 


<br>
<img src="imgs/other-pc-01-widget-without-plugin-00.jpg">

<br>

Pour cette raison, le plugin pour MSIAfterburner est nécessaire. Ce fichier peut être téléchargé [ici](https://forums.guru3d.com/threads/rainmeter-plugin-for-msi-afterburner.319558/).


<br>
<img src="imgs/msiafterburner-plugin-01.png">

<br>

Pour savoir quel fichier choisir, placez le curseur de votre souris sur le _bouton de démarrage de Windows_ et cliquez dessus avec le bouton droit.

<br>
<img src="imgs/msiafterburner-plugin-02.png">

<br>

Choisissez ensuite _"Système"_ dans le menu qui apparaît. Cela ouvrira la fenêtre d'information ci-dessous.

<br>
<img src="imgs/msiafterburner-plugin-03.png">

<br>

Si vous voyez le chiffre 64 sur la ligne du type de votre système d'exploitation, alors téléchargez le fichier _"MSIAfterburner.dll"_ avec la version 64 bits. Et l'autre version au cas où vous verriez un autre chiffre.

Copiez ou déplacez le fichier _"MSIAfterburner.dll"_ téléchargé dans le dossier des plugins de Rainmeter (__*C:\Program Files\Rainmeter\Plugins*__) comme indiqué dans l'image ci-dessous.


<br>
<img src="imgs/msiafterburner-plugin-04.png">

<br>

Une boîte de dialogue apparaîtra lors de la copie du fichier vers ce chemin, vous demandant de confirmer votre choix, __*confirmez-la*__ pour terminer le processus.