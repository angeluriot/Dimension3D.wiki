This **section** contains all the **lights** classes. There is an **abstract class** **[Light](https://github.com/angeluriot/Dimension3D/wiki/Lights#light)** and its three derived classes : **[AmbientLight](https://github.com/angeluriot/Dimension3D/wiki/Lights#ambientlight)**, **[DirectionalLight](https://github.com/angeluriot/Dimension3D/wiki/Lights#directionallight)** and **[PointLight](https://github.com/angeluriot/Dimension3D/wiki/Lights#pointlight)**. They are mainly used by **[Scene](https://github.com/angeluriot/Dimension3D/wiki/Windows#scene)** and **[Window](https://github.com/angeluriot/Dimension3D/wiki/Windows#window)** but can be used separately.
<br><br>
# Light

An **abstract class** that represents a light. *(see **[AmbientLight](https://github.com/angeluriot/Dimension3D/wiki/Lights#ambientlight)**, **[DirectionalLight](https://github.com/angeluriot/Dimension3D/wiki/Lights#directionallight)** and **[PointLight](https://github.com/angeluriot/Dimension3D/wiki/Lights#pointlight)**)*
<br><br>
* **Enums :**

	* `Type` : The type of light.
		* `Ambient` **:** An ambient light. *(set at `0`)*
		* `Directional` **:** A light at an infinite distance shining in a certain direction, like the sun. *(set at `1`)*
		* `Point` **:** A light shining in all directions at a certain position. *(set at `2`)*

* **Functions :**

	* You can get the type of the **light**.
	* There are *setters* and *getters* for the **color** and the **intensity** of the **light**.
<br><br>
# AmbientLight

A **derived class** from **[Light](https://github.com/angeluriot/Dimension3D/wiki/Lights#light)** that represents an **ambient light**.
<br><br>
* **Constructors :**

	* You can **specify** the **color** and the **intensity** of the **light**.

* **Functions :**

	* All the **[Light](https://github.com/angeluriot/Dimension3D/wiki/Lights#light)** functions.
<br><br>
# DirectionalLight

A **derived class** from **[Light](https://github.com/angeluriot/Dimension3D/wiki/Lights#light)** that represents a **light** at an infinite distance shining in a certain direction. *(like the sun)*
<br><br>
* **Constructors :**

	* You can **specify** the **direction**, the **color** and the **intensity** of the **light**.

* **Functions :**

	* All the **[Light](https://github.com/angeluriot/Dimension3D/wiki/Lights#light)** functions.
	* You can get and set the **direction** of the **light**.
<br><br>
# PointLight

A **derived class** from **[Light](https://github.com/angeluriot/Dimension3D/wiki/Lights#light)** that represents a **light** shining in all directions at a certain position.
<br><br>
* **Constructors :**

	* You can **specify** the **position**, the **color** and the **intensity** of the **light**.

* **Functions :**

	* All the **[Light](https://github.com/angeluriot/Dimension3D/wiki/Lights#light)** functions.
	* You can get and set the **position** of the **light**.