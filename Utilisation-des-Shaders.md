Par convention les shaders utilisés en interne par les entités graphiques de _IsticLWJGL_ comportent au minimum:
* Pour le vertex shader:
```
#version 400


layout (location = 0) in vec3 VertexPosition;
layout (location = 1) in vec4 VertexColor;
layout (location = 2) in vec2 VertexTexCoord;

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
#version 400

in vec4 Color;
in vec2 TexCoord;

uniform sampler2D texture;

out vec4 FragColor;

void main()
{
    vec4 pixel = texture2D(texture, TexCoord);
    // assign vertex color to pixel color
    FragColor = pixel * Color;//vec4(Color, 1.0);
}
```

Si vous voulez utiliser un shader d'une autre manière pour afficher vos propres entités vous pouvez le faire de la manière suivante:

```
Shader s1 = new Shader(...);

...

s1 .bind();

//afficher vos propres entités

Shader.unbind();
```