This section contains the class **[Object](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#object)** and two related classes : **[Material](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#material)** and **[Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)**.

# Material

This **class** represents how the light behaves on the object in the Phong illumination, it contains the color of the object and 4 other variables : The first 3 (**ambient**, **diffuse** and **specular**) define the opacity of the 3 parts of the Phong illumination, and the last variable is the **shininess** that defines the size and the smoothness of the reflection. *(more information on **[Wikipedia](https://en.wikipedia.org/wiki/Phong_reflection_model)**)*

***

```cpp
Material(const Material& other);
```
Construct a new material from another.

* **Parameters :**

	* **other :** the reference material

***

```cpp
Material(const Color& color = Color(0.f, 0.f, 0.f, 0.f));
```
Construct a new material that do not interact with light.

* **Parameters :**

	* **color :** the color of the object

***

```cpp
Material(const Color& color, float ambient, float diffuse, float specular, float shininess);
```
Construct a new material that interact with light.

* **Parameters :**

	* **color :** the color of the object
	* **ambient :** the Phong ambient opacity
	* **diffuse :** the Phong diffuse opacity
	* **specular :** the Phong specular opacity
	* **shininess :** the shininess of the object

***

```cpp
Material& operator=(const Material& other);
```
Copy the data of another material.

* **Parameters :**

	* **other :** the material to copy

* **Return :** a reference to the material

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
Indicates if the material interact with light.

* **Return :** true if the material interact with light, false otherwise

***

```cpp
void set_illuminated(bool illuminated);
```
Set if the material should interact with light.

* **Parameters :**

	* **illuminated :** true if the material should interact with light, false otherwise

***

# Mesh

# Object