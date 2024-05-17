Building AudYoFlo in Linux is based on the console. Note that more details about the build of the AudYoFlo system are listed [here] (xyz). Here, only the compilation process shall be described.

# Step I: Installation of Pre-Requisites

In Linux, a slightly different approach is followed to involve third-party projects. In particular, many of the sub projects are required to be installed by the following commands.

## Installation of required System Dependencies

At first, we need to install the third-party components required to install the main part of the AudYoFlo system:

```
sudo apt install -y libgl1-mesa-dev curl libglew-dev libsdl2-dev libsdl2-image-dev libglm-dev libfreetype6-dev freeglut3-dev libxmu-dev flex bison portaudio19-dev libsndfile1-dev libfftw3-3 libfftw3-dev alsa-utils libasound2-dev octave octave-signal octave-control liboctave-dev libboost-dev libeigen3-dev libopencv-dev python3-opencv libpcap-dev ninja-build python3-pip meson libspandsp-dev

pip install aqtinstall

```
## Installation of Dependencies for VST Technology

If configured correspondingly, the following dependencies must be installed for the integration of VST:

```
sudo apt install -y libxcb-util-dev libxcb-cursor-dev libxcb-keysyms1-dev libxcb-xkb-dev libxkbcommon-x11-dev libcairo-dev libpango1.0-dev libgtkmm-3.0-dev libsqlite3-dev
```

## Installation of Dependencies for FFMPEG

If configured correspondingly, the following dependencies must be installed for the integration of FFMPEG:

```
sudo apt-get install -y yasm
sudo apt-get install -y libsdl2-dev libsqlite3-dev libgtkmm-3.0-dev libpango1.0-dev libgtkmm-3.0-dev libpango1.0-dev pangocairo pangoft2 libcairo-dev libxkbcommon-x11-dev libxcb-keysyms1-dev libxcb-cursor-dev libxcb-util-dev

```

## Installation of Dependencies for Octave

If configured correspondingly, the following dependencies must be installed for the integration of Octave. 
```
sudo apt-get install octave
```

The commands installation of Octave must be followed by the installation of the toolboxes in Octave:

```
pkg install -forge control
pkg install -forge signal
pkg load control
```

# Step II: Installation of the AudYoFlo System Source Code

Once the pre-requisites have been installed, we prepare to build the AudYoFlo system by checking out the AudYoFlo repository to a new folder, e.g., `develop`,

```
mkdir develop
cd develop
git clone https://github.com/jvxgit/AudYoFlo.git
```

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/2d09e5aa-3436-4c8a-b646-dd980664812c)

Once available, we change to the folder `AudYoFlo` and create a `build` folder. Next, we copy a build script template to the `build` folder,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/57f0f82e-41e8-4014-8e96-04ebc672b453)

Here, we need to adapt the given settings according to our wishes and link to the AudYoFlo main folder, 

```
VX_SRC_PATH=$PWD/..
```









At first, however, we create a folder where we will locate the project.

