The **section** contains all the vector classes : **[Vector2](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector2)**, **[Vector3](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector3)**, **[Vector4](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector4)**, **[Vector2int](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector2int)**, **[Vector3int](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector3int)** and **[Vector4int](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector4int)**.
<br><br>
# Vector2

A **class** that represents a **2D float vector**.
<br><br>
* **Attributes :**

	* `x` *(float)* **:** The X component.
	* `y` *(float)* **:** The Y component.

* **Static variables :**

	* `null` *(**[Vector2](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector2)**)* **:** A vector full of `0`.
	* `unit` *(**[Vector2](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector2)**)* **:** A vector with a norm of `1`.

* **Constructors :**

	* You can specify the **X** and **Y** component of the **vector**.
	* You can construct a **vector** from all the other vector types.

* **Operators :**

	* You can *add*, *subtract*, *multiply*, *divide* and use a *dot product*.
	* You can check if two **vectors** are equal or print them with the `<<` operator.
	* You can change the **vector** component from all the other vector types.

* **Functions :**

	* You can get and set the **norm** and the **squared norm** of the **vector**.
	* You can get and set the **polar angle** of the **vector**.
	* You can get a pointer to the **vector** data.
	* You can `normalize` and `clear` the **vector**.

* **Static functions :**

	* You can construct a **vector** from its **cartesian** and **polar** coordinates.

* **External functions :**

	* You can get the **distance** and the **squared distance** between two **vectors**.
	* You can get **polar angle** between two **vectors**.
	* You can get a normalized version of a **vector**.
<br><br>
# Vector3

A **class** that represents a **3D float vector**.
<br><br>
* **Attributes :**

	* `x` *(float)* **:** The X component.
	* `y` *(float)* **:** The Y component.
	* `z` *(float)* **:** The Z component.

* **Static variables :**

	* `null` *(**[Vector3](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector3)**)* **:** A vector full of `0`.
	* `unit` *(**[Vector3](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector3)**)* **:** A vector with a norm of `1`.

* **Constructors :**

	* You can specify the **X**, **Y** and **Z** component of the **vector**.
	* You can construct a **vector** from all the other vector types.

* **Operators :**

	* You can *add*, *subtract*, *multiply*, *divide*, use a *dot product* and a *cross product*.
	* You can check if two **vectors** are equal or print them with the `<<` operator.
	* You can change the **vector** component from all the other vector types.

* **Functions :**

	* You can get and set the **norm** and the **squared norm** of the **vector**.
	* You can get and set the spherical **theta** and **phi** angles of the **vector**.
	* You can get a pointer to the **vector** data.
	* You can `normalize` and `clear` the **vector**.

* **Static functions :**

	* You can construct a **vector** from its **cartesian** and **spherical** coordinates.

* **External functions :**

	* You can get the **distance** and the **squared distance** between two **vectors**.
	* You can get the spherical **theta** and **phi** angles between two **vectors**.
	* You can get a normalized version of a **vector**.
<br><br>
# Vector4

A **class** that represents a **4D float vector**.
<br><br>
* **Attributes :**

	* `x` *(float)* **:** The X component.
	* `y` *(float)* **:** The Y component.
	* `z` *(float)* **:** The Z component.
	* `w` *(float)* **:** The W component.

* **Static variables :**

	* `null` *(**[Vector4](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector4)**)* **:** A vector full of `0`.
	* `unit` *(**[Vector4](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector4)**)* **:** A vector with a norm of `1`.

* **Constructors :**

	* You can specify the **X**, **Y**, **Z** and **W** component of the **vector**.
	* You can construct a **vector** from all the other vector types.

* **Operators :**

	* You can *add*, *subtract*, *multiply*, *divide* and use a *dot product*.
	* You can check if two **vectors** are equal or print them with the `<<` operator.
	* You can change the **vector** component from all the other vector types.

* **Functions :**

	* You can get and set the **norm** and the **squared norm** of the **vector**.
	* You can get a pointer to the **vector** data.
	* You can `normalize` and `clear` the **vector**.

* **External functions :**

	* You can get the **distance** and the **squared distance** between two **vectors**.
	* You can get a normalized version of a **vector**.
<br><br>
# Vector2int

A **class** that represents a **2D int vector**.
<br><br>
* **Attributes :**

	* `x` *(int)* **:** The X component.
	* `y` *(int)* **:** The Y component.

* **Static variables :**

	* `null` *(**[Vector2int](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector2int)**)* **:** A vector full of `0`.

* **Constructors :**

	* You can specify the **X** and **Y** component of the **vector**.
	* You can construct a **vector** from all the other vector types.

* **Operators :**

	* You can *add*, *subtract*, *multiply* and *divide* them.
	* You can check if two **vectors** are equal or print them with the `<<` operator.
	* You can change the **vector** component from all the other vector types.

* **Functions :**

	* You can get and set the **norm** and the **squared norm** of the **vector**.
	* You can get a pointer to the **vector** data.
	* You can `clear` the **vector**.

* **External functions :**

	* You can get the **distance** and the **squared distance** between two **vectors**.
<br><br>
# Vector3int

A **class** that represents a **3D int vector**.
<br><br>
* **Attributes :**

	* `x` *(int)* **:** The X component.
	* `y` *(int)* **:** The Y component.
	* `z` *(int)* **:** The Z component.

* **Static variables :**

	* `null` *(**[Vector3int](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector3int)**)* **:** A vector full of `0`.

* **Constructors :**

	* You can specify the **X**, **Y** and **Z** component of the **vector**.
	* You can construct a **vector** from all the other vector types.

* **Operators :**

	* You can *add*, *subtract*, *multiply* and *divide* them.
	* You can check if two **vectors** are equal or print them with the `<<` operator.
	* You can change the **vector** component from all the other vector types.

* **Functions :**

	* You can get and set the **norm** and the **squared norm** of the **vector**.
	* You can get a pointer to the **vector** data.
	* You can `clear` the **vector**.

* **External functions :**

	* You can get the **distance** and the **squared distance** between two **vectors**.
<br><br>
# Vector4int

A **class** that represents a **4D int vector**.
<br><br>
* **Attributes :**

	* `x` *(int)* **:** The X component.
	* `y` *(int)* **:** The Y component.
	* `z` *(int)* **:** The Z component.
	* `w` *(int)* **:** The W component.

* **Static variables :**

	* `null` *(**[Vector4int](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector4int)**)* **:** A vector full of `0`.

* **Constructors :**

	* You can specify the **X**, **Y**, **Z** and **W** component of the **vector**.
	* You can construct a **vector** from all the other vector types.

* **Operators :**

	* You can *add*, *subtract*, *multiply* and *divide* them.
	* You can check if two **vectors** are equal or print them with the `<<` operator.
	* You can change the **vector** component from all the other vector types.

* **Functions :**

	* You can get and set the **norm** and the **squared norm** of the **vector**.
	* You can get a pointer to the **vector** data.
	* You can `clear` the **vector**.

* **External functions :**

	* You can get the **distance** and the **squared distance** between two **vectors**.