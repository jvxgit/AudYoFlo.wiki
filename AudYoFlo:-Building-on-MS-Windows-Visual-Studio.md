On MS Windows to build AudYoFlo with Visual Studio the following pre-installations should be available:

1) QT Version 5 (e.g. 5.17)
2) Git bash (which you probably have installed since you work with Github)
3) Visual Studio 2022

QT Version 5 typicall requires to download and build QT from source. We focus on version 5 since version 6 did not yet have the status required to provide all required functions that QT Version 5 does.

Optionally, Matlab and Python components can be involved:

1) Matlab Version 2017 or higher
2) Python Version 3.10 or higher

# Preparing the build

To start working with jvxgit, at first, we open the git bash as a (simple) Linux command interpreter. There, we create a folder where we locate the repository afterwards, e.g., jvxgit, and finally, we obtain the main AudYoFlo repository by running the corresponding git command:

```
mkdir jvxgit
cd jvxgit
git clone https://github.com/jvxgit/AudYoFlo.git
```

![grafik](https://user-images.githubusercontent.com/90890203/215429435-5bfa55cf-a590-4249-89dc-2c7784fd9e8f.png)

Next, we create a folder right next to the repository folder AudYoFlo:

![grafik](https://user-images.githubusercontent.com/90890203/215429665-79fa44ea-bbd3-41f0-b87e-a2a16ca6a7b5.png)

Then, we copy the file ``<AudYoFlo>/build-scripts/windows/debug/rt--sdk/compiled.bat`` to the newly created build folder,

![grafik](https://user-images.githubusercontent.com/90890203/215429980-5faffeb1-d1d3-4122-b170-25d716afd369.png)

The folder ``<AudYoFlo>`` in that context represents the main folder of the checked out repository.

# Adapting the build script and running the cmake command

In the build script, the local installations must be cross-referenced. Also, compile options can be set:

![grafik](https://user-images.githubusercontent.com/90890203/215437471-3bda41e8-4645-4bd2-be74-136c49f12433.png)

We need to specify the location of the checked-out AudYoFlo repository in the variable ``JVX_SRC_PATH``. Then, some other directories must be provdied.

Then, we open a Visual Studio command shell, change to the build folder. 

![grafik](https://user-images.githubusercontent.com/90890203/215438562-9faf95c6-1375-4a17-be54-f136816c5b94.png)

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

## Building the code generation tools

At first we need to build the code generation tools. we do so by running the command

```
compiled.bat rt-bt
```
![grafik](https://user-images.githubusercontent.com/90890203/215439383-7dc0aa66-08c3-429e-bda5-8842b87f1bd3.png)

Building the code generation tools is only necessary if something changed in the fundamentals of the code generation tools. If nothing has changed, the build tools typically will hbe built only once and stay as they are for a longer time.

## Preparing the build of the main system

Next, we need to clear the cmake cache and run the main cmake step. We do so by running

```
compiled.bat cc && compiled.bat rt
```

During this step, the downloads of the involved third-party repositories will be done. These steps are required only at the very first time and therefore will not be required anytime later than the very first build.

Once finished successfully, the output in the build console looks as follows:

![grafik](https://user-images.githubusercontent.com/90890203/215441874-7a325f16-ea39-4a26-a9fe-ea89a4d8a4c9.png)

## Building the main system

In the last step, we can open the create Visual studio solution which is located in the build folder:

![grafik](https://user-images.githubusercontent.com/90890203/215442220-47eaef3b-c194-464c-89d5-c1e6fa5b3b65.png)

Once open in Visual studio, we select the ``INSTALL`` target and trigger the build:

![grafik](https://user-images.githubusercontent.com/90890203/215442473-e2a7423d-5282-4c1a-b985-7528db0105a5.png)

The build takes some time and should be all done with the following output after a while:

![grafik](https://user-images.githubusercontent.com/90890203/215447094-41c5ea56-17b5-4897-a30f-4eaca9aa3342.png)

The output from the build are finally located in the folder `<build>/release/runtime` where `<build>` is the build folder as mentioned before.

![grafik](https://user-images.githubusercontent.com/90890203/215447329-1829ce13-2b2f-4de7-aed1-6b55f2568b29.png)

# Building the SDK

Once the runtime has been built we may build the SDK in the next step. For this purpose, we turn back to the Visual Studio build terminal and run the command sequence 

```
compiled.bat cc && compiled.bat sdk-bt && compiled.bat cc && compiled.bat sdk
```

![grafik](https://user-images.githubusercontent.com/90890203/215448063-416342a5-fd22-4566-93cf-de6bfe25e376.png)

This builds the code generation tools for the SDK as well as all required SDK components. Note that the SDK build involves Ninja rather than Visual Studio:

![grafik](https://user-images.githubusercontent.com/90890203/215448621-16ee4b85-279e-409c-b32d-ab805d7d804d.png)

![grafik](https://user-images.githubusercontent.com/90890203/215451198-def1760c-4d85-439d-bb9e-050eb8fc2fd0.png)

Once the build has been completed, we find the content of a functional SDK as the three subfolders

- `sdk`
- `runtime`
- `tools`
- `jvx_install_version.txt`

in the `release` folder:

![grafik](https://user-images.githubusercontent.com/90890203/215451281-2e2f9e9b-315e-4892-912e-44471895aaad.png)

[Back](https://github.com/jvxgit/AudYoFlo/wiki/AudYoFlo%3A-Getting-Started)





