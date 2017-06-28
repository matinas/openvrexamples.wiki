Welcome to the openvrexamples wiki!

# Considerations
* The project is a full VS solution developed on Windows 8.1 and Visual Studio 2012.
* It's recommended to add the following environment variables: OPEN_VR_HOME, GLM_HOME, SOIL_HOME. Check the included VS property sheet and project's C/C++ include properties to get the correct paths that should be defined.
* The default compiling/linking configuration should be Release. Debug configuration was not tested and there should be some undefined properties for this case.
* When FIXES.#1 happen the application may remain executing as a zombie process and we won't be able to launch it again. In this case it's recommended to use ProcessExplorer (https://technet.microsoft.com/en-us/sysinternals/processexplorer.aspx) to find the process (Find > "Pruebas OpenVR") and manually kill it.

#  TODOs
1. Solve the render models texture problem.
2. Use the resolve frame buffer used for implementing a kind of multipass antialiasing and check visual improvement: https://www.khronos.org/opengl/wiki/Multisampling.
3. Add some cool effects to the cube (e.g.: mirroring using stencil buffer from "opengl3examples" project).
4. Add a big cube (or textured sphere) including the whole scene in order to implement a simple environment.
5. Add some lighting to the project (implement lighting equations in shaders).

# FIXES
1. When running the solution it randomly returns an error at startup. This is probably a memory management issue, should double check memory allocation and stuff...