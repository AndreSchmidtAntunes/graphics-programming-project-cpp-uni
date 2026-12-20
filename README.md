<img width="1900" height="600" alt="output" src="https://github.com/user-attachments/assets/aa59e0c2-8b08-4c02-aafb-d0f9f69ca82c" />

# Graphics Programming Project

This 3D renderer is a programming project I completed in my first year of university. The changes made after submission were the addition of a make file, and explicitly using 32-bit integers rather than `size_t` in for loops so that the project can run as intended on linux. 

This render uses [freeglut](https://github.com/freeglut/freeglut) for triangle rendering, matrices, materials, lighting, and keyboard inputs. 

I have also made use of [imgui](https://github.com/ocornut/imgui) to display values, and to provide an interface for editing object transforms, background colour, and lighting colour. 

For this project I have made by own vector, quaternion, and matrix classes to use for maths throughout the project. 

## Features
- Object hierarchies 
- Light objects
- Mesh objects
- delegate-like system for registering and processing user inputs.
