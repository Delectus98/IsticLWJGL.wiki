Par convention les shaders utilisés en interne par les entités graphiques de _IsticLWJGL_ comportent au minimum:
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