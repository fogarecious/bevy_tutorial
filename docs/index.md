# Simple Bevy Tutorial

[Bevy](https://bevyengine.org/) is a game engine built in [Rust](https://www.rust-lang.org/).
This tutorial serves as a quick start for [Bevy](https://bevyengine.org/).
We try to keep each part of the tutorial as simple as possible.

(Currently, most of this tutorial are for version `0.12.1` and some are for `0.15.x`.)

## Basic

* [Setting Up](setting_up.md)
* [A Bevy Project That Does Nothing](a_bevy_project_that_does_nothing.md)
* Systems
  * [They Are Functions In Bevy](they_are_functions_in_bevy.md)
  * [The Default Scheduler For Systems](the_default_scheduler_for_systems.md)
  * [Executing Multiple Systems Simultaneously](executing_multiple_systems_simultaneously.md)
  * [Executing Multiple Systems In Order](executing_multiple_systems_in_order.md)
  * [Executing Multiple Systems Set By Set](executing_multiple_systems_set_by_set.md)
* Resources
  * [They Are Singleton Structs](they_are_singleton_structs.md)
  * [Updating Resources](updating_resources.md)
  * [Removing Resources](removing_resources.md)
* Entities And Components
  * [They Are Like Tables](they_are_like_tables.md)
  * [Searching For Entities By Components](searching_for_entities_by_components.md)
  * [Entities Can Have Different Components](entities_can_have_different_components.md)
  * [Bundles Help Us Grouping Components Together](bundles_help_us_grouping_components_together.md)
  * [Searching For Entities By Optional Components](searching_for_entities_by_optional_components.md)
  * [Searching For Entities With Filters](searching_for_entities_with_filters.md)
  * [Searching For The Only Entity](searching_for_the_only_entity.md)
  * [Searching And Updating Entities](searching_and_updating_entities.md)
  * [Searching And Removing Entities](searching_and_removing_entities.md)
  * [Removing Entities Directly](removing_entities_directly.md)
* Too Many Parameters
  * [Too Many Type Parameters For Queries](too_many_type_parameters_for_queries.md)
  * [Too Many Parameters For Systems](too_many_parameters_for_systems.md)
* [Too Many Systems](too_many_systems.md)
* [Faster Compile Time](faster_compile_time.md)

## 2D Rendering

* Windows
  * [An App With A Window](an_app_with_a_window.md)
  * [The Default Scheduler For Windowed App](the_default_scheduler_for_windowed_app.md)
  * [Initializing A Different Window](initializing_a_different_window.md)
  * [Changing The Window After Initialization](changing_the_window_after_initialization.md)
  * [Low-Power Windows](low_power_windows.md)
  * [Closing The Window On Esc Pressed](closing_the_window_on_esc_pressed.md)
* [Camera 2D](camera_2d.md)
* [The Background Color](the_background_color.md)
* Images
  * [Displaying Images](displaying_images.md)
  * [Obtaining Sizes Of Images](obtaining_sizes_of_images.md)
  * [Resizing Images](resizing_images.md)
* Transformation
  * [Translation](translation.md)
  * [Rotation](rotation.md)
  * [Scale](scale.md)
  * [Combining Multiple Transformation](combining_multiple_transformation.md)
* Texts
  * [Displaying Texts](displaying_texts.md)
  * [Font Styles](font_styles.md)
  * [Text Positions](text_positions.md)
* Shapes
  * [Circles](circles.md)
  * [Quads](quads.md)
  * [Regular Polygons](regular_polygons.md)
  * [Shapes With Transformation](shapes_with_transformation.md)
* Materials
  * [Colors](colors.md)
  * [Textures](textures.md)
* [Animated Transformation](animated_transformation.md)

## Input

* Keyboards
  * [Keyboard Input](keyboard_input.md)
  * [Keyboard Just Input](keyboard_just_input.md)
  * [Keyboard Events](keyboard_events.md)
* Mouses
  * [Mouse Input](mouse_input.md)
  * [Mouse Events](mouse_events.md)
  * [Mouse Icon](mouse_icon.md)
* Timers
  * [Engine Time](engine_time.md)
  * [A Timer Running Once](a_timer_running_once.md)
  * [A Timer Running Repeatedly](a_timer_running_repeatedly.md)
  * [Easing](easing.md)
* [Triggering An Event](triggering_an_event.md)
* [Custom Events](custom_events.md)

## States

* [Turning On/Off A System](turning_on_off_a_system.md)
* [Running A System By An Event](running_a_system_by_an_event.md)
* [Using The State Machine](using_the_state_machine.md)
* [Changing States](changing_states.md)
* [Monitoring State Transition](monitoring_state_transition.md)
* [Running A System Only Once](running_a_system_only_once.md)

## 3D Rendering

* [Camera 3D](camera_3d.md)
  * [Camera Positions And Directions](camera_positions_and_directions.md)
  * [Orthographic View](orthographic_view.md)
* Shapes
  * [Cube](cube.md)
  * [Box](box.md)
  * [UVSphere](uvsphere.md)
  * [Icosphere](icosphere.md)
  * [Cylinder](cylinder.md)
  * [Capsule](capsule.md)
  * [Torus](torus.md)
  * [Plane](plane.md)
* Transformation
  * [3D Transformation](3d_transformation.md)
  * [Hierarchical Transformation](hierarchical_transformation.md)
* Lighting
  * [Ambient Light](ambient_light.md)
  * [Directional Light](directional_light.md)
  * [Point Light](point_light.md)
  * [Spot Light](spot_light.md)
  * [Light Colors](light_colors.md)
  * [Light Intensity](light_intensity.md)
  * [Shadow](shadow.md)
* Physically Based Rendering
  * [Base Colors](base_colors.md)
  * [Base Color Textures](base_color_textures.md)
  * [Metallic](metallic.md)
  * [Perceptual Roughness](perceptual_roughness.md)
  * [Diffuse Transmission](diffuse_transmission.md)
  * [Specular Transmission](specular_transmission.md)
  * [Reflectance](reflectance.md)
  * [Thickness](thickness.md)
  * [Index Of Refraction](index_of_refraction.md)
  * [Attenuation](attenuation.md)
  * [Emissive](emissive.md)
  * [Emissive Textures](emissive_textures.md)
  * [Alpha Mode](alpha_mode.md)
* Fog
  * [Basic Fog](basic_fog.md)
  * [Sky](sky.md)
  * [Moonlight](moonlight.md)
  * [Sunlight](sunlight.md)
* [Skipping The White Window](skipping_the_white_window.md)

## See Also

* [Bevy](https://github.com/bevyengine/bevy) - the GitHub of the Bevy game engine.
* [Bevy Cheat Book](https://bevy-cheatbook.github.io/) - a reference-style book for the Bevy game engine.

## Contributions

Pull requests for typos, incorrect information, or other ideas are welcome!

## License

All code in the tutorial is provided under the MIT License.
