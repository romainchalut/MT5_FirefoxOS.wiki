Pendant le projet nous avons rencontré diverses difficultés :

## Device non reconnu sur Windows

* Le Geeksphone Keon n'est pas reconnu par défaut sur Windows. Il faut installer les drivers sur le [site officiel](http://downloads.geeksphone.com/).

## Performances

* Sur un navigateur desktop, le traitement de certaines musiques multipistes peuvent utiliser jusqu'à 2Go de RAM. Sur téléphone, il faut donc se limiter à des musiques courtes et/ou avec peu de pistes.

## Issue #10 : persistance des données 

* Pour stocker un fichier son (donc des données binaires), on utilise l'objet DeviceStorage, qui prend en paramètre un Blob. Mais l'objet qui génère ces données, AudioBuffer, représente ces données en ArrayBuffer. La solution est de créer un Blob à partir des ArrayBuffer.

###  Manifest

* deviceStorage bloqué --> ajout "type": "privileged" 
* problème dans la récupération du deviceStorage --> "device-storage:sdcard":  { "access": "readwrite" }, dans les permissions

## issue #4 : paramétrage serveur et port 

* erreurs CSP (Content Security Policy) levées --> suppresion des onclick, onLoad, onInput dans le HTML.
* erreurs de cross-domain --> ajout de {mozSystem: true} dans constructeur des XMLHttpRequest
* erreurs de cross-domain --> sur le code serveur niveau des header des réponses  ajouts de 'Access-Control-Allow-Origin': '*', 'Access-Control-Allow-Methods': 'POST, GET, OPTIONS, DELETE, PUT'
 
### manifest

* problème de cross-domain --> ajout de "systemXHR" : {} dans les permissions