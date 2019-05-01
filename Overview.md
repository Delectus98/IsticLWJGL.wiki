# IsticLWJGL

## Description
_IsticLWJGL_ simplifie la librairie _LWJGL 3 Java_ en ajoutant une couche qui abstrait certaines opérations et offre d'autres services qui visent à simplifier l'utilisation de la librairie _LWJGL_ et _autre_. Le développement s'inspire fortement de la librairie _C/C++ SFML_. Certaines classes ont été developpé par d'autres développeurs (libre de droit) qui sont réutilisées et modifiées.

**Globalement la librairie permet:**
1. La gestion de plusieurs Fenêtres dans un même thread. (GLFW)
1. La gestion d'évenements. (GLFW)
1. La gestion de Rendu 2D et 3D. (old/modern OpenGL)
1. Une utilisation simplifiée de shaders.
1. La gestion du clavier/souris/manette de jeu.
1. Une gestion du temps simplifiée.
1. La gestion de Caméras (2D ou 3D) et de Viewports.
1. L'utilisation de polices d'écritures. (rudimentaire)

**Prévoie :**
1. La gestion de plusieurs fenêtres dans plusieurs threads.
1. La possibilité de charger des données dans un autre thread. [En cours]
1. La possibilité de charger des images avec d'autres formats que PNG. (JPG, BMP, ...)
1. Un meilleur support pour utiliser les polices d'écritures.
1. L'amélioration de l'utilisation des ressources graphiques. [En cours]

**Modules complémentaires :**
1. La gestion du réseau UDP et TCP.
1. La gestion des flux audios.
1. La gestion d'un Moteur physique.

## Objectif
_IsticLWJGL_ a pour premier objectif de simplifier le developpement de mes propres projets (utilisant OpenGL et Java) tout en restant dans la simplicité de la librarie SFML.
