`
GLFWWindow window = new GLFWWindow(new VideoMode(500,500), "IsticLWJGL", WindowStyle.DEFAULT);

while (window.isOpen()) {
Event event;
while ((Event = window.pollEvents()) != null) {
    if (event.type == Event.Type.Close) {
          window.close();
          System.exit(0);
     } 
    window.clear(Color.Green);
    
    window.display();
}

}
`