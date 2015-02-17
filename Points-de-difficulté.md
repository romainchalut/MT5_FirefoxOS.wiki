Pendant le projet nous avons rencontré diverses difficultés:

## Device non reconnu sur Windows

* Solution : pour les Geeksphone Keon, installer le pilote sur le [site officiel](http://downloads.geeksphone.com/).

## Performances

* sur navigateur utilisation de la RAM à hauteur de 2Go --> choix de musiques plus courtes

## issue #10 : persistance des données 

* deviceStorage prend en paramètre un blob mais traitement en ArrayBuffer pour les AudioBuffer --> création de blob à partir des ArrayBuffer

###  Manifest

* deviceStorage bloqué --> ajout "type": "privileged" 
* problème dans la récupération du deviceStorage --> "device-storage:sdcard":  { "access": "readwrite" }, dans les permissions

## issue #4 : paramétrage serveur et port 

* erreurs CSP (Content Security Policy) levées --> suppresion des onclick, onLoad, onInput dans le HTML.
* erreurs de cross-domain --> ajout de {mozSystem: true} dans constructeur des XMLHttpRequest
* erreurs de cross-domain --> sur le code serveur niveau des header des réponses  ajouts de 'Access-Control-Allow-Origin': '*', 'Access-Control-Allow-Methods': 'POST, GET, OPTIONS, DELETE, PUT'
 
### manifest

* problème de cross-domain --> ajout de "systemXHR" : {} dans les permissions