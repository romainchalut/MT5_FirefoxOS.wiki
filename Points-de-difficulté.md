Cette page se veut être un petit guide des difficultés courantes rencontrées lors d'un portage d'une webapp d'un navigateur desktop à Firefox OS.

Nos différents tests réalisés sont présents dans le dossier [Unit_Test](https://github.com/romainchalut/MT5/tree/master/Unit_Test) à la racine du projet.
### Device non reconnu sur Windows

* Le Geeksphone Keon n'est pas reconnu par défaut sur Windows. Il faut installer les drivers sur le [site officiel](http://downloads.geeksphone.com/).

### Performances

* Sur un navigateur desktop, le traitement de certaines musiques multipistes peuvent utiliser jusqu'à 2Go de RAM. Sur téléphone, il faut donc se limiter à des musiques courtes et/ou avec peu de pistes.

### Problèmes liés à Javascript

* Des erreurs CSP (Content Security Policy) sont levées par défaut. La solution est de supprimer tous les listeners d'évènements "inline", c'est à dire les onclick, onLoad, onInput dans le HTML.

### Problèmes liés à AJAX

Des erreurs de cross-domain sont levées, il faut ajouter : 
* **Côté client** : `{mozSystem: true}` dans le constructeur des XMLHttpRequest
* **Côté serveur** : `'Access-Control-Allow-Origin': '*', 'Access-Control-Allow-Methods': 'POST, GET, OPTIONS, DELETE, PUT'` dans le header des réponses.
* **Dans le manifest** : `"systemXHR" : {}` dans les permissions

### Problèmes liés au Device Storage

* Le DeviceStorage est bloqué pour les applications web classiques, il faut les passer en "privilégiées" en ajoutant `"type": "privileged"` dans le manifest.
* De même, pour accéder en écriture au DeviceStorage, il faut ajouter dans les permissions `"device-storage:sdcard":  { "access": "readwrite" }`
* L'objectif était de lire les dossiers d'un DeviceStorage. Or, pour explorer un DeviceStorage (typiquement carte SD), il n'existe qu'une méthode, enumerate(), qui fait un parcours récursif du DeviceStorage en ne retournant que les fichiers, et pas les dossiers. Il faudrait donc parser le chemin de chaque fichier pour en déduire les dossiers, ce qui pourrait devenir très coûteux si la carte SD contient beaucoup de fichiers. Le problème a été contourné en s'abstrayant du DeviceStorage avec un <input type="file"> sur la page d'initialisation.
* Pour stocker un fichier son (donc des données binaires), on utilise l'objet DeviceStorage, qui prend en paramètre un Blob. Mais l'objet qui génère ces données, AudioBuffer, représente ces données en ArrayBuffer. La solution est de créer un Blob à partir des ArrayBuffer.
* Pour la vérification du fonctionnement du deviceStorage : Positionnement de la mémoire interne de l’émulateur  sur Windows  %APPDATA%Mozilla\Firefox\Profiles\2rikgtt6.dev-edition-default\extensions\fxos_2_2_simulator@mozilla.org\profile\fake-sdcard

### Problèmes liés à l'interface

* Aucun kit de widgets standards n'existe pour l'OS. C'est à dire que lorsqu'on veut utiliser des boutons identiques au reste de l'OS par exemple, on a des [guidelines](https://www.mozilla.org/en-US/styleguide/products/firefox-os/buttons) pour les reproduire, avec un .psd fourni, mais aucun code CSS ou classe HTML réutilisable. Il existe bien le site [Building Blocks](https://developer.mozilla.org/en-US/Apps/Design/Firefox_OS_building_blocks), qui sera bientôt remplacé par les [Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components), mais aucune documentation n'est claire ni simple à utiliser comme peuvent l'être des composants Bootstrap ou jQuery UI. La solution adoptée est un style CSS personnalisé développé par nos soins restylisant des widgets Bootstrap ou jQuery UI existants.