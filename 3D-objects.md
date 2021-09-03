This **section** contains the class **[Object](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#object)** and two related classes : **[Material](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#material)** and **[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**.
<br><br>
# Material

This **class** represents how the light behaves on the object in the Phong illumination, it contains the color of the object and 4 other variables : The first 3 (**ambient**, **diffuse** and **specular**) define the opacity of the 3 parts of the Phong illumination, and the last variable is the **shininess** that defines the size and the smoothness of the reflection. *(more information on **[Wikipedia](https://en.wikipedia.org/wiki/Phong_reflection_model)**)*
<br><br>
* **Constructors :**

	* You can specify the color and each parameter of the Phong illumination.
	* You can also only give the color *(in this case the object will not interact with light)*.

* **Functions :**

	* This **class** only contains *getters* and *setters* of the Phong parameters.
<br><br>
# Mesh

This **class** represents a 3D model with all the data necessary for the correct display of the shape : **positions**, **normals** and **texture coordinates**.
<br><br>
* **Attributes :**

	* **positions** *(**[Vector3](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector3)** array)* **:** The positions data of the mesh.
	* **normals** *(**[Vector3](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector3)** array)* **:** The normals data of the mesh.
	* **texcoords** *(**[Vector2](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector2)** array)* **:** The texture data of the mesh.

* **Static variables :**

	* **circle_64** *(**[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**)* **:** A circle with 64 edges.
	* **empty_circle_64** *(**[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**)* **:** An empty circle with 64 edges.
	* **cone_64** *(**[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**)* **:** A cone with 64 latitudes.
	* **cube** *(**[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**)* **:** A cube.
	* **empty_cube** *(**[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**)* **:** An empty cube.
	* **cylinder_64** *(**[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**)* **:** A cylinder with 64 latitudes.
	* **null** *(**[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**)* **:** An empty mesh.
	* **sphere_64** *(**[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**)* **:** A sphere with 64 latitudes and longitudes.
	* **square** *(**[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**)* **:** A square.
	* **empty_square** *(**[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**)* **:** An empty square.
	* **screen** *(**[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**)* **:** A shape that takes all the screen for post processing shaders.

* **Functions :**

	* Functions giving the size of each part of the mesh *(useful for OpenGL functions)*.
	* A **clear** function that empty the mesh.
	* Static functions working as constructors for the default shapes *(spheres, cones, cylinders...)*.
<br><br>
# Object

This **class** represents a 3D object, it can be binded for optimization but it is not essential.

***

```cpp
Mesh     mesh;     // The mesh of the object.
Material material; // The material of the object.
```

The **mesh** and the **material** are in **public**. Be careful, if you change the **mesh** directly you must use the `update_mesh` function to apply the modifications.

***

```cpp
Object();
```
Construct a new object *(not valid)*.

***

```cpp
Object(const Mesh& mesh, const Material& material = Material(Color::white, 0.1f, 0.5f, 0.4f, 50.f));
```
Construct a new object.

* **Parameters :**

	* **mesh :** the mesh of the object
	* **material :** the material of the object

***

```cpp
void create(const Mesh& mesh, const Material& material = Material(Color::white, 0.1f, 0.5f, 0.4f, 50.f));
```
Initialize an already constructed object.

* **Parameters :**

	* **mesh :** the mesh of the object
	* **material :** the material of the object

***

```cpp
void set_shader(const std::string& shader_name);
```
Change the shader *(initially it is the **default shader**)*.

* **Parameters :**

	* **shader_name :** the name of the new shader

***

```cpp
void set_shader(const Shader& shader);
```
Change the shader *(initially it is the **default shader**)*.

* **Parameters :**

	* **shader :** the new shader

***

```cpp
Shader get_shader() const;
```
Give the shader of the object.

* **Return :** the shader of the object

***

```cpp
void set_texture(const std::string& texture_name);
```
Change the texture of the object.

* **Parameters :**

	* **texture_name :** the name of the new texture

***

```cpp
void set_texture(const Texture& texture);
```
Change the texture of the object.

* **Parameters :**

	* **texture :** the new texture

***

```cpp
void remove_texture();
```
Remove the texture of the object.

***

```cpp
Texture get_texture() const;
```
Give the texture of the object.

* **Return :** the texture of the object

***

```cpp
void set_mesh(const Mesh& mesh, dim::DataType data_sent = dim::DataType::All);
```
Change the mesh of the object and send the new mesh to the shader.

* **Parameters :**

	* **mesh :** the new mesh
	* **data_sent :** the types of data to send *(you can use the* `|` *operator)*

***

```cpp
void update_mesh(dim::DataType data_sent = dim::DataType::All);
```
Send the mesh to the shader.

* **Parameters :**

	* **data_sent :** the types of data to send *(you can use the* `|` *operator)*

***

