## Règles d'utilisations

L'utilisation de deux fenêtres en même temps est plus compliquée car nous devons gérer manuellement certains détails comme:
* L'utilisation d'un même VAO qui est unique à une et une seule fenêtre.

Ce qui est géré automatiquement:
* Le partage de ressources (Texture, Shader, Font, ... ).

## Exemple

```
GLFWWindow window = new GLFWWindow(new VideoMode(500,500), "Window 1", WindowStyle.DEFAULT, CallbackMode.DEFAULT);
GLFWWindow window2 = new GLFWWindow(new VideoMode(500,500), "Window 2", WindowStyle.DEFAULT, CallbackMode.DEFAULT); 
//'window2' share texture, shaders, ... with 'window' automatically

//the last window activated share resources with the previous one
Texture texture;
try { texture = new Texture("image.png"); } catch (IOException e){ ... /* shutdown */}
//window and window2 can use both texture because window2 shares resources to window

//the last activated GLFWWindow is window2 so all those next graphics are only drawable by window2
//window2.setActive(); // already the case
VertexArrayObject s1 = ... ;

//now the last activated GLFWWindow is window so all those next graphics are only drawable by window
window.setActive();
VertexArrayObject s2 = ... ;

// both can draw those
Shape s = ... ; // RectangleShape / Sprite / Text / ...


// loop
window2.clear();
draw(s1);
draw(s2); //unexpected effect
window2.draw(s); // ok
window2.display();

window.clear();
draw(s1); //unexpected effect
draw(s2); 
window.draw(s); //ok
window.display();

```