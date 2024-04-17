In the latest release of AudYoFlo, we added support for ORC optimization toolchain as known from GStreamer. In AudYoFlo, we need to download and install the ORC tools within the cmake configuration phase.

The option to use the ORC in AudYoFlo that needs to be specified in cmake is

```
JVX_USE_ORC
```

which we may add to the compile script `compiled.bat`, e.g.,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/dc68b4aa-f4b8-4ee6-86e4-054b776dcc41)

When activating this option, we can observe the ORCC installation with the optimization options displayed on the console,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/b48cf318-2834-4112-8750-7cff80d1d611)

In our starter project, we need to add an ORC definition file, run the code generation and involve the generated code in the C library. 

# ORC Processing Definition

The definition of the ORC processing code is provided in file 

```
AudYoFlo/sources/sub-projects/ayfstarter/sources/Libraries/ayfstarterlib/src/volume.orc
```

[back](https://github.com/jvxgit/AudYoFlo/wiki/AudYoFlo%3A-Tutorial-I%3A-Creating-a-new-audio-node-component)
