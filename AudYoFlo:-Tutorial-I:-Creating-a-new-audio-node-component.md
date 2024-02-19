In this tutorial, we will demonstrate how to create a new audio node algorithm component. The tutorial will be described based on the sub-project '''ayfstarter''' which can be found at [this location](https://github.com/jvxgit/AudYoFlo/tree/master/sources/sub-projects/jvx-myNewProject).

# Pre-requisites

Let us at first find out what a sub-project is: Typically, a sub-project is more than just an audio node: it combines an audio node, a signal processing library, a Matlab library and a QT based test application that drives the algorithm in real-time. The involved source code of the sub-project only contains _relevant_ code files that involve the pre-compiled AudYoFlo libraries. Therefore, only a small set of code lines is required to start off right away when diving into AudYoFlo.

We will create a very simple sub-project and, from here, extend the functionality step-by-step to discover the opportunities a developer has.
All steps involved in the remainder of this document will be linked to a specific version of the source code. 

# Step I: Getting Started
At the beginning, we will start by reviewing the files which are there to start with the project right away. Typically, the first version of a sub-project contains:

1) An implementation of the audio node and
2) a simple test application to run the algorithm in real-time.

A sub-project is typically located in the folder `sub-projects` which is located in the sources folder of the `AudYoFlo` project:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/b7b09347-e5b7-41b6-9763-5a5639f3f29e)
 
For this tutorial, we involve the sub-project `ayfstarter`. In this case, the `ayfstarter` project is part of the `AudYoFlo` repository. However, other sub-projects may be checked out to be part of the `sub-projects` folder. The repository comprises the following sb folder and files:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/73768756-9dd1-4557-83ff-584d6a5f1d86)

In the folder, we find a `CMakeLists.txt` file as the entry for a sub-project build as well as the files `.jvxprj.audio` and `.pass.default`. These three files are used by the build system to provide meta-information regarding the build:

1) `CMakeLists.txt`: Main entry cmake build file.
2) `.jvxprj.audio`: Activate build of the sub-project. If the file is not present the sub-project will not be involved.
3) `.pass.default`: Hint for the build system to define the build order of the sub projects. If a sub-project depends on another sub-project, the dependency during build can be organized by associating the build run for this sub-project. In the example, the `default` pass is the first build run
which is the best choice for a project without any dependency.

In addition to the files, there are two folders of which the `source` folder is currently of greater interest.

In the folder, there are two sub folders

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/729fd095-89dc-4792-8f40-564e10155428)

The sub folder `Applications` contains the source code files for the build of the qt based applications whereas the 'Components' folder contains the audio node.

When running the cmake based build step, the mentioned projects show up in Visual Studio in VS sub folders of the overall project:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/7d5872c2-05da-471a-b923-afeec0ac4391)

## The Applications: `ayfStarterQt` and `ayfStarterWeb`

AT the very first beginning, there are the two apps `ayfStarterQt` and `ayfStarterWeb` without any specific functionality. We can run these apps and we can also input/output audio. However, in the current version, only talkthrough is possible,

### The Application `ayfStarterQt`

When starting the `ayfStarterQt` application, a graphical user interface is opened. However, at this moment, it contains only an empty UI:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/46f040e9-0089-418c-8c89-6a6de44d39e5)

By choosing the option `Configuration` -> Òpen Audio Configuration` the dialog to open an audio device is started:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/c2d462f0-d3ea-45bc-8564-93e1cf14c314)

Here, we can choose a technology and a device to operate for real-time processing. We may choose a wav file source to run in a non-duplex manner for the first tests:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/0bdd8806-6b5f-48d7-a5fc-12b11df301c1)

### The Application `ayfStarterWeb`
When starting the `ayfStarterWeb` application, a console window will be shown:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/f5471600-a707-4852-99d5-15171ff29f59)

Proper functionality should be reviewd by typing 
```
show(system)
```

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/99387c88-3946-4cb2-8efd-09bc4b3d9aa9)

## Functionality: Talkthrough with no real-time interaction

In both cases, the applications can be used to realize a simple talkthrough. That is, the functionality is to simply output the signal that was received on the input:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/2c7f0d1b-cbba-401c-8798-157788a8f984)

## The Audio Node Implementation

The audio node is realized in the subfolder `ayfstarter/sources/Components/AudioNodes/ayfAuNStarter`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/53d09aa7-6b85-4c32-805a-2ec1d312ab9d)

The `ayfAuNStarter` audio node realizes class `CayfAuNStarter` which is then available in the `AudYoFlo` system to be selected as processing component. The class is kept rather simple and can be found in file `src/CayfAuNStarter.h`: 

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/01bddfc3-9f0c-423b-95e0-a47725b4b5fc)

It is derived either from the class `CjvxBareNode1ioRearrange` (out-of-place processing) or the class `CjvxBareNode1io` (in-place-processing with zero-copy) - depending on the desired use-case. In file `target/componentEntry.cpp` the library entry is defined based on the definition of view simple defines:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/3b5675d8-0adb-4a3b-acfb-07441ec93d61)

Also, the implementation of our class `CayfAuNStarter` is rather simple as only constructor and destructor are required. The source code can be found in file `src/CayfAuNStarter.cpp`:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/a4abb7d5-91f4-4bea-95bd-5eaf29e08070)

### Functionality

Our class `CayfAuNStarter` is a component in the context of a full audio host implementation in AudYoFlo. It is driven by the host such that it receives input audio data on a frame-by-frame basis and forwards the data towards the output. While passing through the processing core, our component `ayfAuNStarter` gets access to the passed data. However, in the current state of implementation, the input data is not changed.









