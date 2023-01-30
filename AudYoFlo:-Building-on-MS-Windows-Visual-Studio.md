On MS Windows to build AudYoFlo with Visual Studio the following pre-installations should be available:

1) QT Version 5 (e.g. 5.17)
2) Python Version 3.11 or higher
3) Git bash (which you probably have installed since you work with Github)
4) Visual Studio 2022

QT Version 5 typicall requires to download and build QT from source. We focus on version 5 since version 6 did not yet have the status required to provide all required functions that QT Version 5 does.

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


