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
- `volume_orc_double`: Multiplication of values with parameter `volume` in `double` format
- `volume_orc_float`: Multiplication of values with parameter `volume` in `float` format

More information on the purpose of the ORC code is available [here](https://gstreamer.pages.freedesktop.org/orc/docs/latest/orc-tutorial.html).

# Involving ORC Code Generation

The newly created file `volume.orc` needs to be involved to run the code generation in our `ayfStarterLib` library. To do so, we need to add the orc file in the local CMakeLists.txt file,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/3694efca-9a21-44d3-8828-eed5d93f0918)

At (1), we add the ORC definition file, at (2), the ORC library and header search path is added,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/4d3201fb-bfa7-4177-9cb8-bd5c9ed41e7d)

 

[back](https://github.com/jvxgit/AudYoFlo/wiki/AudYoFlo%3A-Tutorial-I%3A-Creating-a-new-audio-node-component)
