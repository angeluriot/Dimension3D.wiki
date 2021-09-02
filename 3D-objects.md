This **section** contains the class **[Object](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#object)** and two related classes : **[Material](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#material)** and **[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**.

<br>

# Material

This **class** represents how the light behaves on the object in the Phong illumination, it contains the color of the object and 4 other variables : The first 3 (**ambient**, **diffuse** and **specular**) define the opacity of the 3 parts of the Phong illumination, and the last variable is the **shininess** that defines the size and the smoothness of the reflection. *(more information on **[Wikipedia](https://en.wikipedia.org/wiki/Phong_reflection_model)**)*

***

```cpp
Material(const Color& color = Color(0.f, 0.f, 0.f, 0.f));
```
Construct a new material that does not interact with light.

* **Parameters :**

	* **color :** the color of the object

***

```cpp
Material(const Color& color, float ambient, float diffuse, float specular, float shininess);
```
Construct a new material that interacts with light.

* **Parameters :**

	* **color :** the color of the object
	* **ambient :** the Phong ambient opacity
	* **diffuse :** the Phong diffuse opacity
	* **specular :** the Phong specular opacity
	* **shininess :** the shininess of the object

***

```cpp
Color get_color() const;
```
Give the color of the material.

* **Return :** the color of the material

***

```cpp
void set_color(const Color& color);
```
Change the color of the material.

* **Parameters :**

	* **color :** the new color of the material

***

```cpp
float get_ambient() const;
```
Give the Phong ambient opacity of the material.

* **Return :** the Phong ambient opacity of the material

***

```cpp
void set_ambient(float ambient);
```
Change the Phong ambient opacity of the material.

* **Parameters :**

	* **ambient :** the new Phong ambient opacity of the material

***

```cpp
float get_diffuse() const;
```
Give the Phong diffuse opacity of the material.

* **Return :** the Phong diffuse opacity of the material

***

```cpp
void set_diffuse(float diffuse);
```
Change the Phong diffuse opacity of the material.

* **Parameters :**

	* **diffuse :** the new Phong diffuse opacity of the material

***

```cpp
float get_specular() const;
```
Give the Phong specular opacity of the material.

* **Return :** the Phong specular opacity of the material

***

```cpp
void set_specular(float specular);
```
Change the Phong specular opacity of the material.

* **Parameters :**

	* **specular :** the new Phong specular opacity of the material

***

```cpp
float get_shininess() const;
```
Give the shininess of the material.

* **Return :** the shininess of the material

***

```cpp
void set_shininess(float shininess);
```
Change the shininess of the material.

* **Parameters :**

	* **shininess :** the new shininess of the material

***

```cpp
bool is_illuminated() const;
```
Indicates if the material interacts with light.

* **Return :** true if the material interacts with light, false otherwise

***

```cpp
void set_illuminated(bool illuminated);
```
Set if the material should interact with light.

* **Parameters :**

	* **illuminated :** true if the material should interact with light, false otherwise

***

<br>

# Mesh

This **class** represents a 3D model with all the data necessary for the correct display of the shape : **positions**, **normals** and **texture coordinates**.

***

```cpp
std::vector<Vector3> positions; // The positions data of the mesh.
std::vector<Vector3> normals;   // The normals data of the mesh.
std::vector<Vector2> texcoords; // The texture coordinates data of the mesh.
```

The **positions**, the **normals** and the **texture coordinates** are in **public**.

***

```cpp
static const Mesh circle_64;       // A circle with 64 edges.
static const Mesh empty_circle_64; // An empty circle with 64 edges.
static const Mesh cone_64;         // A cone with 64 latitudes.
static const Mesh cube;            // A cube.
static const Mesh empty_cube;      // An empty cube.
static const Mesh cylinder_64;     // A cylinder with 64 latitudes.
static const Mesh null;	           // An empty mesh.
static const Mesh sphere_64;       // A sphere with 64 latitudes and longitudes.
static const Mesh square;          // A square.
static const Mesh empty_square;    // An empty square.
static const Mesh screen;          // A shape that takes all the screen for post processing shaders.
```

There are several meshes already created that you can use.

***

```cpp
Mesh();
```
Construct a new empty mesh.

***

```cpp
unsigned int get_data_size() const;
```
Give the size of all the mesh data.

* **Return :** the size of all the mesh data

***

```cpp
unsigned int get_positions_size() const;
```
Give the size of the positions data.

* **Return :** the size of the positions data

***

```cpp
unsigned int get_normals_size() const;
```
Give the size of the normals data.

* **Return :** the size of the normals data

***

```cpp
unsigned int get_texcoords_size() const;
```
Give the size of the texcoords data.

* **Return :** the size of the texcoords data

***

```cpp
unsigned int get_nb_vertices() const;
```
Give the number of vertices in the mesh.

* **Return :** the number of vertices in the mesh

***

```cpp
void clear();
```
Empty the mesh.

***

```cpp
static Mesh Circle(unsigned int nb_edges);
```
Construct a new circle mesh.

* **Parameters :**

	* **nb_edges :** the number of edges

* **Return :** the new circle mesh

***

```cpp
static Mesh EmptyCircle(unsigned int nb_edges);
```
Construct a new empty circle mesh.

* **Parameters :**

	* **nb_edges :** the number of edges

* **Return :** the new empty circle mesh

***

```cpp
static Mesh Cone(unsigned int nb_latitudes);
```
Construct a new cone mesh.

* **Parameters :**

	* **nb_latitudes :** the number of latitudes

* **Return :** the new cone mesh

***

```cpp
static Mesh Cube();
```
Construct a new cube mesh.

* **Return :** the a new cube mesh

***

```cpp
static Mesh EmptyCube();
```
Construct a new empty cube mesh.

* **Return :** the a new empty cube mesh

***

```cpp
static Mesh Cylinder(unsigned int nb_latitudes);
```
Construct a new cylinder mesh.

* **Parameters :**

	* **nb_latitudes :** the number of latitudes

* **Return :** the new cylinder mesh

***

```cpp
static Mesh Sphere(unsigned int nb_latitudes, unsigned int nb_longitudes);
```
Construct a new sphere mesh.

* **Parameters :**

	* **nb_latitudes :** the number of latitudes
	* **nb_longitudes :** the number of longitudes

* **Return :** the new sphere mesh

***

```cpp
static Mesh Square();
```
Construct a new square mesh.

* **Return :** the new square mesh

***

```cpp
static Mesh EmptySquare();
```
Construct a new empty square mesh.

* **Return :** the new empty square mesh

***

```cpp
static Mesh Screen();
```
Construct a shape that takes all the screen for post processing shaders.

* **Return :** the screen shape

***

<br>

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

