This **section** contains simplified **OpenGL objects** like **[Shader](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#shader)**, **[FrameBuffer](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#framebuffer)**, **[Texture](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#texture)** or **[VertexBuffer](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#vertexbuffer)**. Be careful, as in **[OpenGL](https://www.opengl.org/)**, these objects need to be **binded** before using them and **unbinded** afterwards. Also, they only contain pointers, so any copy will actually be a reference to the same object. *(like in **[Java](https://www.java.com/)** or **[C#](https://docs.microsoft.com/en-us/dotnet/csharp/)**)*
<br><br>
# Shader

A **class** that represents an **OpenGL shader**, it is a program that runs on the GPU.
<br><br>
* **Static variables :**

	* `max_lights` *(int)* **:** The maximum number of lights that the default shader can handle. *(fixed at `10`)*
	* `default_shader` *(**[Shader](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#shader)**)* **:** The default shader. *(see **[General](https://github.com/angeluriot/Dimension3D/wiki#general)** for more information)*

* **Constructors :**

	* You can specify the path to the **vertex shader** and the **fragment shader**.

* **Functions :**

	* You can `load` an already created **shader**.
	* You can get the OpenGL id.
	* You have to `bind` the **shader** before using it.
	* You can send **uniform data** to the **shader**. *(need `bind`)*

* **Static functions :**

	* You have to `unbind` the **shaders** after using them.
	* You can `add`, `remove` and `get` a shader from the static shaders container.
<br><br>
# FrameBuffer

# Texture

# VertexBuffer