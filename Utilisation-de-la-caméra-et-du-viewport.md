# Définition

## Viewport

Le viewport permet de gerer l'endroit sur la fenêtre ou les élements graphiques vont s'afficher. Par défaut il remplit exactement la fenêtre et son coté haut-gauche est positionné à l'origine (0,0).
Il permet par exemple:
* De gèrer efficacement plusieurs fenêtres.
* De gérer plusieurs écran de joueur (splitscreen) avec une caméra pour chaque joueur.

## Caméra
La caméra permet (dans le viewport pré-défini) de décider comment les élements graphiques vont s'afficher sur l'écran.
Par exemple:
* Une caméra 2D va pouvoir changer l'échelle, le centre, la rotation, etc... pour afficher des élements graphiques en 2D.
* Une caméra 3D va pouvoir afficher des élements graphiques en 3D, en changeant la position, le FOV, la distance de rendu, et la direction de l'objectif.

# Utilisations

Par défaut nous n'avons pas besoin de gérer la caméra. Un RenderTarget (GLFWWindow, RenderTexture) peut nous fournir sa caméra actuelle pour la modifier. (On ne connait pas son type Camera2D ou Camera3D). 
```
((Camera2D)GLFWWindow.getCamera()).setCenter(...);
```

Si l'on veut appliquer une nouvelle Camera alors le RenderTarget ne la mettra plus a jour correctement si la dimension du Viewport pré-défini change. L'utilisateur doit s'en charger dans la boucle des évenements lorsque le GLFWWindow change de dimension ou lorsque la taille du viewport change.

```
camera2d.setDimension((float)window.getWidth(), (float)window.getHeight());
```

```
camera3d.setAspectRatio((float) window.getWidth() / (float) window.getHeight());
```

Si l'on veut appliquer un nouveau Viewport alors le RenderTarget ne la mettre plus a jour correctement si la dimension du RenderTarget pré-défini change. L'utilisateur doit s'en charger dans la boucle des évenements lorsque le GLFWWindow change de dimension.
