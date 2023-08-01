An in-place audionode is one that processes input audio data into output audio data. The term ``in-place`` indicates that the input data format is identical to that of the output data. Therefore, the processing may operate on the output buffers directly since input and output data buffers may be identical. Note, however, that even though foreseen as an in-place processor, it may be the case that input and output buffers are **not** identical buffers - e.g., if the node is operated in a multithreaded, pipelined environment.

In this section, we will start to add a signal processing node which we will then configure to become an audio node. We will then add a C library to realize the core algorthm.

# Create the Signal Processing Audio Node
At first, we will create and involve a signal processing audio node. This implies multiple steps to be described in this chapter.

## Getting Started with the Audio Node: Copy Example Code

There is a base class which acts as a template for in-place components: class ``CjvxBareNode1io``. We start the development of a new component by creating a project which exposes a component. We can do so by copying the example code from 

```
sources/jvxComponents/jvxSignalProcessingNodes/templates/jvxSpNSimpleZeroCopy
```

to the desired location of our new component:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/0f96ccb3-2b58-4e93-a995-405709072a65)

Then, we change the name of the folder and the project to yield the new project denoted as ``ayfAuNCTC`` in this example:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/8e333209-2bd6-4fcb-9e85-300d6ddcb7b9)

Then, we need to involve the new project to become part of our cmake build tree. In the example, the project ``ayfbinrender`` of which the new component shall become part of, has a project specific ``CMakeLists.txt`` file which we need to edit at the following location:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/2ef3bf06-7370-4c67-8de4-5c93f7a37e11)

Finally, our new project must get a unique name. We therefore open the local ``CMakeLists.txt`` file to edit the project name:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/eb1ff44e-955d-49a3-b1af-12c104d9d0d8)

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/9a8329b6-8dd1-49e4-9ea8-c52f1ef29d47)

We can still keep the original names of the involved source files for now and then run the main cmake configuration step:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/47781f84-84f1-47f7-9066-9a2204013f3a)

If this step was succesful, the compile-script run will be terminated normally:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/f01349e5-1ce0-4c76-9ca1-4db774188a36)

Now, the new project is part of the build solution in Visual Studio:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/bea875a4-ba9a-46dc-8b25-581626bb0352)

## Editing the Source Code Filenames

In the next step, we need to adapt the filenames to match our new project. We can do this in Visual Studio, e.g.:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/c5c20348-d8a5-4244-b9e8-d735d1fbfaa8)

Also, we need to adapt the ``CMakeLists.txt`` file as follows:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/ba0d3084-0bf0-4658-b2fc-3ee98852f8d3)

Finally, we need to adapt the file ``componentEntry.cpp`` to make sure the modified filenames, the desired component type as well as the descriptor tags match our need,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/2a39e09a-5392-413b-aa56-3d7721049da9)

and the include statement in the file ``CayfAuNCTC.cpp`` to match the new filenames,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/8bef8916-06bb-4547-9c28-fe534b588cc4)



Then, we need to re-run the cmake build command for the latest modifications to take effect.






 The latter is required to 

