On MS Windows to build AudYoFlo with Visual Studio the following pre-installations should be available:

1) Visual Studio 2022
2) Git bash 
3) MSYS2

The required installations are described [here](https://github.com/jvxgit/AudYoFlo/wiki/AudYoFlo%3A-Setting-up-MS-Windows-Visual-Studio).
Optionally, Matlab and/or Octave as well as Python can be involved:

1) Matlab Version 2017 or higher
2) Python Version 3.10 or higher

In AudYoFlo, two different Build targets exist:

- The _runtime_ (RT) target: This target comprises all executables and outputs the folder `runtime` in which all executables will be available for direct use once the build process has been completed.
- The _software development kit_ (SDK) target: This target comprises all libraries and outputs folder `sdk` in which all libraries are available to be used by external applications. For example, the Flutter UIs are typically linked against the AudYoFlo SDK to simplify the process of building.

A helper script exists in the following denoted as `compiled.bat` which allows to configure the build environment for RT as well as for SDK builds.

# Step I: Preparing the Build

To start working with AudYoFlo, at first, we open the Git Bash as a (simple) Linux command interpreter. There, we create a folder where we locate the repository afterwards (e.g., `C:\\develop` aka `/c/develop`). In that folder, finally, we obtain the main AudYoFlo repository by running the corresponding git command:

```
cd /c/develop
git clone https://github.com/jvxgit/AudYoFlo.git
```

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/091ac0d5-8d5a-40f5-87e6-6aae3c64873c)

Next, we change to the `AudYoFlo` folder and create a `build` folder. In the last step, we copy a `compiled.bat` script to our new `build` folder:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/914a7538-a34d-496d-bd73-a179c4e242f6)

We identify the `compiled.bat` script in the file browser:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/44e4602d-db27-47ce-ac7d-9455ef2aaf5f)

# Step II: Adapting the build script and running the cmake command

In the next step, we need to configure the build script. Let us review `compiled-bat` at first:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/f3a59dc3-24b2-4eda-96bd-d4dd26f7df4c)

Here, we need to reference the root of the AudYoFlo source folder for the following cmake build process,

```
set JVX_SRC_PATH=%CD%\..
```

Then, some cross references need to be set:

