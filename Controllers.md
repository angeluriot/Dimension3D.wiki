This **section** contains all the **controller** classes (they allow you to control the camera with the mouse in several different ways depending on the contoller). There is an **abstract class** **[Controller](https://github.com/angeluriot/Dimension3D/wiki/Controllers#controller)** and its three derived classes : **[OrbitController](https://github.com/angeluriot/Dimension3D/wiki/Controllers#orbitcontroller)**, **[DragController](https://github.com/angeluriot/Dimension3D/wiki/Controllers#dragcontroller)** and **[FlyController](https://github.com/angeluriot/Dimension3D/wiki/Controllers#flycontroller)**. They are mainly used by **[Scene](https://github.com/angeluriot/Dimension3D/wiki/Windows#scene)** and **[Window](https://github.com/angeluriot/Dimension3D/wiki/Windows#window)** but can be used separately. *(Be careful, **[DragController](https://github.com/angeluriot/Dimension3D/wiki/Controllers#dragcontroller)** is the only one that affects 2D cameras)*
<br><br>
# Controller

An **abstract class** allowing you to move a camera with the mouse *(see **[OrbitController](https://github.com/angeluriot/Dimension3D/wiki/Controllers#orbitcontroller)**, **[DragController](https://github.com/angeluriot/Dimension3D/wiki/Controllers#dragcontroller)** and **[FlyController](https://github.com/angeluriot/Dimension3D/wiki/Controllers#flycontroller)**)*.
<br><br>
* **Enums :**

	* `Type` : The type of controller.
		* `Orbit` **:** A **controller** that allows you to move the camera around a target and zoom with the mouse.
		* `Drag` **:** A **controller** that allows you to move the camera on a plan and zoom with the mouse. *(is the only one that affects 2D cameras)*
		* `Fly` **:** A **controller** that allows you to move the camera with the mouse and the keyboard like a video game. *(click on the window to control and press escape to stop)*

	* `Action` : The type of action a controller can apply to the camera.
		* `Look` **:** Change the direction of the camera.
		* `Move` **:** Change the position of the camera.
		* `All` **:** Change the direction and the position of the camera.

* **Functions :**

	* You can get the type of the **controller**.
	* There are *setters* and *getters* for the **sensitivity** of the mouse and the **speed** of the **camera**.
	* You can update the **controller** and check the events.
	* You can **enable** or **disable** the **controller**.
<br><br>
# OrbitController

A **derived class** from **[Controller](https://github.com/angeluriot/Dimension3D/wiki/Controllers#controller)** that allows you to move the camera around a target and zoom with the mouse.
<br><br>
* **Static variables :**

	* `default_sensitivity` *(float)* **:** The default sensitivity of the mouse. *(set to `0.005`)*
	* `default_speed` *(float)* **:** The default speed of the camera. *(set to `0.2`)*

* **Constructors :**

	* You can specify the **target** of the camera, the **sensitivity** of the mouse and the **speed** of the camera.

* **Functions :**

	* All the **[Controller](https://github.com/angeluriot/Dimension3D/wiki/Controllers#controller)** functions.
	* You can set and get the target of the camera.
<br><br>
# DragController

A **derived class** from **[Controller](https://github.com/angeluriot/Dimension3D/wiki/Controllers#controller)** that allows you to move the camera on a plan and zoom with the mouse (is the only one that affects **[2D cameras](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera2d)**).
<br><br>
* **Static variables :**

	* `default_sensitivity` *(float)* **:** The default sensitivity of the mouse. *(set to `1`)*
	* `default_speed` *(float)* **:** The default speed of the camera. *(set to `0.2`)*

* **Constructors :**

	* You can specify the **sensitivity** of the mouse and the **speed** of the camera.

* **Functions :**

	* All the **[Controller](https://github.com/angeluriot/Dimension3D/wiki/Controllers#controller)** functions.
<br><br>
# FlyController

A **derived class** from **[Controller](https://github.com/angeluriot/Dimension3D/wiki/Controllers#controller)** that allows you to move the camera with the mouse and the keyboard like a video game. *(**click** on the window to control and press **escape** to stop)*
<br><br>
* **Static variables :**

	* `default_sensitivity` *(float)* **:** The default sensitivity of the mouse. *(set to `0.2`)*
	* `default_speed` *(float)* **:** The default speed of the camera. *(set to `2`)*
	* `default_forward` *(**[SFML](https://www.sfml-dev.org/) [Key](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Keyboard.php#acb4cacd7cc5802dec45724cf3314a142)**)* **:** The default forward key. *(set to `Z`)*
	* `default_left` *(**[SFML](https://www.sfml-dev.org/) [Key](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Keyboard.php#acb4cacd7cc5802dec45724cf3314a142)**)* **:** The default left key. *(set to `Q`)*
	* `default_right` *(**[SFML](https://www.sfml-dev.org/) [Key](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Keyboard.php#acb4cacd7cc5802dec45724cf3314a142)**)* **:** The default right key. *(set to `D`)*
	* `default_backward` *(**[SFML](https://www.sfml-dev.org/) [Key](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Keyboard.php#acb4cacd7cc5802dec45724cf3314a142)**)* **:** The default backward key. *(set to `S`)*
	* `default_up` *(**[SFML](https://www.sfml-dev.org/) [Key](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Keyboard.php#acb4cacd7cc5802dec45724cf3314a142)**)* **:** The default up key. *(set to `Space`)*
	* `default_down` *(**[SFML](https://www.sfml-dev.org/) [Key](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Keyboard.php#acb4cacd7cc5802dec45724cf3314a142)**)* **:** The default down key. *(set to `LControl`)*

* **Constructors :**

	* You can specify the **sensitivity** of the mouse and the **speed** of the camera.

* **Functions :**

	* All the **[Controller](https://github.com/angeluriot/Dimension3D/wiki/Controllers#controller)** functions.
	* You can change the **control keys** of the **controller**.
