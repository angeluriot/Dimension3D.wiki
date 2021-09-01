Welcome to the Dimension3D wiki!

# Summary

* **[Home](https://github.com/angeluriot/Dimension3D/wiki)**
	* [Summary](https://github.com/angeluriot/Dimension3D/wiki#summary)
	* [Main structure](https://github.com/angeluriot/Dimension3D/wiki#main-structure)
* **[3D objects](https://github.com/angeluriot/Dimension3D/wiki/3D-objects)**
	* [Material](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#material)
	* [Mesh](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#mesh)
	* [Object](https://github.com/angeluriot/Dimension3D/wiki/3D-objects#object)
* **[Cameras](https://github.com/angeluriot/Dimension3D/wiki/Cameras)**

# Main structure

The library only manages one real window (represented by the static class **[Window](https://github.com/angeluriot/Dimension3D/wiki/Windows#window)**), but it can contain several ImGui windows and "*scenes*" (ImGui windows designed to display graphics content) represented by the class **[Scene](https://github.com/angeluriot/Dimension3D/wiki/Windows#scene)**. You can also display graphics content directly on the main window.

A lot of classes have a static container to store class instances like **[FrameBuffer](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#framebuffer)**, **[Shader](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#shader)**, **[Texture](https://github.com/angeluriot/Dimension3D/wiki/OpenGL-objects#texture)** or **[Scene](https://github.com/angeluriot/Dimension3D/wiki/Windows#scene)**, I recommend using them because it's more convenient.

To work correctly, your **main.cpp** code must keep this structure :

```Cpp
#include <dim/dimension3D.hpp>

int main()
{
    // Open the main window
    dim::Window::open(name, screen_ratio, icon_path = "");
    // or
    dim::Window::open(name, width, height, icon_path = "");

    // Create the scenes (not necessarily here, they can be created at any time)
    dim::Scene::add(name);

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

        // Clear
        dim::Window::clear();
        dim::Scene::clear_all();

        // Update
        dim::Window::update();
        dim::Scene::update_all();

        // Draw stuff
        dim::Window::draw(sfml_object);
        dim::Window::draw(dim_object);
        dim::Window::draw(dim_vertex_buffer);

        dim::Scene::get(name).draw(sfml_object);
        dim::Scene::get(name).draw(dim_object);
        dim::Scene::get(name).draw(dim_vertex_buffer);

        // Display scenes
        dim::Scene::display_all();

        // ImGui stuff

        // Display window
        dim::Window::display();
    }

    // Close the main window
    dim::Window::close();

    return EXIT_SUCCESS;
}
```

***Note :** If you have no scene (you display all the graphics content directly on the main window for example), you can remove all the lines related to the scenes.*