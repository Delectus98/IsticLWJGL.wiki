## Règles d'utilisations

L'utilisation de deux fenêtres en même temps est plus compliquée car nous devons gèrer manuellement certains détails comme:
* L'utilisation d'un même Shape/Sprite/RectangleShape est unique à une fenêtre.

Ce qui est géré automatiquement:
* Le partage de ressources (Texture, Shader, ... ).

## Exemple

```
GLFWWindow window = new GLFWWindow(new VideoMode(500,500), "OpenGL", WindowStyle.DEFAULT, CallbackMode.DEFAULT);
GLFWWindow window2 = new GLFWWindow(new VideoMode(500,500), "Window 2", WindowStyle.DEFAULT, CallbackMode.DEFAULT); 
//'window2' share texture, shaders, ... with 'window'

//the last window activated share resources with the previous one
Texture texture;
try { texture = new Texture("image.png"); } catch (IOException e){ ... /* shutdown */}
//window and window2 can use both texture because window2 shared to window

//the last activated GLFWWindow is window2 so all those next Shape are only drawable by window2
//window2.setActive(); // already the case
Shape s1 = ... ;

//now the last activated GLFWWindow is window so all those next Shape are only drawable by window
window.setActive();
Shape s2 = ... ;


// loop
window2.clear();
window2.draw(s1);
window2.draw(s2); //unexpected effect
window2.display();

window.clear();
window.draw(s1); //unexpected effect
window.draw(s2); 
window.display();

```