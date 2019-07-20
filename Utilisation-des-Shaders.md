Par convention les shaders utilisés en interne par les entités graphiques (Shape) de _IsticLWJGL_ comportent au minimum:
* Pour le vertex shader:
```
#version 130


in vec3 VertexPosition;
in vec4 VertexColor;
in vec2 VertexTexCoord;

uniform mat4 mvp; //matrice Model view projection

out vec4 Color;
out vec2 TexCoord;

void main()
{
    Color  = VertexColor;
    gl_Position = mvp * vec4(VertexPosition, 1.0);
}
```
* Pour le fragment shader:
```
#version 130

in vec4 Color;
in vec2 TexCoord;

uniform sampler2D texture;

out vec4 FragColor;

void main()
{
    vec4 pixel = texture2D(texture, TexCoord);
    FragColor = pixel * Color;
}
```

Pour utiliser le shader:

```
window.draw(drawable, shader);
//window.draw(drawable) est la même chose que window.draw(drawable, Shader.getDefaultShader());
```




Si vous voulez utiliser un shader d'une autre manière pour afficher vos propres entités vous pouvez le faire de la manière suivante:

```
ConstShader s1 = new Shader(...);

...

s1.bind();

//afficher vos propres entités

Shader.unbind();
```

* Par exemple pour les VertexArrayObject:

```java
VertexArrayObject vao = new VertexArrayObject
(verticeCount, 
vboCount,
new int[]{3 /* coords (location = 0)*/,4 /* color (location = 1)*/,2 /* texture coords (location = 2) */}, 
Triangles /* what kind of object to draw*/, Dynamic/*Usage*/);
//initialisation

...

// dessin

texture.bind(0); // (binding = 0)
vaoShader.bind();
vao.draw();

```

* Le shader program correspondant

```glsl
/// VERTEX
#version 330

layout (location = 0) in vec3 VertexPosition;
layout (location = 1) in vec4 VertexColor;
layout (location = 2) in vec2 VertexTexCoords;

uniform mat4 mvp;

out vec4 FragColor;
out vec2 FragTexCoord;

void main()
{
    FragTexCoord = VertexTexCoords;
    FragColor = VertexColor;

    gl_Position = mvp * vec4(VertexPosition, 1.0);
}

//FRAGMENT
#version 330

in vec4 FragColor;
in vec2 FragTexCoord;

layout (binding = 0) uniform sampler2D texture0;

out vec4 Color;

void main()
{
    Color = texture2D(texture0, FragTexCoord) * FragColor;
}

```

