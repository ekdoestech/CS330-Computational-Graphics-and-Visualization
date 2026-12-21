# Halloween Still Life

**Erica Kinch | CS 330 | Southern New Hampshire University**

I used C++ and OpenGL to turn a Halloween photograph into a 3D scene you can explore. Move around the table to see the gold trim on the book spines, or lower the camera to check where the pumpkin meets the top cover.

| My OpenGL scene | Reference photograph |
| --- | --- |
| ![OpenGL scene with a jack-o’-lantern on two leather books beside a lit candle](halloween-still-life.webp) | ![Reference photograph of a pumpkin on stacked books beside a candle and autumn leaves](vintage-halloween-still-life-1759075217tFr.jpg) |

[3D scene ZIP](7-1_FinalProjectMilestones.zip) · [Design decisions](Kinch_CS330_DesignDecisions.docx)

## Running the scene

This project uses the SNHU CS 330 starter files. The ZIP includes my project files, source code, fragment shader, and leather texture. It relies on the course folders `3DShapes`, `Libraries`, and `Utilities` for the shared code, vertex shader, and wood and gold textures.

1. In a copy of the course folder, extract the ZIP into `CS330Content/Projects/7-1_FinalProjectMilestones/`. The solution file should sit directly inside that folder.
2. Open `7-1_FinalProjectMilestones.sln` in Visual Studio 2022. Select the x86 (Win32) platform.
3. Build the solution and press **Ctrl + F5** to run it.

| Control | Action |
| --- | --- |
| W / S | Move forward / backward |
| A / D | Move left / right |
| Q / E | Move up / down |
| Mouse | Look around |
| Scroll up / down | Move faster / slower |
| P / O | Switch to perspective / orthographic projection |
| Esc | Close the scene |

## How do I approach designing software?

I take a systematic approach to designing software. I like to understand the overall requirements and how the individual components will work together before getting too far into development. For this project, I started with the candle and candle holder, breaking each object down into smaller geometric shapes that I could manipulate individually.

One of the more challenging aspects of the design process was lighting. I wanted the candle to serve as a functional light source while maintaining enough visibility throughout the rest of the scene. This required experimenting with light placement, intensity, material properties, and how different surfaces responded to light.

This project helped me better understand spatial relationships, modular design, and how individual design decisions affect an entire system. I can apply these skills to future projects by establishing a solid foundation early, identifying dependencies, and designing components that can be modified independently.

## How do I approach developing programs?

I prefer to develop programs incrementally. I find it much easier to identify and resolve issues when I can isolate individual changes and understand their impact on the rest of the program.

Throughout the milestones, I built on the existing scene by adding objects, camera controls, textures, and lighting. As the project became more complex, I shifted toward creating reusable functions and centralizing values that multiple components depended on. For example, I used a shared base position for the candle, candleholder, flame, and corresponding light source. This allowed me to reposition the entire assembly without manually adjusting each component.

Iteration was a significant part of my development process. Something could compile successfully and still produce an unexpected visual result. I frequently revisited transformations, texture coordinates, and lighting calculations to determine why the rendered scene differed from what I intended. This reinforced the importance of testing throughout development and understanding the underlying cause of an issue before making additional changes.

## How can computer science help me in reaching my goals?

My background in business operations and retail leadership has shaped how I approach problem-solving. I've spent much of my career identifying inefficiencies, analyzing performance, and making decisions based on the information available to me. Pursuing a degree in computer science with a concentration in data analytics will let me build on that experience while developing the technical skills to create solutions of my own.

Computational graphics gave me an opportunity to apply mathematical concepts that I had previously studied in a more theoretical context. Working with vectors, matrices, coordinate systems, and transformations helped me better understand the relationship between mathematics and visual representation. As I continue my education in data analytics, I can apply that knowledge to understanding how data is transformed, represented, and interpreted through different visualization techniques. This experience also made me more conscious of how visual design decisions can influence a user's interpretation of information.

Professionally, I'm interested in the intersection of technology, data, and business operations. I want to understand how systems work, where they fall short, and how to improve them. The ability to translate complex information into something people can understand and interact with is particularly relevant to those goals. This project also challenged me to consider how someone experiences the software I develop, which is something I intend to carry into my work as a technology professional.
