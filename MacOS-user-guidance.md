## MacOS user build guidance

Install home-brew()
Install gcc 9+ or Clang 10
Download urho3D 1.7.1(Guidance for installation is available in Urho3D official website)

If you build the project with CLion

Config your toolchain
Add your toolchain to CMake build
Put following statement in CMake option
-DURHO3D_HOME=PathToYou Urho3D SDK
Config before build is good to go