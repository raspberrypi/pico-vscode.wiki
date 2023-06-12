## Overall feature set

- [x] Detect when a Pico project is opened and "light up" the rest of the functionality - done, currently the logic is to simply look for `pico_sdk_import.cmake` anywhere in the project.
- [ ] Download and (silently) install the SDK if it isn't installed already (after prompting the user for confirmation) - note we are only targeting Windows for the first release - see the next section.
  - [ ] Windows - we can download the installer but running it will fail if the user does not have the ability to elevate. The solution would be to have a user build of pico-setup-windows (similar to how VS Code is packaged) - which already exists in code (the BuildType switch in https://github.com/raspberrypi/pico-setup-windows/blob/master/build.ps1) but we will need to build, test, release after signing the new installer.
  - [ ] Linux - we should probably, at least, have a pre-built OpenOCD for Linux systems as well to speed up the install. Maybe also a complete toolchain package like we have for Windows, in order to get reproducible builds for specific SDK releases.
  - [ ] Mac - same as Linux + testing on the many chips that they have in currently-supported systems.
- [x] Set up environment variables internally (so we don't need the magic shortcut) - done.
- [ ] Configure extensions and tasks (so we can make sure the correct config is in place and other extensions haven't over-ridden it, like we've seen with some users)
    - [ ] Add build and flash tasks - infrastructure code added, but not complete as tasks added by extensions are not surfaced in the UI the same way as tasks added using user/project configuration.
- [ ] Add status bar configuration buttons:
  - [x] Show/change PICO_BOARD - done, but PICO_BOARD can be changed in many ways (CMakeLists.txt, CMake configuration in the CMake Tools extension, command line...) and we cannot 100% reliably detect if the user changes it. Currently we are parsing CMakeLists.txt but parsing the output of `cmake -S . -N -L` seems to be a more reliable solution.
  - [ ] Pico SDK version - again, users can select specific SDKs in several ways, so the most reliable solution of detecting the actual version in use would be something like `cmake -P "%PICO_SDK_PATH%\pico_sdk_version.cmake" -N --trace-expand --trace-format=json-v1` and then scanning the output for the Pico SDK version variables.
- [ ] Fix/add buttons for build/flash/debug, hook into the build so the default keyboard shortcuts for build/debug work.
- [x] New project "wizard" -- just a simple dialog to select location, which will write a working hello_world Pico project to the selected location - done.

## Things to note in the design

- We need to read configuration from project folders and update UI, so supporting multi-root workspaces is absolutely necessary. https://github.com/microsoft/vscode/wiki/Adopting-Multi-Root-Workspace-APIs
  This complicates many operations since a user can potentially have multiple Pico projects in the same workspace, so we need to intelligently detect when they switch from one to another, and update status bar buttons. It is not 'cheap' to update the status buttons (as there are at least two new processes spinning up) so we have to be careful not to overdo it.
- While we are only targeting Windows for the initial release, we still need to make sure that the code works cross-platform. In particular, process execution and filesystem paths need to be written with this in mind. POSIX-style paths and URIs work great on all platforms. This is just good practice and eliminates OS-specific code - the only Windows-specific code we have so far is the bit that reads the registry to determine the SDK path.
- The extension depends on `ms-vscode.cmake-tools` but we cannot mark it as such in package.json `extensionDependencies` because that causes VS Code to load that extension before us. We need to load before CMake Tools to set the correct environment. While loading later does actually work fine, the CMake Tools extension starts spewing errors about being unable to find cmake or the toolchain if it doesn't have the correct environment at startup.
