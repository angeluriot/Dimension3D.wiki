This section contains the static class **[Window](https://github.com/angeluriot/Dimension3D/wiki/Windows#window)** that represents the main window and the class **[Scene](https://github.com/angeluriot/Dimension3D/wiki/Windows#scene)** that represents an **[ImGui](https://github.com/ocornut/imgui)** window in the main window. *(They can be binded for optimization but it is not essential)*
<br><br>
# Scene

A **class** that represents an **[ImGui](https://github.com/ocornut/imgui)** window made for display graphics content.
<br><br>
* **Attributes :**

	* `camera2D` *(**[Camera2D](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera2d)**)* **:** The 2D camera of the **scene**.

* **Constructors :**

	* You can specify the **name** of the **scene**.

* **Functions :**

	* You can initialize an already created **scene**.
	* You can **check the events** and **update** the **scene**.
	* You can `bind` and `unbind` the **scene**.
	* You can get and set the **name**, the **3D camera** and the **controller** of the **scene**.
	* You can get the **size**, the **frame buffer** and the **render texture** of the **scene**.
	* You can know if the **scene** is **active**, **moving** or **resized**.
	* You can get and set the **shader** and the **post processing shader**.
	* You can know if a position is in the scene and the 2D world position of the mouse.
	* You can **add** a light and **clear** the lights of the **scene**.
	* You can **clear** the rendered image of the **scene**.
	* You can **draw** **[Dimension3D objects](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#object)**, **[SFML shapes](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Drawable.php)** and **[vertex buffers](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#vertexbuffer)** on the **scene**.
	* You can **display** the **scene** on the main window.

* **Static functions :**

	* You can `add`, `remove` and `get` a **scene** from the **static scenes container**.
<br><br>
# Window

A **static class** that represents the main window.
<br><br>
* **Static variables :**

	* `background` *(**[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)**)* **:** The default background color of the **window**.
	* `initial_size` *(**[Vector2int](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector2int)**)* **:** The minimal size of the **window**. *(and the initial size of others like **scenes** of **frame buffers**)*
	* `running` *(bool)* **:** True if the program is running.
	* `camera2D` *(**[Camera2D](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera2d)**)* **:** The 2D camera of the **scene**.

* **Static functions :**

	* You can open the **window** and initialize all the libraries.
	* You can get the **[SFML window](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1RenderWindow.php)**, the **position** and the **size** of the window.
	* You can `bind` and `unbind` the **window**.
	* You can get and set the **3D camera** and the **controller** of the **window**.
	* You can get the **frame buffer** and the **render texture** of the **window**.
	* You can get and set the **shader** and the **post processing shader**.
	* You can know if a position is in the window and the 2D world position of the mouse.
	* You can **add** a light and **clear** the lights of the **window**.
	* You can **clear** the rendered image of the **window**.
	* You can **poll** and **check the events**, and **update** the **window**.
	* You can **draw** **[Dimension3D objects](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#object)**, **[SFML shapes](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Drawable.php)** and **[vertex buffers](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#vertexbuffer)** on the **window**.
	* You can **display** the **window** on the screen.
	* You can close the **window** and shut down all the libraries.
	* You can get the **window** position from an HD position.
	* You can set the OpenGL **thickness** and **face cull**.
	* You can get the **elapsed time** since the last frame.
	* You can get know if a position is in the window or on the border.