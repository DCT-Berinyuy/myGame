# Project Overview: Swarm

A simple game project built using C++ and the RayLib library. The project currently features a basic boilerplate that opens a 1280x720 window and displays "It works!" at 60 FPS.

## Main Technologies
- **Language:** C++17
- **Graphics Library:** RayLib
- **Compiler:** g++

## Project Structure
- `assets/`: Directory for game resources (images, sounds, etc.).
- `build/`: Contains the compiled executable.
- `src/`: Main source code directory.
    - `main.cpp`: Entry point of the application.
- `.vscode/`: Configuration for VS Code tasks and debugging.

## Building and Running

### Build Command
To compile the project, run the following command from the project root:
```bash
g++ src/*.cpp -o build/main -std=c++17 -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
```

### Run Command
After building, you can run the application with:
```bash
./build/main
```

## Development Conventions
- **Source Code:** All `.cpp` files in the `src` directory are compiled into the final executable.
- **Standards:** The project uses the C++17 standard.
- **Dependencies:** Ensure RayLib and its development headers are installed on your system.