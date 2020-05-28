### Install homebrew
- https://brew.sh/

### Install gcc 9+ or Clang 10
- gcc: `brew install gcc`/ 
- Clang: `brew install llvm`

### Download urho3D 1.7.1 pre-build package(Guidance for installation is available in Urho3D official website)
- https://urho3d.github.io/

If you build the project with CLion

Config your toolchain
Add your toolchain to CMake build
Put the following statement in CMake option
-DURHO3D_HOME=PathToYou Urho3D SDK
Config before the build is good to go