```
mkdir ayf
cd ayf
git clone https://github.com/jvxgit/AudYoFlo.git
```
![grafik](https://user-images.githubusercontent.com/90890203/216299567-2cbb2c5f-4fa0-4b85-a0ba-b3af3410badb.png)

# Preparing the Build
At first, we need to create an out-of-sources build folder:

```
mkdir build
cp AudYoFlo/build-scripts/linux/debug/rt-sdk/compiled.sh build
```

The compile script must afterwards be edited. In particular, we need to add a reference to the location where we installed before:

![Bildschirmfoto vom 2023-02-02 11-50-15](https://user-images.githubusercontent.com/90890203/216304958-bf40b8b7-8291-4c5c-b192-334f0a0649af.png)

# Running the Build
Once all adaptations have been done, the script can be run to build the code generation tools at first (refer to the introduction for a Windows system).

```
cd build
./compiled.sh rt-bt
```

![Bildschirmfoto vom 2023-02-02 11-33-10](https://user-images.githubusercontent.com/90890203/216301258-1f3f8497-cadf-405b-8936-2068b99d1e63.png)

![Bildschirmfoto vom 2023-02-02 11-35-21](https://user-images.githubusercontent.com/90890203/216301721-f676e8bf-9139-4443-a78d-4ad7b37495bb.png)

Now, we compile the remainder of the system:

```
./compiled.sh cc && ./compiled.sh rt
```
![Bildschirmfoto vom 2023-02-02 11-39-20](https://user-images.githubusercontent.com/90890203/216302614-29e7fd55-e219-47f6-904f-2f46c4af2cca.png)

Finally, all build outputs have been created:


![Bildschirmfoto vom 2023-02-02 11-51-06](https://user-images.githubusercontent.com/90890203/216305254-b26cd2ae-4c75-4389-8fc1-926ec3c73047.png)

# Building the SDK

The process to build the SDK is identical to that described for Windows:

```
./compiled.sh cc && ./compiled.sh sdk-bt && ./compiled.sh cc && ./compiled.sh sdk
```

![Bildschirmfoto vom 2023-02-02 11-53-22](https://user-images.githubusercontent.com/90890203/216305627-50374baf-bfad-4136-8815-0117e6e498f4.png)


![Bildschirmfoto vom 2023-02-02 11-58-33](https://user-images.githubusercontent.com/90890203/216306875-5d47a7c1-c2ec-4b48-a876-1b9a7b06a37b.png)

The SDK consists of the folders as described for MS Windows. A tool folder, however, is not part of the SDK since it is assumed that the required tools (flex, bison, m4) are installed on the development PC locally.


![Bildschirmfoto vom 2023-02-02 12-02-04](https://user-images.githubusercontent.com/90890203/216307575-26482ddf-51e6-4d87-9a6e-c99fd9226bff.png)

# Working from within Visual Studio Code

Building the system is fully based on standard console tools in Linux. However, for editing and debugging, the use of Visual Studio Code is a good approach. After installing VS code, we need to open the ``AudYoFlo`` folder as the working space:

![Bildschirmfoto vom 2023-02-02 14-13-24](https://user-images.githubusercontent.com/90890203/216334520-ecc5a163-7c6f-48c4-b286-bc64769733a4.png)

The folder is detected as the root of a cmake project due to the ``CMakeLists.txt`` file. However, some of the options must be configured according to the desired feature set. In order to find out what options are available, the ``compiled.sh`` script can be triggered to output the currently chosen definitions by running 

```
./compiled.sh show
```
The output shows the options when running cmake on the console using the compile script. 

![Bildschirmfoto vom 2023-02-02 14-19-21](https://user-images.githubusercontent.com/90890203/216336223-b29f4e88-daa9-4282-bccd-61c25879252b.png)

The shown option can be easily introduced in file ``settings.json`` which defines the command used by Visual Studio Code on the cmake build trigger as follows:

```
{
    "C_Cpp.updateChannel": "Insiders",
    "cmake.buildDirectory": "${workspaceFolder}/../build",
    "cmake.buildArgs": [
    ],
    "cmake.configureArgs": [
        "-Wno-dev"
    ],
    "cmake.configureSettings": {
        "JVX_PRODUCT":"audio",
        "JVX_RELEASE_SDK": false,
        "JVX_DEFINE_NUMBER_32BIT_TOKENS_BITFIELD":16,
        "JVX_COMPILE_BUILDTOOLS":false,
        "JVX_DEPLOY_UNSTABLE":true,
        "JVX_USE_PART_ALSA": true,
        "JVX_USE_PART_PAUDIO": true,
        "JVX_USE_PART_RS232": true,
        "JVX_USE_QT":true,
        "JVX_USE_QWT":true,
        "JVX_USE_PART_CORECONTROL":true,
        "JVX_USE_CONSOLE_APPS":true,
        "JVX_USE_PART_MATLAB": true,
        "JVX_COMPILE_GOD_HOST": true,
        "JVX_MATLAB_PROPERTY_GENERATOR":true,
        "JVX_USE_PART_WEBSERVER":true,
        "JVX_DEPLOY_EXAMPLES": true,
        "JVX_USE_BOOST":true,
        "JVX_USE_EIGEN":true,
        "JVX_DEPLOY_LIBRARY_DSP_MATLAB":true,
         "JVX_INCLUDE_EBUR128": true,
         "JVX_USE_VST":true, 
         "SMTG_CREATE_PLUGIN_LINK": false, 
         "JVX_USE_LIBMYSOFA": true, 
         "LIBMYSOFA_BUILD_TESTS": false,
         "JVX_USE_HOA_CIRC_ARRAY": false,
         "QT_INSTALL_PATH": "/home/hauke/develop/install/Qt5.13.2/5.13.2/gcc_64" 
    }
}
```

If the code shall be compiled in VS code, it is a good idea to clean the cache and the previous build artefacts from the ``build`` folder by running 

```
./compiled.sh clean
```

![Bildschirmfoto vom 2023-02-02 14-25-49](https://user-images.githubusercontent.com/90890203/216337255-255555d2-3087-42e8-8786-fdd2a2008f1b.png)

at first followed by triggering the build in Visual Studio Code,

![Bildschirmfoto vom 2023-02-02 14-27-04](https://user-images.githubusercontent.com/90890203/216337647-9b097bd7-ccec-4df5-8fc4-95bee3d0aadd.png)

When using Visual Studio Code as the debugging environment, a lauch file must be created. The content in that case looks as follows:

```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "(gdb) Starten",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/../build/release/runtime/bin/jvxMixMatrix",
            "args": ["--jvxdir", "jvxComponents", "--config", "jvxMixMatrix.jvx", "--textlog", "--verbose_dll", "--textloglev",  "10"],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}/../build/release/runtime",
            "environment": [
                {
                    "name": "LD_LIBRARY_PATH",
                    "value": "./bin/:/home/hauke/develop/install/Qt5.13.2/5.13.2/gcc_64/lib:$LD_LIBRARY_PATH"}],
            "externalConsole": false,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Automatische Strukturierung und Einrückung für \"gdb\" aktivieren",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```
The ``settings.json`` file contains all information to specify

1) the executable in entry ``program``,
2) the arguments in entry ``args``,
3) the LD_LIBRARY_PATH settings in entry ``environment``.

The ``compiled.sh``, the ``settings.json`` and ``launch.json`` can be found in the ``build-scripts`` folder of the AudYoFlo repository.







