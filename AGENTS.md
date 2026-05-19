# Repository Guidelines

## Project Structure & Module Organization

`kyxen/` contains the engine library. Public headers live in `kyxen/include/`, and implementation files live in `kyxen/src/`. `games/` contains game targets; the current runnable target is `games/sandbox/`, with gameplay code in `games/sandbox/src/`. CMake helpers are in `cmake/`. Generated outputs such as `out/`, `build/`, `.vs/`, and `cmake/_deps/` should not be edited by hand.

## Build, Test, and Development Commands

Configure and build through CMake. On Windows, use a Visual Studio Developer Command Prompt or call `VsDevCmd.bat` first so MSVC standard headers are available.

```powershell
cmake -S . -B out/build/x64-Debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build out/build/x64-Debug --target sandbox
.\out\build\x64-Debug\games\sandbox\sandbox.exe
```

## Coding Style & Naming Conventions

C++ targets use C++20 with extensions disabled. Formatting is controlled by `.clang-format`, based on Microsoft style with aligned declarations and assignments. Keep braces and spacing consistent with nearby code. Use PascalCase for types and camelCase for functions and variables.

## Agent-Specific Instructions

Do not overwrite unrelated local edits. Keep generated build outputs out of source control.
