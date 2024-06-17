The AudYoFlo system can be built also for Webassembly to run in a webbrowser. This requires the Emspcripten SDk to be installed at first. In this chapter, we will demonstrate the build on a MS Windows PC.

# Installation of the EMSDK

For the installation, you need to obtain the SDk from here:

```
https://github.com/emscripten-core/emsdk.git
```

At first, we need to populate an SDK folder,

![grafik](https://user-images.githubusercontent.com/90890203/216995026-4a0ced40-90a0-4921-9dcf-f31909a33067.png)

git clone https://github.com/emscripten-core/emsdk.git

Then, we can check if the emsdk is ready to be used:

![grafik](https://user-images.githubusercontent.com/90890203/216995782-14804e4d-e97d-4bdc-b72c-70ec16218fbd.png)

Finally, we try to run an update of emsdk and finally end up with a gut pull:

![grafik](https://user-images.githubusercontent.com/90890203/216996375-63beb354-eb25-4284-82d5-984757c8ae90.png)

Now, we install and activate the emsdk tools by 

```
emsdk install latest
emsdk activate latest
```

![grafik](https://user-images.githubusercontent.com/90890203/216997349-588881dd-6903-4c78-bbaa-8b65e4fc8474.png)

![grafik](https://user-images.githubusercontent.com/90890203/216997956-fa3faf59-c817-4435-904e-24d2c1d0c431.png)

The emsdk is now ready to be used.

# Building AudYoFlo for Emscripten

Once the emsdk is ready we can use the Cmake based configuration and build process as described for Windows. Indeed, the Emscripten build is a specific variant of a cross compile process. At first, we start by creating a build output folder and copy the build script and module configuration file from ``<AudYoFlo>/build-scripts/webassembly/rt``,

![grafik](https://user-images.githubusercontent.com/90890203/216999541-f8e61c15-d991-4936-9c59-410475a20daa.png)

## Building the Build Tools

At first, we need to build the AudYoFlo build tools. On Windows, we start a Visual Studio command shell and run the command

```
compiled.bat rt-bt
```
![grafik](https://user-images.githubusercontent.com/90890203/217003393-61bb0c91-0192-4551-b18c-0ebe549a943f.png)

![grafik](https://user-images.githubusercontent.com/90890203/217004585-3af6dcc9-0753-4d90-8726-14266616cc22.png)

This step is a native compilation to allow running the AudYoFlo tools on the host PC during the next cross compile steps.

## Starting the Emscripten SDK build environment

Now, we need to switch the build environment by running the emsdk script,

```
c:\sdks\emsdk\emsdk_env.bat
```

![grafik](https://user-images.githubusercontent.com/90890203/217004832-c287f7cf-994e-4943-847c-6a6c9d188166.png)

## Building the AudYoFlo Source

Finally, we can run the compile script which now involves the Emscripten build process as usual:

```
compiled.bat cc && compiled.bat rt
```

![grafik](https://user-images.githubusercontent.com/90890203/217011869-0a3ae0d0-4a6f-44df-a45e-74d285d87b69.png)

Note that there is only one real project for AudYoFlo in a web browser at the moment in ``<AudYoFlo>/sources/wp-modules/simpletest``.

[Back](https://github.com/jvxgit/AudYoFlo/wiki/AudYoFlo%3A-Getting-Started)
