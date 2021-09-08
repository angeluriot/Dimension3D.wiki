This **section** contains utility classes like **[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)** and utility functions.
<br><br>
# Color

A **class** that represents a **color** with the **red**, **green**, **blue** and **alpha** part from `0` to `1`.
<br><br>
* **Attributes :**

	* `r` *(float)* **:** The red component.
	* `g` *(float)* **:** The green component.
	* `b` *(float)* **:** The blue component.
	* `a` *(float)* **:** The opacity of the color.

* **Static variables :**

	* `transparent` *(**[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)**)* **:** A transparent color.
	* `black` *(**[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)**)* **:** A black color.
	* `white` *(**[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)**)* **:** A white color.
	* `red` *(**[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)**)* **:** A red color.
	* `blue` *(**[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)**)* **:** A blue color.
	* `yellow` *(**[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)**)* **:** A yellow color.
	* `pink` *(**[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)**)* **:** A pink color.
	* `cyan` *(**[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)**)* **:** A cyan color.
	* `orange` *(**[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)**)* **:** An orange color.
	* `purple` *(**[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)**)* **:** A purple color.
	* `grey` *(**[Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color)**)* **:** A grey color.

* **Constructors :**

	* You can specify the **red**, **green**, **blue** and **alpha** part of the **color**.
	* You can transform an **[SFML color](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Color.php)** or an **ImGui 4D vector** to a **color**.

* **Operators :**

	* You can *add*, *subtract*, *multiply* and *divide* the components of a **color**.

* **Functions :**

	* You can transform a **color** to an **[SFML color](https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Color.php)** or an **ImGui 4D vector**.
<br><br>
# Other stuff

* **Global variables :**

	* `pi` *(float)* **:** The mathematical constant pi.

* **Functions :**

	* You can `clamp` a number between two values.
	* You can get a random int or float between two values.
	* You can get `true` with a certain probability or after a certain time.