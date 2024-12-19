Microsoft Windows is currently the main development platform for AudYoFlo. Originally started based on a Linux laptop, I came to the point where the audio device on the laptop was not properly supported by the available ALSA driver (that was in 2003!). I then switched to MS Windows and a USB ASIO device which did not cause any problem and finally sticked with Windows. I turned back to Linux later then which is also supported by AudYoFlo. However, I had become comfortable with Windows, Visual Studio and the simplicity of programming ASIO soundcards.

In order to run AudYoFlo on a Windows system, we mainly need the following tools to be installed:

1) Visual Studio 2022
2) The Git Bash - we will use the git bash for some tasks which are not related to Git but just need a (simplified) shell.
3) Installing Python 3
4) MSys 2 as the extender of the Git Bash - since tools are not part of Git Bash we need for pre-building third-party components.
5) Setup environment variables

The following will guide you through the process and the required steps to install pre-requisites for a Windows build:

# Step I: Install Visual Studio 2022

Visual Studio can be downloaded a the following location:

```
https://visualstudio.microsoft.com/de/vs/community/
```

![grafik](https://user-images.githubusercontent.com/90890203/217783304-4769f0ec-1e32-4be8-bad3-0284a4e62bff.png)

Once the download is complete, the installer will run additional downloads afterwards, 

![grafik](https://user-images.githubusercontent.com/90890203/217784237-b7868126-12be-4b9e-b64b-d280d1de3cac.png)

and start the component selection dialog. 

![grafik](https://user-images.githubusercontent.com/90890203/217785211-6964d755-4a37-42ed-9ab5-1df28bf1f905.png)

![grafik](https://user-images.githubusercontent.com/90890203/217785284-1def04db-abcb-478d-a431-2b7526254c32.png)

![grafik](https://user-images.githubusercontent.com/90890203/217893864-c28a694b-8859-4d5f-acad-4cb50dd96473.png)

# Step II: Install the Git Bash

The Git Bash installer is available for download at the following location:

```
https://git-scm.com/downloads
```

![grafik](https://user-images.githubusercontent.com/90890203/217784110-479af66e-6ab9-4c0a-a7ac-da3f145606b5.png)

![grafik](https://user-images.githubusercontent.com/90890203/217784704-5ff23b87-9989-448a-8977-0993238a3744.png)

![grafik](https://user-images.githubusercontent.com/90890203/217784921-a67392d4-7f61-48a7-ae35-d0897abcec7a.png)

![grafik](https://user-images.githubusercontent.com/90890203/217785045-9f6e0b38-190b-458d-9f4b-27476f2d0e23.png)

# Step III: Install Python

In the next step, `python` needs to be installed. Two levels of pythom usage are supported, to either use python as a tool to install third-party libraries only (Level I) or to involve python integrations of AudYoFlo functions to enable AudYoFlo signal processing within python (Level II).

In MS Windows, we can install python for example via the _Microsoft Store_,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/ac9548b0-9aa4-4203-8c3c-54989f8a0ed3)

![grafik](https://user-images.githubusercontent.com/90890203/218317062-93053717-f659-44e9-b11f-3c9f79978ea9.png)

Recently, I recommend to install _anaconda_ to install python. Note that python should only be activated on 64 bit builds since python for x86 (32 bit) is, e.g., not available in _anaconda_.

# Step IV: Installation of Msys2

In the AudYoFlo build process, often, shell scripts are executed by using the Git Bash micro shell script environment. However, in some cases, more that the basic functionality is required. In these cases, the build process of third party tools is run in the MSYS2 environment.

MSYS2 is available here,

```
https://www.msys2.org/
```

Once the installer has been run, further installations need to be run by using the `pacman` packet manager. Mainly, the tools _yasm_, _make base-devel_ and _unzip_ are required:

```
pacman -S yasm
pacman -S make
pacman -S base-devel
pacman -S unzip
pacman -S nasm
pacman -S pkg-config
```

Once the installation of the packages has been completed, the installation folder needs to be added to the Windows system path. In order to check functionality, the user should be able to run `msys2_shell.cmd` from within the `x64 VS native command tool`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/49c61c0f-6acc-45fb-b960-949b469036d6)


In the final installation step, we need to make modifications if file `msys2.ini` which is typically located in the msys2 installation folder,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/4ee9eeb1-c067-446f-b8b2-06931f97bd91)

In this file, uncomment line `MSYS2_PATH_TYPE=inherit`:

![image](https://user-images.githubusercontent.com/90890203/227139112-c4a7d1ed-3aea-4ca9-b042-bc4a12671e7e.png)

From the x64 native command shell we can run

```
msys2_shell.cmd -use-full-path -where "%cd%" -c "./prepareModules.sh"
```

to start an msys2 shell with all paths set to find all VS tools since all variables are inherited.

# Step V: Install Rust

For low level routine, recently, AudYoFlo switched to Rust. In order to integrate Rust into the development system, we need to install the Rust toolchain:

1) Download `rust_up` from [here](https://www.rust-lang.org/tools/install)

![grafik](https://github.com/user-attachments/assets/bc70bb08-2d9b-4570-a143-d01ca1141789)

2) Run the tool

![grafik](https://github.com/user-attachments/assets/3e936d4f-eaee-4cf1-bd08-beda523fa889)

![grafik](https://github.com/user-attachments/assets/22926798-e81c-4f4a-aae9-540f6d8dbaa9)

The rust tools are added to the environment variable automatically.

3) Install helper tool `cbindgen`:

```
cargo install --force cbindgen
```

4) Install development toolchain for 32 bit - in case required:

```
rustup target add i686-pc-windows-msvc
```

# Step VI: Setting the Environment Variables

The installation of AudYoFlo requires to set the following environment variables:

1) Add the Flutter executable path (typically `AudYoFlo\sources\jvxLibraries\third_party\web\flutter\flutter-3.7.4\bin` in case we download at build time) to the PATH variable,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/3b2f54f6-2b93-43c6-a190-7ff914ff9aa8)

2) Specify the AudYoFlo SDK folder in the system environment. This can be done already before running any build step,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/ae706fa8-f793-4f8f-9a70-6667f94ca7e1)

# Appendix: Installation of the QT Ui Toolkit

The QT UI toolkit is typically downloaded and installed in pre-compiled manner during the initial AudYoFlo build process. However, users may desire to link to a dedicated installation of QT. In that case, QT can be configured and compiled manually as described by the following screenshots.

QT is available for download at the following location:

```
https://download.qt.io/official_releases/qt/5.15/5.15.8/single/
```

![grafik](https://user-images.githubusercontent.com/90890203/217894366-acb72d2d-18e9-4a37-b933-f7568f1bd002.png)

![grafik](https://user-images.githubusercontent.com/90890203/218080680-0f814c7d-6e21-4b77-8221-1558849b1bf6.png)

![grafik](https://user-images.githubusercontent.com/90890203/218082650-8196c25d-3f09-4552-b66d-b039963194f1.png)


![grafik](https://user-images.githubusercontent.com/90890203/218082550-c7cbd4c9-3504-4bae-8cd3-07b54111d23f.png)

![grafik](https://user-images.githubusercontent.com/90890203/218082240-06939e0e-2d7c-4530-9d24-a2dec50fc363.png)

![grafik](https://user-images.githubusercontent.com/90890203/218082788-b97548d3-91d3-4d24-b48f-ebd98fa87d37.png)

![grafik](https://user-images.githubusercontent.com/90890203/218083346-87310f84-4523-4c5e-bd17-0e19df641db2.png)

configure.bat -debug-and-release -opensource -nomake tests -nomake examples -confirm-license

![grafik](https://user-images.githubusercontent.com/90890203/218087141-d79ff777-16ac-410d-a803-527cd878c28a.png)

nmake && nmake install

![grafik](https://user-images.githubusercontent.com/90890203/218141543-b25dea33-30ab-4bb2-af1f-f399e8fe43e8.png)

![grafik](https://user-images.githubusercontent.com/90890203/218141855-6171b4a3-abc0-41b4-bebc-e608cce011e2.png)

[Back](https://github.com/jvxgit/AudYoFlo/wiki/AudYoFlo%3A-Getting-Started)