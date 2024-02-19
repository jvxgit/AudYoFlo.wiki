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



