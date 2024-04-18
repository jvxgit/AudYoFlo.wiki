In the latest release of AudYoFlo, we added support for ORC optimization toolchain as known from GStreamer. In AudYoFlo, we need to download and install the ORC tools within the cmake configuration phase.

The option to use the ORC in AudYoFlo that needs to be specified in cmake is

```
JVX_USE_ORC
```

which we may add to the compile script `compiled.bat`, e.g.,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/dc68b4aa-f4b8-4ee6-86e4-054b776dcc41)

When activating this option, we can observe the ORCC installation with the optimization options displayed on the console,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/b48cf318-2834-4112-8750-7cff80d1d611)

Regarding our starter project, the ORC processing will become part of the `ayfStarterLib` located in folder 

```
AudYoFlo/sources/sub-projects/ayfstarter/sources/Libraries/ayfstarterlib
```

Here, we need to add an ORC definition file, run the code generation, involve the generated code in the C library and add the underlying ORC library to our project. 

# ORC Processing Definition

The definition of the ORC processing code is provided in file `volume.orc`,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/11a1f5ad-a794-4fd0-b837-622e66f97a39)

The code defined here shall speedup the multiplication of the input signals with a volume level. Therefore, the problem needs to be stripped down to a vector multiplication in which each element of the vector is multiplied with a floating point value. The code is defined as follows:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/38da6e6f-93af-4611-851b-96cb88158724)

Four versions of the code are defined,

- `volume_orc_double_ip`: Multiplication of values with parameter `volume` in `double` format - in-place processing, that is, the data is taken from a buffer and stored it back to the buffer afterwards.
- `volume_orc_float_ip`: Multiplication of values with parameter `volume` in `float` format - in-place processing, that is, the data is taken from a buffer and stored it back to the buffer afterwards.
- `volume_orc_double`: Multiplication of values with parameter `volume` in `double` format - out-of-place processing, that is, the data is taken from one buffer and stored in another buffer afterwards.
- `volume_orc_float`: Multiplication of values with parameter `volume` in `float` format - out-of-place processing, that is, the data is taken from one buffer and stored in another buffer afterwards.

More information on the purpose of the ORC code is available [here](https://gstreamer.pages.freedesktop.org/orc/docs/latest/orc-tutorial.html).

# Involving ORC Code Generation

The newly created file `volume.orc` needs to be involved to run the code generation in our `ayfStarterLib` library. To do so, we need to add the orc file in the local `CMakeLists.txt` file,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/3694efca-9a21-44d3-8828-eed5d93f0918)

At (1), we add the ORC definition file, at (2), the ORC library and header search path is added.

# Code Generation Output

Once the cmake build process was completed, the ORC code can be found in files `volume.orc.c` and `volume.orc.h` which are directly added to the solution,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/8e991839-c1d7-42bf-81de-89fcb30300a0)

Four functions are available in the header file corresponding to the definition in the file `volume.orc`,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/15467369-74fa-469f-8f9d-18c9ffb559ff)

These files expect one or two pointer arguments - one for in-place operation and two for out-of-place processing.

# Involving the Generated Code

In order to involve the generated code, the core processing function is adapted. At first, in order to allow optimized and non-optimized code to be chosen during runtime, we add a property that can be modified in file `ayfstarterlib.h`,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/72de678a-9d71-4047-888b-ab71a91efa8c)

In the c-code, we allow two signal processing paths, depending on the new property,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/e4f8c85d-8dd6-431b-8701-4bd804bf39eb)

# Involving the ORC Library

The generated code of the ORC code generator involves functions taken from the ORC library. This library was added to the `CMakeLists.txt` file as shown previously. We can check the linked library in the properties of the project `ayfAuNStarter` - the audio node compiled for runtime load,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/0fde0c71-e5f2-4f11-a6f1-acb80a930916)

The library is specified in the `CMakeLists.txt` file in the project `ayfstarterlib` and is propagated to the executables and dynamic library projects by cmake within the build process.

# Options for ORC

When running code with ORC, we may use environment variables to control the behavior:

- Option `ORC_DEBUG=<value>`: Set the debug output level, from 0 to something.
- Option `ORC_BACKEND=<str>`: Specify used backend with <str> as the name. The default seems to be a good option, e.g., using `MMX` did not work as an error was reported when running with debug options:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/e04a1282-d219-4f55-a037-adfd26c7079e)

# Backup Function

The ORC tool generates code for optimized execution of the core processing task. However, if the micro compile fails, there is always a backup function to realize the desired code without optimization. 

[Commit ID #215db80b5a991c66c35f52692c284a61635d2c5c](https://github.com/jvxgit/AudYoFlo/commit/215db80b5a991c66c35f52692c284a61635d2c5c)

# Pre-initialization of ORC Environment

The ORC compiler and library functions are initialized whenever using them for the first time. That may yield a call to the ORC allocation functions in the real-time processing loop - which is not a good choice.

In the latest version of this tutorial, a pre-run of the ORC code is executed in the algorithm prepare function right before processing is started in file,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/cae812e5-31ca-45cd-a794-c0c7b6e29c13)

As soon as frames arrive, the ORC code environment is fully setup, any real-time glitches do not occur. Note that the ORC code can only be initialized once during the lifetime of the process since the ORC private data is stored in a static variable in the generated functions.

# Selecting the Backend and Debug Output by Property

The mechanism to provide runtime configurations via environment variable can be extended to allow for runtime specifications for ORC.
Therefore, the following properties are defined in file `ayfstarterlib.pcgf`,

- `runorc`: Bool property to activate ORC processing,
- `orcBackendIp`: String property to specify the ORC backend for in-place processing,
- `orcBackendOp`: String property to specify the ORC backend for out-of-place processing,
- `orcDebugLevel`: String propert to declare ORC debug level.

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/ddccbcb4-1ba5-4583-879c-b8c52a53e813)

In the code, the string tokens are simply used to modify the environment variables prior to actually starting the ORC code. Note that the backend engine can only be set once right before starting processing for the first time as the ORC compilation is involved always at the beginning of processing.

[Commit ID #44357c5ead444fad1a7ed00d4db7102731cf2c46](https://github.com/jvxgit/AudYoFlo/commit/44357c5ead444fad1a7ed00d4db7102731cf2c46)

[back](https://github.com/jvxgit/AudYoFlo/wiki/AudYoFlo%3A-Tutorial-I%3A-Creating-a-new-audio-node-component)

