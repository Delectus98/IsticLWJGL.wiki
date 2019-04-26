**Génération d'une fenêtre:**

On définit en premier lieu la dimension de la fenêtre.
On donne un titre à notre fenêtre.
On lui applique le style par défaut (titlebar, resizable).

**Gestion de la boucle:**
* Tant que la fenêtre est ouverte on doit s'occuper:
* Des évenements et plus précisement de la fermeture de la fenêtre.
* De l'affichage.
```
    ///fenêtre 500*500 avec le titre "IsticLWJGL"
    GLFWWindow window = new GLFWWindow(new VideoMode(500,500), "IsticLWJGL", WindowStyle.DEFAULT);

    RectangleShape shape = new RectangleShape(245,245, 10,10);
    shape.setFillColor(Color.Red);

    while (window.isOpen()) {
        ///gestion des évenements
        Event event;
        while ((Event = window.pollEvents()) != null) {
            if (event.type == Event.Type.Close) {
                window.close();
                System.exit(0);
            }
        }
        ///affichage
        window.clear(Color.Black);
        window.draw(shape);
        window.display();
    }
```