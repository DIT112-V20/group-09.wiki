## Install necessary dependencies
### 1. Install homebrew 
  - https://brew.sh/

### 2. Install gcc 9+ or Clang 10
  - gcc: `brew install gcc`
  - Clang: `brew install llvm`

### 3. Download urho3D 1.7.1 Prebuilt
  - https://urho3d.github.io/
  - Unzip folder should be in the path where can be easily accessed later

## Build the project with CLion

### 1. Config your toolchain for GCC and Clang in Clion preference
  - `Preference` -> `Build, Excecution, Deployment` -> `Toolchains` (Clion search helps to find it)
  - Press the `+` sign 
  - Select `System` in drop-down menu
  - Fill in config info:
    - Name: `GNU GCC<VersionOfYourGCC>` (Example: `GNU GCC9>`)
    - C Compiler: `GCC-<VersionOfYourGCC>` (Example: `GCC-9>`)
    - C++ Compiler: `g++-<VersionOfYourGCC>` (Example: `g++-9>`)
  - For Clang, same step as above but different config info:
    - Name: `GNU GCC<VersionOfYourGCC>` (Example: `GNU GCC9>`)
    - C Compiler: `GCC-<VersionOfYourGCC>` (Example: `GCC-9>`)
    - C++ Compiler: `g++-<VersionOfYourGCC>` (Example: `g++-9>`)
  - Click `OK`

Add your toolchain to CMake build
Put the following statement in CMake option
-DURHO3D_HOME=PathToYou Urho3D SDK
Config before the build is good to go
***
