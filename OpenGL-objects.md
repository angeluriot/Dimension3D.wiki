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
	* You can get the **OpenGL id**.
	* You have to `bind` the **shader** before using it.
	* You can send **uniform data** to the **shader**. *(need `bind`)*

* **Static functions :**

	* You have to `unbind` the **shaders** after using them.
	* You can `add`, `remove` and `get` a shader from the static shaders container.
<br><br>
# Texture

A **class** that represents a image used to give texture to 3D models.
<br><br>
* **Enums :**

	* `Warpping` : Tell how to handle texture coordinates outside of the image.
		* `Repeat` **:** Repeat the image with the same orientation. *(set at `GL_REPEAT`)*
		* `MirroredRepeat` **:** Repeat the image with a mirror effect. *(set at `GL_MIRRORED_REPEAT`)*
		* `ClampToEdge` **:** Stretche pixels at the ends of the image. *(set at `GL_CLAMP_TO_EDGE`)*
		* `ClampToBorder` **:** Just draw nothing. *(set at `GL_CLAMP_TO_BORDER`)*

	* `Filtering` : Tell how to handle texture zoom.
		* `Nearest` **:** Pixelate on zoom. *(set at `GL_NEAREST`)*
		* `Linear` **:** Blur on zoom. *(set at `GL_LINEAR`)*

	* `Type` : The type of the texture pixels.
		* `RGB` **:** RGB int colors. *(set at `GL_RGB`)*
		* `RGBA` **:** RGBA int colors. *(set at `GL_RGBA`)*
		* `RGB_16f` **:** Vector3 float16 values. *(set at `GL_RGB16F`)*
		* `RGBA_16f` **:** Vector4 float16 values. *(set at `GL_RGBA16F`)*
		* `RGB_32f` **:** Vector3 float32 values. *(set at `GL_RGB32F`)*
		* `RGBA_32f` **:** Vector4 float32 values. *(set at `GL_RGBA32F`)*

	* `Permissions` : The permissions of the compute shader using the texture image.
		* `Read` **:** Allow access to read the texture. *(set at `GL_READ_ONLY`)*
		* `Write` **:** Allow access to write on the texture. *(set at `GL_WRITE_ONLY`)*
		* `All` **:** Allow both access. *(set at `GL_READ_WRITE`)*

* **Constructors :**

	* You can specify the path to the image file, the way to handle texture zoom and the way to handle texture coordinates outside of the image.

* **Functions :**

	* You can create an empty **texture** with a given size.
	* You can `load` an already created **texture**.
	* You can get the **OpenGL id** and the bind order.
	* You have to `bind` the **texture** before using it.
	* You have to `unbind` the **texture** after using it.

* **Static functions :**

	* You can `add`, `remove` and `get` a texture from the static textures container.
<br><br>
# FrameBuffer

A **class** that represents a texture you can draw on. If binded, all the draw calls will affect the **frame buffer** instead of the screen.
<br><br>
* **Constructors :**

	* You can specify the **width** and the **height** of the **frame buffer** textures.

* **Functions :**

	* You can initialize an already created frame buffer.
	* You can get the **OpenGL id**.
	* You can get and set the size of the **frame buffer** textures.
	* You have to `bind` the **frame buffer** before using it.
	* You can `clear` the textures. *(need `bind`)*

* **Static functions :**

	* You have to `unbind` the **frame buffer** after using them.
	* You can `add`, `remove` and `get` a frame buffer from the static frame buffers container.
<br><br>
# VertexBuffer

A **class** that represents an **OpenGL vertex buffer object** and an **OpenGL vertex array object**, it is made to send **mesh data** to the **shader** *(it needs to be binded before use and unbinded after)*.
<br><br>
* **Constructors :**

	* You can specify the **shader**, the **mesh** and the **data type** to send.

* **Functions :**

	* You can send a **mesh** to the **shader**.
	* You can get and set its **shader**.
	* You can get its number of vertices.
	* You have to `bind` the **vertex buffer** before using it.
	* You can draw the **mesh** to screen. *(need `bind`)*

* **Static functions :**

	* You have to `unbind` the **frame buffer** after using them.

* **External enums :**

	* `DataType` : The type of data to send *(you can use the* `|` *operator)*.
		* `Positions` **:** The position data. *(set at `0b001`)*
		* `Normals` **:** The normals data. *(set at `0b010`)*
		* `TexCoords` **:** The texture coordinates data. *(set at `0b100`)*
		* `All` **:** All the data. *(set at `0b111`)*

	* `DrawType` : The way to draw a 3D object.
		* `Default` **:** The default way. *(set at `0x0015`)*
		* `Points` **:** With points. *(set at `GL_POINTS`)*
		* `Lines` **:** With lines. *(set at `GL_LINES`)*
		* `Triangles` **:** With triangles. *(set at `GL_TRIANGLES`)*