# Guide pour la construction des grands formats diaporama

Nous allons voir dans ce guide les différents éléments HTML qui composent les article grands formats orienté diaporama.

Pour rappel, la maquette du diaporama est disponible par ici ([https://github.com/webcentrefrance/diaporama-gf](https://github.com/webcentrefrance/diaporama-gf)), il vous suffit de télécharger les fichiers en cliquant sur le bouton « Clone or download » puis Download zip.

Pour ouvrir et éditer de la manière la plus simple et la plus efficace possible le fichier index.html téléchargez l'application Google Chrome Caret, que vous trouverez ici ([https://chrome.google.com/webstore/detail/caret/fljalecfjciodhpcledpamjachpmelml](https://chrome.google.com/webstore/detail/caret/fljalecfjciodhpcledpamjachpmelml)). Lancez l'application et glissez ou ouvrez votre fichier index.html directement dedans.

## Les éléments HTML
Les éléments qui vont vous servir pour modifier et créer votre article grand format se trouvent entre ces deux commentaire HTML :
```html
<!-- \\\\\\\\\\\\\\\\\\\\\\\\\\ -->
<!-- \\\\ DEBUT DU CONTENU \\\\ -->
<!-- \\\\\\\\\\\\\\\\\\\\\\\\\\ -->
```
et
```html
<!-- //////////////////////// -->
<!-- //// FIN DU CONTENU //// -->
<!-- //////////////////////// -->
```

### Et voici les différents éléments que vous avez à votre disposition, vous pouvez copier/coller ces parties de code et les modifier ensuite sur Caret

>__Précisions importantes__ : les images pleine largeur commencent et se finissent toutes par une balise `<div>` qui possède la classe _"container-fluid head"_. Les parties textes et images classique commencent et se finissent toutes par une balise `<div>` qui possède la classe _"container top-buffer"_. Ces classes assurent la bonne mise en forme de l'ensemble.

- __Ajouter du texte__

Une fois votre balise `<div>` créée avec la bonne classe, les parties de texte s'ajoutent comme tel :

```html
<div class="content-text">
	<h4>Un intertitre parce que pourquoi pas</h4>
	<p>Saisir au vol un visage de chanteuse chaviré par l'émotion, deux mains virevoltant sur un clavier noir et blanc, une trompette aux sanglots étranglés, un saxo langoureux, une main caressant une cymbale ou martelant avec zèle le bord d'une caisse claire.</p>
</div>
```

- __Ajouter des images classiques__

À garder en tête : l'ajout d'images s'effectue en dehors des parties texte même si les deux sont intégrés dans un plus grand ensemble (le fameux _"container top-buffer"_ vu plus tôt).

Il existe plusieurs dispositions pour les images : soit une seule image sur la ligne, soit deux images, soit trois images sur une même ligne. Nous allons voir les trois variantes.

1. Une image large

```html
<!-- DEBUT IMAGE LARGE -->
<div class="row top-buffer">
	<div class="col-md-12">
		<a href="img/test.jpg" data-featherlight="image"><img src="img/snippet.jpg" data-echo="img/test.jpg" class="img-fluid"></a>
		<footer class="blockquote-footer">Légende pour une photographie de grande classe.</footer> <!-- LEGENDE PHOTO -->
	</div>
</div>
<!-- FIN IMAGE LARGE -->
```

2. Deux images

```html
<!-- DEBUT DEUX IMAGES -->
<div class="row top-buffer">
	<div class="col-md-6">
		<a href="img/test.jpg" data-featherlight="image"><img src="img/snippet.jpg" data-echo="img/test.jpg" class="img-fluid"></a>
	</div>
	<div class="col-md-6">
		<a href="img/test.jpg" data-featherlight="image"><img src="img/snippet.jpg" data-echo="img/test.jpg" class="img-fluid"></a>
	</div>
</div>
<!-- FIN DEUX IMAGES -->
```

3. Trois images

```html
<!-- DEBUT TROIS IMAGES -->
<div class="row top-buffer">
	<div class="col-md-4">
		<a href="img/test.jpg" data-featherlight="image"><img src="img/snippet.jpg" data-echo="img/test.jpg" class="img-fluid"></a>
	</div>
	<div class="col-md-4">
		<a href="img/test.jpg" data-featherlight="image"><img src="img/snippet.jpg" data-echo="img/test.jpg" class="img-fluid"></a>
	</div>
	<div class="col-md-4">
		<a href="img/test.jpg" data-featherlight="image"><img src="img/snippet.jpg" data-echo="img/test.jpg" class="img-fluid"></a>
	</div>
</div>
<!-- FIN TROIS IMAGES -->
```

La mise en place des images se fait directement ici, dans le fichier _index.html_. ATTENTION : il faut remplacer les images de test par vos images à DEUX endroits. Une première fois après le `a href=` et une seconde fois après le `data-echo=`.

Vous pouvez ensuite enchaîner les dispositions comme vous le désirez : 1 image-3 images-2 images ou 2-3-1 ou 1-2-3 ou 3-1-2-1-2 etc. Bref _sky's the limit_. 

- __Intégration d'images pleines largeurs (et de légendes)__

```html
<!-- DEBUT IMAGE PLEINE LARGEUR -->

<div class="container-fluid head" id="page2">
	<div class="caption top-left"> <!-- LEGENDE HAUT GAUCHE -->
		<p>Un titre pour une photo qui claque et une légende au top, enfin on l'espère</p>
	</div>
</div>

<!-- FIN IMAGE PLEINE LARGEUR -->

```
Pour changer la position de la légende, remplacer l'attribut _top-left_ par _bottom-right_ pour l'avoir en bas à droite par exemple et ainsi de suite : _top-right_ pour en haut à droite et _bottom-left_ pour en bas à gauche.

L'ajout de l'image à proprement parler ne s'effectue pas directement ici mais dans le fichier _style.css_, nous en reparlerons dans la partie Options avancées un peu plus bas.

- __Intégrer une vidéo YouTube__
```html
<!-- INTEGRATION VIDEO ARTICLE -->
<div class="video-container">
	<iframe width="560" height="315" src="https://www.youtube.com/embed/jLAo9heXWtE" frameborder="0" allowfullscreen></iframe>
</div>
<!-- INTEGRATION VIDEO ARTICLE FIN -->
```

Deux solutions pour intégrer une vidéo YouTube. Vous pouvez récupérer le code d'intégration et remplacez le code présenté en exemple. Seconde solution, vous pouvez uniquement changer la suite de chiffres et de lettres après le /embed/ dans le lien présent ci-dessus. Cette suite correspond au numéro de la vidéo. Vous trouverez le numéro de votre vidéo dans la barre d'adresse de votre navigateur, après le watch?v= quand vous êtes sur la page de la vidéo en question.

### Options avancées

- __Changer les photos pleine largeur :__

Pour modifier les photos pleine largeur qui séquencent les chapitres, vous allez devoir ouvrir un autre fichier qui se trouve dans le dossier CSS et qui se nomme style.css. A partir de la ligne 105, vous allez voir une suite d'attibut tel que .pagetop ou .page2 qui correspondent à des images dans le fichier index.html – regardez après le `id=` dans la balise `<div>` des images pleine largeur.

- __Changer le titre de la page web :__

À la ligne 21 vous trouverez une balise `<title>`, vous pouvez changer le titre de la page à cet endroit.

- __Modifier le footer :__

Le footer est la partie grisée en bas de votre article grand format dans laquelle vous pouvez ajouter les auteurs ayant participé à l'article. Pour cela, modifier le texte qui se trouve entre les balises <footer> vers la ligne 164.

- __Créer des liens de partage :__

Par défaut, des liens de partage sont déjà créés dans le grand format, mais ils ne renvoient vers aucune page web. Ils sont visibles juste après la première image pleine largeur et à la toute fin de votre article. Pour les modifier vous devez remplacer les _|u|_ qui se trouvent dans les liens de partage par l'adresse de votre article. Il vous faudra aussi remplacer le _|t|_ par le texte qui accompagnera votre tweet.