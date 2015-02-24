Pendant le projet nous avons rencontré diverses difficultés :

### Device non reconnu sur Windows

* Le Geeksphone Keon n'est pas reconnu par défaut sur Windows. Il faut installer les drivers sur le [site officiel](http://downloads.geeksphone.com/).

### Performances

* Sur un navigateur desktop, le traitement de certaines musiques multipistes peuvent utiliser jusqu'à 2Go de RAM. Sur téléphone, il faut donc se limiter à des musiques courtes et/ou avec peu de pistes.

### Issue #10 : persistance des données 

* Pour stocker un fichier son (donc des données binaires), on utilise l'objet DeviceStorage, qui prend en paramètre un Blob. Mais l'objet qui génère ces données, AudioBuffer, représente ces données en ArrayBuffer. La solution est de créer un Blob à partir des ArrayBuffer.

###  Manifest

* Le DeviceStorage est bloqué pour les applications web classiques, il faut les passer en "privilégiées" en ajoutant `"type": "privileged"` dans le manifest.
* De même, pour accéder en écriture au DeviceStorage, il faut ajouter dans les permissions `"device-storage:sdcard":  { "access": "readwrite" }`

### Issue #4 : paramétrage serveur et port 

* Des erreurs CSP (Content Security Policy) sont levées par défaut. La solution est de supprimer tous les listeners d'évènements "inline", c'est à dire les onclick, onLoad, onInput dans le HTML.

### Erreur de cross-domain

Des erreurs de cross-domain sont levées, il faut ajouter : 
* **Côté client** : `{mozSystem: true}` dans le constructeur des XMLHttpRequest
* **Côté serveur** : `'Access-Control-Allow-Origin': '*', 'Access-Control-Allow-Methods': 'POST, GET, OPTIONS, DELETE, PUT'` dans le header des réponses.
* **Dans le manifest** : `"systemXHR" : {}` dans les permissions