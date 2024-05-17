Microsoft Windows is currently the main development platform for AudYoFlo. Originally started based on a Linux laptop, I came to the point where the audio device on the laptop was not properly supported by the available ALSA driver (that was in 2003!). I then switched to MS Windows and a USB ASIO device which did not cause any problem and finally sticked with Windows. I turned back to Linux later then which is also supported by AudYoFlo. However, I had become comfortable with Windows, Visual Studio and the simplicity of programming ASIO soundcards.

In order to run AudYoFlo on a Windows system, we mainly need the following tools to be installed:

1) Visual Studio 2022
2) The Git Bash - we will use the git bash for some tasks which are not related to Git but just need a (simpliified) shell.
3) MSys 2 as the extender of the Git Bash - since tools are not part of Git Bash we need for pre-building third-party components.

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



https://github.com/jvxgit/AudYoFlo

![grafik](https://user-images.githubusercontent.com/90890203/218142028-55fdce59-d7fd-4d69-9319-917dd5b75529.png)

https://github.com/jvxgit/AudYoFlo.git

![grafik](https://user-images.githubusercontent.com/90890203/218142503-ae074b19-be37-4e9a-9fa1-52ac750aa378.png)

![grafik](https://user-images.githubusercontent.com/90890203/218195424-6e5e9019-494f-40c8-b87d-d5e9bdd16da5.png)

![grafik](https://user-images.githubusercontent.com/90890203/218317062-93053717-f659-44e9-b11f-3c9f79978ea9.png)

https://www.python.org/ftp/python/2.7.15/

![grafik](https://user-images.githubusercontent.com/90890203/218398590-9049e303-eb22-4ba0-9a43-4b8f0531ec20.png)

![grafik](https://user-images.githubusercontent.com/90890203/218398698-b4eeb944-5b3e-4569-825e-9db307905cbd.png)

![grafik](https://user-images.githubusercontent.com/90890203/218399688-1a431564-82d9-4e02-b19e-294cd580e7e0.png)

# Installation of Msys2

Install `msys2` for ffmpeg and other more recent parts of AudYoFlo. We need to further install yasm, make base-devel and unzip:

```
pacman -S yasm
pacman -S make
pacman -S base-devel
pacman -S unzip
```

Then, add the installation folder to the system path - you should be able to run `msys2_shell.cmd` from the x64 VS native command tool.

Finally, open `msys2.ini`, uncomment line `MSYS2_PATH_TYPE=inherit`:

![image](https://user-images.githubusercontent.com/90890203/227139112-c4a7d1ed-3aea-4ca9-b042-bc4a12671e7e.png)

From the x64 native command shell we can run

```
msys2_shell.cmd -use-full-path -where "%cd%" -c "./prepareModules.sh"
```

to start an msys2 shell with all paths set to find all VS tools since all variables are inherited.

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