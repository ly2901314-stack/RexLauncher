<h1 align="center">RexLauncher</h1>

<img src="./app_mojo/src/main/assets/rex.png" align="left" width="150" height="150" alt="Rex Launcher logo">

[![Android CI](https://github.com/ly2901314-stack/rex-launcher/workflows/Android%20CI/badge.svg)](https://github.com/ly2901314-stack/rex-launcher/actions)

* Rex Launcher is a launcher for Android that lets you play Minecraft: Java Edition on your device.

* It runs almost every version of the game and supports .jar installers for modloaders such as [Forge](https://files.minecraftforge.net/) and [Fabric](http://fabricmc.net/), and mods like [OptiFine](https://optifine.net).

## Navigation
- [Introduction](#introduction)
- [Getting Rex Launcher](#getting-rex-launcher)
- [Building](#building)
- [License](#license)
- [Contributing](#contributing)
- [Credits](#credits--third-party-components-and-their-licenses)

## Introduction
* Rex Launcher is a Minecraft: Java Edition launcher for Android.
* It launches almost all available versions, from early classic builds to current snapshots (including Combat Test versions).
* Modding via Forge and Fabric is supported.

## Getting Rex Launcher

1. Download the prebuilt app from the [releases section](https://github.com/YOUR_USERNAME/rex-launcher/releases).
2. Get early builds from [GitHub Actions](https://github.com/YOUR_USERNAME/rex-launcher/actions).
3. [Build](#building) it from source.

## Building
* Build the launcher (it downloads all required components automatically)
```
./gradlew :app_mojo:assembleDebug
```
If you are building on Windows:
* Replace `./gradlew` with `.\gradlew.bat`
* Make sure `mojoexec`, `sdl`, `glfw` are symlinked into `app_mojo/src/main/jni/`

## License
Rex Launcher is licensed under the [GNU LGPLv3](./LICENSE).

Copyright (c) 2026 Rex. Changes made by Rex are released under the same license.
All original copyrights of the projects listed below remain with their respective authors.

## Contributing
Contributions are welcome. Submit any code change as a pull request, describing what the code does and how to test it.

## Credits & Third party components and their licenses
Rex Launcher is a modified version of [MojoLauncher](https://github.com/MojoLauncher/MojoLauncher) by artdeell and contributors, which is based on [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher).

- [MojoLauncher](https://github.com/MojoLauncher/MojoLauncher): GNU LGPLv3
- [PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher): [GNU LGPLv3 License](https://github.com/PojavLauncherTeam/PojavLauncher/blob/v3_openjdk/LICENSE)
- Android Support Libraries: [Apache License 2.0](https://android.googlesource.com/platform/prebuilts/maven_repo/android/+/master/NOTICE.txt)
- [Holy GL4ES](https://github.com/artdeell/gl4es_extra_extra/): [MIT License](https://github.com/ptitSeb/gl4es/blob/master/LICENSE)
- [OpenJDK](https://github.com/PojavLauncherTeam/openjdk-multiarch-jdk8u): [GNU GPLv2 License](https://openjdk.java.net/legal/gplv2+ce.html)
- [GLFW](https://github.com/MojoLauncher/glfw): [zlib license](https://github.com/MojoLauncher/glfw/blob/glfw34/LICENSE.md)
- [SDL](https://github.com/MojoLauncher/MojoSDL): [zlib license](https://github.com/MojoLauncher/MojoSDL/blob/main/LICENSE.txt)
- [LWJGL2-GLFW](https://github.com/MojoLauncher/lwjgl2-glfw): 3-Clause BSD license
- [LWJGL3](https://github.com/LWJGL/lwjgl3): [BSD-3 License](https://github.com/LWJGL/lwjgl3/blob/master/LICENSE.md)
- [mojoexec](https://github.com/MojoLauncher/mojoexec): [MIT License](https://github.com/MojoLauncher/mojoexec/blob/master/LICENSE)
- [Mesa 3D Graphics Library](https://gitlab.freedesktop.org/mesa/mesa): [MIT License](https://docs.mesa3d.org/license.html)
- [pro-grade](https://github.com/pro-grade/pro-grade) (Java sandboxing security manager): [Apache License 2.0](https://github.com/pro-grade/pro-grade/blob/master/LICENSE.txt)
- [Authlib-Injector](https://github.com/yushijinhun/authlib-injector) (Used for authorisation via ely.by): [AGPL-3.0](https://github.com/yushijinhun/authlib-injector/blob/develop/LICENSE)
- [alsoft](https://github.com/kcat/openal-soft/) (Audio output library): [GNU Library General Public License](https://github.com/kcat/openal-soft/blob/master/COPYING) and [Modified PFFFT](https://github.com/kcat/openal-soft/blob/master/LICENSE-pffft)
- [oboe](https://github.com/google/oboe): [Apache License 2.0](https://github.com/google/oboe/blob/main/LICENSE)
- Thanks to [Mineskin](https://mineskin.eu/) for providing Minecraft avatars.

Rex Launcher is not an official Minecraft product and is not affiliated with Mojang or Microsoft.
