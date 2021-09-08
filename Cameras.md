This **section** contains the **abstract class** **[Camera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera)**, its two derived classes (**[OrthographicCamera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#orthographiccamera)** and **[PerspectiveCamera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#perspectivecamera)**) and an independent class **[Camera2D](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera2d)**. They are mainly used by **[Scene](https://github.com/angeluriot/Dimension3D/wiki/Windows#scene)** and **[Window](https://github.com/angeluriot/Dimension3D/wiki/Windows#window)** but can be used separately.
<br><br>
# Camera

An **abstract class** that represents a 3D camera *(see **[OrthographicCamera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#orthographiccamera)** and **[PerspectiveCamera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#perspectivecamera)**)*.
<br><br>
* **Enums :**

	* `Type` : The type of camera.
		* `Orthographic` **:** A **camera** that use an **orthographic projection**. *(an object's size in the rendered image stays constant regardless of its distance from the camera)*
		* `Perspective` **:** A **camera** that use a **perspective projection**. *(it looks like the view of an human eye or a real camera)*

* **Static variables :**

	* `default_near` *(float)* **:** The default nearest distance that the camera can see. *(set at `0.1`)*
	* `default_far` *(float)* **:** The default farest distance that the camera can see. *(set at `100`)*

* **Functions :**

	* You can get the **type** of the camera.
	* You can get the **view-projection matrix** of the camera.
	* There are *getters* and *setters* for the **position** and the **direction** of the camera.
	* You can change the **resolution** of the rendered image.
<br><br>
# OrthographicCamera

A **derived class** from **[Camera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera)** that use an **orthographic projection** *(an object's size in the rendered image stays constant regardless of its distance from the camera)*.
<br><br>
* **Static variables :**

	* `default_zoom` *(float)* **:** The default zoom level of the rendered objects. *(set at `1`)*

* **Constructors :**

	* You can specify the **zoom level**, the **nearest** and the **farest** distance that the camera can see.

* **Functions :**

	* All the functions of the **[Camera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera)** class.
	* You can set and get the zoom level of the rendered objects.
<br><br>
# PerspectiveCamera

A **derived class** from **[Camera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera)** that use a **perspective projection** *(it looks like the view of an human eye or a real camera)*.
<br><br>
* **Static variables :**

	* `default_fov` *(float)* **:** The default field of view of the camera (in degrees). *(set at `45`)*

* **Constructors :**

	* You can specify the **zoom level**, the **nearest** and the **farest** distance that the camera can see.

* **Functions :**

	* All the functions of the **[Camera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera)** class.
	* You can get the field of view of the camera.
<br><br>
# Camera2D

This **class** represents a 2D camera, it is based on the **[View](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1View.php)** class of **[SFML](https://www.sfml-dev.org/index.php)** but with better control of its properties.

* **Functions :**

	* You can set the **zoom**, the **rotation** and the **position** of the 2D camera.
	* You can change the **resolution** of the rendered image.
	* You can get the **[SFML](https://www.sfml-dev.org/index.php)** **[View](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1View.php)** component.