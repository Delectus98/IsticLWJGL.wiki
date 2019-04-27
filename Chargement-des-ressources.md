Juste après où une fenêtre a été généré on peut commencer a initialisé les ressources comme les Textures et les Shaders.

```
GLFWWindow window = ... ; // not null

Texture texture = null;
Shader shader = null;

try {
   texture = new Texture("res/texture.png");
   shader = new Shader("res/vert.vert", "res/frag.frag");
} catch (IOException e) {
   /// failled to load something
   window.close();
   return ;
}
```