- `QT_PATH_64`: Path to the folder containing the QT Ui toolkit. This entry typically is `%JVX_SRC_PATH%\sources\jvxLibraries\third_party\web\qt\qt\5.15.2\msvc2019_64` since QT is downloaded on the first build.
- `FLUTTER_SDK_PATH`: Path to contain the Flutter code. This entry typically is `%JVX_SRC_PATH%\sources\jvxLibraries\third_party\web\flutter\flutter-3.7.4` since flutter is downloaded on the first build.
- `MATLAB_PATH_64`: Path to a Matlab installation, e.g., `C:\Program Files\MATLAB\R2020a`
- `PYTHON64_PATH`: Path to a local python installation, e.g., `C:\Users\binaurics\AppData\Local\Programs\Python\Python311
- `PYBIND_PATH`: Path to link the python-c-integration `pybind`, e.g., `%PYTHON64_PATH%\Lib\site-packages\pybind11\share\cmake\pybind11`

Then, a section follows to define most of the system options,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/8ef26cec-d2a6-4939-8dca-78f938cd1ac3)

With this configuration file, we start a Visual Studio command shell and change to the build folder,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/96e45795-3b1e-42a6-a4a1-b279b6ce81cd)

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/7296fbc6-dbfc-4b02-8de5-5f83df98c2ba)

Finally, we start the two-step build process. During the build process all involved third-party librar are downloaded and pre-build on the very first run. 

**!! As a result, the very first build always takes a longer time !!**

The two-step build process combines the following phases:

## Phase I: Configuration and Build of AudYoFlo Build-Tools

In the first phase, we start the build of the AudYoFlo code generation tools using the command

```
compiled.bat rt-bt
```

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/f25530d6-7ae6-4ecf-bd46-de49ed042e35)

This build phase takes only a short moment,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/51ff6f73-84e4-416b-9be5-d526b24fdae4)

## Phase II: Configuration of the AudYoFlo (Main) RT Build

In the second phase, the AudYoFlo system build is configured. During this phase, all remaining third-party libraries will be downloaded, compiled and installed for later references in the build process using command

```
compiled.bat cc
compiled.bat rt
```

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/b2f97583-9027-4a25-b0a9-b52a0fef30f2)

During this build phase, other processes are spawned, e.g., to download and build libraries such as ffmpeg in MSYS2.

## Phase III: Build of the AudYoFlo RT System

Once the configuration has been finished, we can double-click the solution `ayf_rt.sln` that has been created during the configuration process,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/600b0399-a55c-4d53-9ab1-44b7b28c3a65)

The double-click triggers to open Visual Studio. In there, we can start the build process by building the install target,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/90cabd60-a8f7-45d4-9bd1-5edc9659b8c6)

After a longer time, the build is completed with success,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/6f0ed69e-e360-4124-a237-e15c38ec8ce5)

# Step III: Configuration and Build of the AudYoFlo SDK

Once the build of the AudYoFlo RT has been successfully completed, the AudYoFlo SDK shall be built in the following. It is sometimes useful to build RT and SDK in different folders since every switch between RT and SDK requires a re-configuration of the solution which can be time consuming.
 
In the remainder of this section, we will reuse the given `build` folder to run the SDK build process. At this point, we turn back to the x64 Visual Studio build terminal and run the command sequence 

```
compiled.bat cc && compiled.bat sdk-bt && compiled.bat cc && compiled.bat sdk
```

![grafik](https://user-images.githubusercontent.com/90890203/215448063-416342a5-fd22-4566-93cf-de6bfe25e376.png)

This builds the code generation tools for the SDK as well as all required SDK components. Note that the SDK build involves Ninja rather than Visual Studio:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/27c45f3b-b585-45a4-b48f-446eefabdb83)


![grafik](https://user-images.githubusercontent.com/90890203/215448621-16ee4b85-279e-409c-b32d-ab805d7d804d.png)

![grafik](https://user-images.githubusercontent.com/90890203/215451198-def1760c-4d85-439d-bb9e-050eb8fc2fd0.png)

Once the build has been completed, we find the content of a functional SDK as the three subfolders

- `sdk`
- `runtime`
- `tools`
- `jvx_install_version.txt`

in the `release` folder:

![grafik](https://user-images.githubusercontent.com/90890203/215451281-2e2f9e9b-315e-4892-912e-44471895aaad.png)




## Download of sub repositories

Note that wunning the build command for the first time will trigger a download of the following repositories:

- VST - Virtual Studio Technology SDK from Steinberg - folder `<AudYoFlo>/sources/sub-projects/vst3sdk`
- Library jsmn - folder `<AudYoFlo>/sources/jvxLibraries/third_party/git/jsmn`
- Library civetweb - folder `E:\jvxgit\AudYoFlo\sources\jvxLibraries\third_party\git\civetweb`
- Library libmysofa - folder `<AudYoFlo>/sources/jvxLibraries/third_party/git/mysofa`
- Library ebur128 - folder `<AudYoFlo>/sources/jvxLibraries/third_party/git/ebur128`
- Library hash-lib - folder `<AudYoFlo>/sources/jvxLibraries/third_party/git/hash-lib`
- Library qwt - folder `<AudYoFlo>/sources/jvxLibraries/third_party/git/qwt`
- Library qcustomplot - folder `<AudYoFlo>/sources/jvxLibraries/third_party/web/qcustomplot`
- Library speex-dsp - folder `<AudYoFlo>/sources/jvxLibraries/third_party/git/speex-dsp`
- Library eaqual - folder `<AudYoFlo>/sources/jvxLibraries/third_party/git/eaqual`
- Library cminpack - folder `<AudYoFlo>/sources/jvxLibraries/third_party/git/cminpack`
- Library portaudio - folder `<AudYoFlo>/sources/jvxLibraries/third_party/git/portaudio`
- Library fftw - folder `<AudYoFlo>/sources/jvxLibraries/third_party/web/fftw`



[Back](https://github.com/jvxgit/AudYoFlo/wiki/AudYoFlo%3A-Getting-Started)





