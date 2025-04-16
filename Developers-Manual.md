## About
The application is made with 100% C++, built using CMake and MSVC.<br>
It utilizes multiple libraries:
* Dear ImGui - UI.
* SDL3 and SDL mixer - rendering and audio.
* libcurl - Networking.
* spdlog - Debugging.

## Setting up the development environment

### Requirements
* **Internet connection:** required
* **OS:** Windows 10/11
* **Visual Studio:** 17 or newer
* **CMake:** v3.20+ ([download link](https://cmake.org/download/), follow the installer wizard)
* **cURL:**
  - Check with curl --version in Command Prompt

  - If not installed: [Follow this setup guide](https://stackoverflow.com/questions/9507353/how-do-i-install-and-use-curl-on-windows)

### Installation steps
1. Clone repository using git clone --recurse-submodules https://github.com/BroGamesJaj/Thingy.git
2. Run **CreateProjectLibraries.bat**.
3. Run **GenerateProjects.bat**.

### Running builds
Backend must be running on localhost:3000.<br>
The .exe can be found in build/bin/Windows-{PROCESSOR}.<br>
There is a Debug build and a Release, found in their respective folders.<br>
The application can also be run and rebuilt using either the **GenerateProjects.bat** or using the visual studio solution in build.

### Developing
Open the **.sln** in the project folder to write code (it's better organized).<br>
Use the **.sln** in the build folder to debug and run the application.<br>
The two solutions sync automatically.<br>
If you add a new file, rebuild using **GenerateProjects.bat**.

## Code Structure
```
├── assets/        # Static resources like images, icons, fonts, etc.
├── src/           # Source files and folders.
    ├── core/          # Core utilities and shared logic.
        ├── Managers/      # Logic managers.
    ├── Header/        # Top layout.
    ├── Modules/       # Components of scenes.
    ├── Renderer/      # Rendering class.
    ├── Scenes/        # Pages.
```