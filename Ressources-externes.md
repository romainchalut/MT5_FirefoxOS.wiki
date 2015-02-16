## Ressources externes 
###autre 
http://mainline.essi.fr/HTML5slides/chapter6FR.html#1
a partir de 13min
http://www.linaudible.com/2015/02/07/wapx007/
### Web Audio

* Intranet de M. Buffa (concernant le projet) : [http://miageprojet2.unice.fr/Intranet_de_Michel_Buffa/Projet_ann%C3%A9e_Miage_2014-2015](http://miageprojet2.unice.fr/Intranet_de_Michel_Buffa/Projet_ann%C3%A9e_Miage_2014-2015)
* Transparents Michel Buffa sur Web Audio : [http://mainline.essi.fr/HTML5slides/chapter2audioFR.html#1](http://mainline.essi.fr/HTML5slides/chapter2audioFR.html#1)
* Web Audio demos : [http://webaudiodemos.appspot.com/](http://webaudiodemos.appspot.com/)
* S'abonner à la mailing liste "Web Audio Weekly" et parcourir les anciens numéros pour chercher des tutos, des exemples etc intéressants : [http://blog.chrislowis.co.uk/waw.html](http://blog.chrislowis.co.uk/waw.html)
* S'inscire sur Google+ et aller voir les communautés Web Audio, Firefox OS etc.
* Il y a aussi des articles intéressants sur Web Audio sur le site [html5rocks.com](http://html5rocks.com)
* Contact WebAudio chez Mozilla (ne pas flooder) : https://paul.cx/

Regarder ce code et le comparer avec l'exemple qui lit un fichier audio via URL et le joue, c'est quasi identique : [http://jsbin.com/yocifi/1/edit](http://jsbin.com/yocifi/1/edit)

Parceque dans le projet il faudra être capables de lire des fichiers audio depuis la carte SD ou depuis le web, et aussi lire depuis le web et enregistrer en local.

### Firefox OS
* Simulateur Firefox OS dans Firefox : [Simulateur Firefox OS](http://blog.chrislowis.co.uk/waw.html)
* Créer une application Hello World sur Firefox OS : [Hello World Firefox OS](http://javascriptplayground.com/blog/2013/07/firefoxos1/)
* Persistance, gestion de fichiers sous Firefox OS : https://developer.mozilla.org/en-US/docs/Web/API/Device_Storage_API


### GitHub 
* Forker un repo : http://christopheducamp.com/2013/12/16/forker-un-repo-github/

### Explications de code

* Ok, bon, voici en attachement le code du fichier qui s'occupe de générer la forme d'onde dans le canvas, et voici le code qui l'utilise. La fonction ci-dessous prend en paramètres un buffer audio décodé, la piste à dessiner et optionnellement la largeur et la hauteur de la zone à dessiner (sinon défaut = 600px de large, 200 de haut)
On crée à l'intérieur un canvas temporaire invisible dans la page html. On dessine la forme d'onde dans ce canvas (temporaryCanvas)
```javascript
var waveformDrawer = new WaveformDrawer();
.....
View.drawTrack = function(decodedBuffer, track, w, h) {
    // MICHEL
    var temporaryCanvas =  document.createElement("canvas");
    var tempCanvasCtx = temporaryCanvas.getContext('2d');

    if (w) temporaryCanvas.width = w; // View.masterCanvas.width;
    else temporaryCanvas.width = 600;

    if (h) temporaryCanvas.height = h; // View.masterCanvas.height/currentSong.tracks.length;
    else temporaryCanvas.height = 200


    var trackName = track.name;
    //trackName = trackName.slice(trackName.lastIndexOf("/")+1, trackName.length-4);


    // Sample size in pixels
    var SAMPLE_HEIGHT = temporaryCanvas.height ;

    //waveformDrawer.init(decodedBuffer, View.masterCanvas, '#83E83E');
    waveformDrawer.init(decodedBuffer, temporaryCanvas, '#83E83E');

    // First parameter = Y position (top left corner)
    // second = height of the sample drawing
    //waveformDrawer.drawWave(y, SAMPLE_HEIGHT);
    waveformDrawer.drawWave(0, SAMPLE_HEIGHT);

    tempCanvasCtx.strokeStyle = "white";
    tempCanvasCtx.strokeRect(0, 0, temporaryCanvas.width, SAMPLE_HEIGHT);

    tempCanvasCtx.font = '14pt Arial';
    tempCanvasCtx.fillStyle = 'white';
    tempCanvasCtx.fillText(trackName, 10, 20);


    // ICI ON COPIE LE CONTENU DU CANVAS DANS UN DATAURL, c'est
    // une propriété de la track, donc on pourra utiliser un élément <img src=""> 
    // en mettant comme valeur de l'attribut src la valeur de track.dataURL.
    // On pourra aussi utiliser ce dataURL pour dessiner la forme d'onde pré-calculée
    // dans un autre canvas, par exemple avec ce code :
    /*    
       var ctx = canvas.getContext('2d');
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        var img = new Image;
        img.onload = function(){
            ctx.drawImage(img,0,0); // Or at whatever offset you like
        };
        img.src = track.dataURL;
    */

    track.dataURL = temporaryCanvas.toDataURL();
};
```