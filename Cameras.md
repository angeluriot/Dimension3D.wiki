This **section** contains the **abstract class** **[Camera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera)**, its two derived classes (**[OrthographicCamera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#orthographiccamera)** and **[PerspectiveCamera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#perspectivecamera)**) and an independent class **[Camera2D](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera2d)**. They are mainly used by **[Scene](https://github.com/angeluriot/Dimension3D/wiki/Windows#scene)** and **[Window](https://github.com/angeluriot/Dimension3D/wiki/Windows#window)** but can be used separately.
<br><br>
# Camera

An **abstract class** that represents a 3D camera *(see **[OrthographicCamera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#orthographiccamera)** and **[PerspectiveCamera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#perspectivecamera)**)*.
<br><br>

* **Enums :**

	* `Type` : The type of camera.
		* `Perspective`
		* `Orthographic`

* **Static variables :**

	* `default_near` *(float)* **:** The default nearest distance that the camera can see. *(set at `0.1`)*
	* `default_far` *(float)* **:** The default farest distance that the camera can see. *(set at `100`)*

* **Functions :**

	* You can get the **type** of the camera.
	* You can get the **view-projection matrix** of the camera.
	* There are *getters* and *setters* for the **position** and the **direction** of the camera.
	* You can change the **resolution** of what the camera displays on the screen.
<br><br>
# OrthographicCamera

# PerspectiveCamera

# Camera2D