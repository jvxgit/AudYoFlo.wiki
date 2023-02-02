Building in Linux is all console based. Note that more details about the build of the AudYoFlo enviroment are listed at [[AudYoFlo: Building on MS Windows Visual Studio]].

Some prerequisites are required which can be installed by the following command:

```
sudo apt-get install build-essential libgl1-mesa-dev libglew-dev libsdl2-dev libsdl2-image-dev libglm-dev libfreetype6-dev freeglut3-dev libxmu-dev flex bison cmake portaudio19-dev libsndfile1-dev libfftw3-3 libfftw3-dev alsa-utils libasound2-dev octave liboctave-dev libboost-dev libeigen3-dev libopencv-dev python-opencv libpcap-dev ninja-build

```

Also, QT, version 5, must be configured and installed. In the case of the example system. QT is located at 

```
/home/hauke/develop/install/Qt5.13.2/5.13.2/gcc_64
```

Once this is done we can checkout the AudYoFlo repository. At first, however, we create a folder where we will locate the project.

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


The shown option can be 

The output shows

When in Visual Studio Code, we need to setup the cmake settings. This is done in file ``settings.json``. 





