Welcome to the **Dimension3D wiki**!

This wiki serves as a **documentation** for the **library**, you will find information about all the **classes**. I advise you to read this wiki before starting to use the library *(it's quite short)*. Be careful! In this documentation, all the `dim::` are intentionally omitted for clarity.

You can post an **[issue](https://github.com/angeluriot/Dimension3D/issues)** in case of problem.

Good luck!
<br><br>
# Summary

* **[Home](https://github.com/angeluriot/Dimension3D/wiki)**
	* [Summary](https://github.com/angeluriot/Dimension3D/wiki#summary)
	* [General](https://github.com/angeluriot/Dimension3D/wiki#general)
	* [Main structure](https://github.com/angeluriot/Dimension3D/wiki#main-structure)

* **[3D objects](https://github.com/angeluriot/Dimension3D/wiki/3D-objects)**
	* [Material](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#material) *(class)*
	* [Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh) *(class)*
	* [Object](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#object) *(class)*

* **[Cameras](https://github.com/angeluriot/Dimension3D/wiki/Cameras)**
	* [Camera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera) *(abstract class)*
	* [OrthographicCamera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#orthographiccamera) *(class : [Camera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera))*
	* [PerspectiveCamera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#perspectivecamera) *(class : [Camera](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera))*
	* [Camera2D](https://github.com/angeluriot/Dimension3D/wiki/Cameras#camera2d) *(class)*

* **[Controllers](https://github.com/angeluriot/Dimension3D/wiki/Controllers)**
	* [Controller](https://github.com/angeluriot/Dimension3D/wiki/Controllers#controller) *(abstract class)*
	* [OrbitController](https://github.com/angeluriot/Dimension3D/wiki/Controllers#orbitcontroller) *(class : [Controller](https://github.com/angeluriot/Dimension3D/wiki/Controllers#controller))*
	* [DragController](https://github.com/angeluriot/Dimension3D/wiki/Controllers#dragcontroller) *(class : [Controller](https://github.com/angeluriot/Dimension3D/wiki/Controllers#controller))*
	* [FlyController](https://github.com/angeluriot/Dimension3D/wiki/Controllers#flycontroller) *(class : [Controller](https://github.com/angeluriot/Dimension3D/wiki/Controllers#controller))*

* **[Lights](https://github.com/angeluriot/Dimension3D/wiki/Lights)**
	* [Light](https://github.com/angeluriot/Dimension3D/wiki/Lights#light) *(abstract class)*
	* [AmbientLight](https://github.com/angeluriot/Dimension3D/wiki/Lights#ambientlight) *(class : [Light](https://github.com/angeluriot/Dimension3D/wiki/Lights#light))*
	* [DirectionalLight](https://github.com/angeluriot/Dimension3D/wiki/Lights#directionallight) *(class : [Light](https://github.com/angeluriot/Dimension3D/wiki/Lights#light))*
	* [PointLight](https://github.com/angeluriot/Dimension3D/wiki/Lights#pointlight) *(class : [Light](https://github.com/angeluriot/Dimension3D/wiki/Lights#light))*

* **[OpenGL objects](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects)**
	* [Shader](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#shader) *(class)*
	* [FrameBuffer](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#framebuffer) *(class)*
	* [Texture](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#texture) *(class)*
	* [VertexBuffer](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#vertexbuffer) *(class)*

* **[Utils](https://github.com/angeluriot/Dimension3D/wiki/Utils)**
	* [Color](https://github.com/angeluriot/Dimension3D/wiki/Utils#color) *(class)*
	* [Other stuff](https://github.com/angeluriot/Dimension3D/wiki/Utils#other-stuff)

* **[Vectors](https://github.com/angeluriot/Dimension3D/wiki/Vectors)**
	* [Vector2](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector2) *(class)*
	* [Vector3](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector3) *(class)*
	* [Vector4](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector4) *(class)*
	* [Vector2int](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector2int) *(class)*
	* [Vector3int](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector3int) *(class)*
	* [Vector4int](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector4int) *(class)*

* **[Windows](https://github.com/angeluriot/Dimension3D/wiki/Windows)**
	* [Scene](https://github.com/angeluriot/Dimension3D/wiki/Windows#scene) *(class)*
	* [Window](https://github.com/angeluriot/Dimension3D/wiki/Windows#window) *(static class)*
<br><br>
# General

The library only manages one real window (represented by the static class **[Window](https://github.com/angeluriot/Dimension3D/wiki/Windows#window)**), but it can contain several ImGui windows and "*scenes*" (ImGui windows designed to display graphics content) represented by the class **[Scene](https://github.com/angeluriot/Dimension3D/wiki/Windows#scene)**. You can also display graphics content directly on the main window.

A lot of classes have a static container to store class instances (like **[FrameBuffer](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#framebuffer)**, **[Shader](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#shader)**, **[Texture](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#texture)** or **[Scene](https://github.com/angeluriot/Dimension3D/wiki/Windows#scene)**), I recommend using them because it's more convenient.

OpenGL objects (like **[Shader](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#shader)**, **[FrameBuffer](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#framebuffer)**, **[Texture](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#texture)** or **[VertexBuffer](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#vertexbuffer)**) need to be binded and unbided. Other objects (likes **[Object](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#object)**, **[Scene](https://github.com/angeluriot/Dimension3D/wiki/Windows#scene)** or **[Window](https://github.com/angeluriot/Dimension3D/wiki/Windows#window)**) can be binded for optimization but it is not essential.

There is a **default shader** that takes the data with certain names, and the **[Object](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#object)** sends its data with the same names. If you want to replace only one of the two (use a custom **[VertexBuffer](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#vertexbuffer)** with the default shader or an **[Object](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#object)** with a custom shader), here is the name of the different data :
<br><br>
* **Attributes :**

	* a_position *(**[Vector3](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector3)**)*
	* a_normal *(**[Vector3](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector3)**)*
	* a_texcoord *(**[Vector2](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector2)**)*

* **Uniforms :**

	* Object :

		* u_model *(mat4)*
		* u_normals_model *(mat3)*
		* u_material *(**[Material](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#material)**)*
		* u_texture *(**[Texture](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#texture)**)*
		* u_textured *(int)*

	* Camera :

		* u_mvp *(mat4)*
		* u_camera *(**[Vector3](https://github.com/angeluriot/Dimension3D/wiki/Vectors#vector3)**)*

	* Lights :

		* u_lights *(**[Light](https://github.com/angeluriot/Dimension3D/wiki/Lights#light)**[10])*
		* u_nb_lights *(int)*
<br><br>
# Main structure

To work correctly, your **main.cpp** code must keep this structure :

```Cpp
#include <dim/dimension3D.hpp>

int main()
{
    // Open the main window and initialize the libraries
    dim::Window::open(name, width, height, icon_path = "");

    // Create the scenes (not necessarily, you can directly draw on the main window)
    dim::Scene::add(name);

    // Cameras and controllers (not necessarily, you are not forced to use a camera or a controller)
    dim::Scene::get(name).set_camera(dim::PerspectiveCamera());
    dim::Scene::get(name).set_controller(dim::OrbitController());

    // Add lights (not necessarily, you are not forced to use lights)
    dim::Scene::get(name).add_light(dim::DirectionalLight(dim::Vector3(-1.f, -1.f, -1.f), dim::Color(1.f, 1.f, 1.f)));

    // Main loop
    while (dim::Window::running)
    {
        // Check events
        sf::Event sf_event;
        while (dim::Window::poll_event(sf_event))
        {
            dim::Window::check_events(sf_event);
            dim::Scene::check_all_events(sf_event);
        }

        // Clear the screen
        dim::Window::clear();
        dim::Scene::clear_all();

        // Update
        dim::Window::update();
        dim::Scene::update_all();

        // Draw stuff
        dim::Window::draw(...);
        dim::Scene::get(name).draw(...);

        // Display the scenes to the window
        dim::Scene::display_all();

        // ImGui stuff

        // Display the window to the screen
        dim::Window::display();
    }

    // Close the main window and shut down the libraries
    dim::Window::close();
    return EXIT_SUCCESS;
}
```

***Note :** If you have no scene (you display all the graphics content directly on the main window for example), you can remove all the lines related to the scenes.*