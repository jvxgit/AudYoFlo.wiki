In this chapter, the transformation of a simple algorithm into a Matlab full feature algorithm development implementation shall be demonstrated. The example is based on the project `ayfctc` which contains the audio node `ayfAuNCTC`.

We start this demonstration in a moment where the new algorithm has not functional specific implementation yet but involves only an in-place audio processing algorithm in class 

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/b7a316ab-c279-4148-b3f5-1805a97435b0)

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/eb920c19-97ce-4721-9f8f-c8e6768ec34d)

In order to extend our algorithm to run in the Matlab host, we refer to the project ayfAuNMatlab,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/a5567a75-e6aa-4685-aac2-89175cb17a05)

which is also the basis for the explanations in [the Wiki](https://github.com/jvxgit/AudYoFlo/wiki/AudYoFlo:-Use-Cases:-Run-First-Version-of-Algorithm-in-Matlab-Implementations). 

## Step I: Move Component into a Namespace

Our new algorithm component has a rather simple `CMakeLists.txt` build definition:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/9f1ba9f6-2c7e-4d33-a0ee-859cf6422887)

There is no hint to add any kind of Matlab support. 

At first, we need to define a project namespace for our new class to prevent any duplicate symbols when linking statically:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/c56e56f9-8c4f-4ab1-9aa7-f686fd38c4ef)

and in the `CMakeLists.txt` file

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/06c8d2f3-1742-42ed-92a2-9004a665f5dc)





