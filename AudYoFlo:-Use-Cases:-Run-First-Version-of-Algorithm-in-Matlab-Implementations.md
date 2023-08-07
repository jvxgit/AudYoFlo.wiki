The ayf Matlab host is a specific host that is operated from within Matlab. It provides the function to process wav files or other audio data to produce from an input signal an output signal. On the way towards the output data, a signal processing algorithm is applied. This algorithm may be implemented in Matlab code as well as in C/C++ code and may be a new approach for any problem which still has to be investigated in different development phases. In this context, the Matlab host is the right tool to use as it supports all development stages, from the first tests all the road to the real-time implementation in C/C++ that may be operated in a standalone host.

The Matlab host itself is a common piece of software that can be used for every new algorithm. When building the runtime of jvxrt, the Matlab host will popup in the runtime folder and can be started within the Matlab environment for every kind of algorithm. The algorithm is selected in a combobox and is loaded dynamically as a DLL,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/9e5a55ce-1a9e-4b40-b2dd-a90e6a452d6b)

If the algorithm is operated in the development phase, the Matlab code based implementation is not part of the runtime folder. Instead, it is located in the project folder. During the cmake based build of jvxrt, the C/C++ of the algorithm is compiled into the DLL but the Matlab code part should resist and edited within the corresponding project folder.

In order to allow this distribution of executable and source code at different locations, in jvxrt, a link is created in the runtime to allow to link the project specific functions into the runtime environment. The result of this linkage can be reviewed in the following Figure where the Matlab host and all common functions are part of the Matlab Runtime Environment whereas the Matlab functions are part of the Project Specific Implementation (Func1(), Func2(), Func3().

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/2f5bea5f-4023-4318-ac59-67215bdd8fc9)

## Matlab Boot Process & Project References

In order to link the project specific parts to the Matlab runtime, during the boot process of the Matlab host, a specific function is called to add entries to the Matlab path. For this purpose at least a single function in the file `jvx_init_callback.m` is called. This file is supposed to be the only project file which must be installed to the runtime environment. Once the function was called, all project specific functions can be found due to the modified path in Matlab.

The principle to all the function in file `jvx_init_callback.m` during the boot process is shown in the following figure:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/316d5fb5-d73f-4377-94f0-8382f6a380b8)

## Callbacks when Processing Audio Data

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/1815b2ce-f8b4-4ea0-9163-8f6032b837f0)

## Preparation of the Code

The ayf Matlab host allows to drive C/C++ code to be driven by data provided in Matlab. However, it also allows to mix Matlab and C/C++ code. The most common use-case is to run a C/C++ project (a dll) from within Matlab but to invoke the processing within Matlab. This principle is depicted in the following diagram.

For the proper functionality, some extensions must be made to the project. All example code demonstrations are based on a very simple example project denoted as ayfAuNMatlab found at location

`<ayf-templates>/repos/jvxrt-submodules/audio/sources/jvxComponents/jvxAudioNodes`

in the repository file hierarchie.

### Files in the project folder

The project contains the following subfolders:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/623f1eaf-505a-4406-9b20-bca077551d51)

The C/C++-code is located in folders `src` and `target`. The pcg files for property exposure and the mcg files for Matlab function exposure are located in folder `codeGen`. The project itself and all build related aspects are given in the local `CMakeList.txt` file. The two folders `matlab-in` and `matlab-local` contain some functions in files to be described later. In folder scripts, a template for the generation of a Matlab startup script is located.

### Creating two versions of the algorithm

At first we review the `CMakeList.txt` file which defines all project configurations of the C/C++ code and other generated files. Principally, this file follows the same principle as all other `CMakeList.txt` files. However, it defines an additional target which is particularly suited for Matlab interaction:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/c80215fb-73f2-436c-8fc5-0be9494dcdfe)

The second project has the same name as the original project with a "m" following. The commands have the following meaning:

* `LOCAL_START_SCRIPT_MATLAB`: If this is specified, a start script is generated from the template given at

  `${CMAKE_CURRENT_SOURCE_DIR}/scripts/${JVX_OS}/start_mat`
* `JVX_INSTALL_MATLAB_MINIMAL_FRAMEWORK`: If this is active,, the content from the folder `matlab_in` is used to generate a file which will be included in the Matlab boot process to create some local links.
* An additional source code file `${CMAKE_CURRENT_SOURCE_DIR}/src/CayfAuNMatlab_matlab.cpp` is added to deal with all Matlab interfacing.
* The command `JVX_ACTIVATE_VERSION_MATLAB(${PROJECT_NAME} JVX_EXTERNAL_CALL_ENABLED)` activates the additional Matlab project and defines the pre-processor define `JVX_EXTERNAL_CALL_ENABLED`,

Once the project is built, two projects will be configured denoted as

`ayfAuNMatlab`

and

`ayfAuNMatlabm,`

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/a9003ac2-bc3e-4c7b-801c-f8129d4d9dc3)

Once the install target has been run, there is a start-script in the build directory,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/a66fe867-7355-4af0-8aac-934cfbf8a761)

By double-clicking that script, Matlab will be started and displays the next steps to start the processing host.

### Add Matlab interaction code

The functions to interact with Matlab are encapsulated in the dedicated class `CjvxMexCalls` which the main component in this project can be derived from:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/d14549bd-8cca-4863-9062-0cc41f36cbd1)

The member functions of this class must then be invoked in the state switching function implementations

* select
* unselect
* activate
* deactivate
* prepare
* postprocess

If an implementation of any of the functions already exists, you can just add the corresponding function call:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/4f045678-9d81-4120-8bcb-bc3901b56da7)

If the function does NOT exist in the class, there are macros defined to realize the required functions:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/005f2369-dea9-49d0-9a92-c10817ec0589)

With these functions, the class can be opened in the Matlab host and selected as follows:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/96e701b6-bc5b-4004-8d5d-03ea1a631449)

The host can be started and used for audio processing now. However, there still is an error:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/6d51dbb1-9cf3-4df7-9c88-b6881e49e7d3)

The reason for this error is that we have not setup a processing callback yet. The environment to involve the processing callbacks is realized as follows:

1. A call to start processing can be implemented by calling the two function `CjvxMexCalls::prepare_sender_to_receiver` and `CjvxMexCalls::prepare_complete_receiver_to_sender` within the context of the `prepare_connect_icon` member function.

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/be0ea6a0-462e-4aba-88ad-1bad3576740e)

2. A call to stop processing can be implemented by calling the two functions `CjvxMexCalls::before_postprocess_receiver_to_sender` and `CjvxMexCalls::postprocess_sender_to_receiver` within the context of the member function `postprocess_connect_icon`.

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/82b326a1-e004-45bf-8af0-d31e4989238b)

3. A call to actually process an input buffer is realized in the core processing function. \

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/ba454a84-0081-43d8-aedd-dafe0e7394f5)
   
There are options that may influence how the processing buffer is involved which are evaluated right before the call:\
   a) The call to `is_extcall_reference_present` returns a bool if the external call reference is present. It is typically present if the algorithm is called in a debug call context being part of the Matlab host.\
   b) The other option is obtained by calling the function `is_matlab_processing_engaged` and is linked to the selection of "Engage Matlab" in the Matlab host UI. An execution of the code fragments in Matlab may only happen if the checkbox is active.\
![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/b727c496-519a-44f1-8842-43dd565ad7b7)









