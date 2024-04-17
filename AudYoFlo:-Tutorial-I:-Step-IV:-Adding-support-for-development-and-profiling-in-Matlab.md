In this part of this tutorial, we will modify our algorithm node to be run and profiled in Matlab. In case development is ongoing, a Matlab port is a useful way to analyse possible algorithm problems and to realize and verify C ports of algorithmic modifications.

Starting point for this part of the tutorial is the latest version of the code in step III. We will modify the code and finalize step IV of our tutorial.

# Running the algorithm within the Matlab host

Given a full release of the AudYoFlo platform compiled with options for Matlab support, in the runtime release folder, there will be a generic start script denoted as `start-jvx-mat.bat`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/08a498f2-912b-45e3-a5c3-99c6e81bd7d2)

In order to procede, we can double-click on the start script to run Matlab,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/26330f7a-6bcd-41a1-b088-9c6baad27070)

When doing so, additional Matlab paths are added which are required to start the graphical Matlab host. Also, two optional _first commands_ are shown.

We start the host by using the second of the two options:

```
jvxHost('off-audio', '--config', 'C:\audyoflo\audio-win64\release\runtime/config.jvx', '--jvxdir', 'C:\audyoflo\audio-win64\release\runtime/jvxComponents');
```

## Using the Matlab offline host to involve algorithm

Once open, we can start to configure the host to involve our new algorithm:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/a30eac31-ca9c-470b-90e9-b7c8cf6c268e)

At first, we select the new algorithm component `AudYoFlo Starter Project`:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/08d307f2-618c-4a80-98f7-df196b20f4c9)

Then, we setup an input file source and some processing parameter:

1) Select a file source in field `Input Specification` - in this case we engage `wavs/music_stereo_48000Hz.wav`.
2) Setup two output channels for `Output`.
3) Setup processing parameter for `Common Parameter` (sample rate: 48000 Hz, in/outputchannels: 2...).

With this setup, we can run the processing by clicking `start` in the host UI:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/807202c0-f8c2-4560-ac72-17e7a42f2156)

Once running, a progress bar will review the curent processing progress:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/d0eb5e45-e90b-497c-b8ac-b996c73639a5)

Once processing is complete, we can review the output signal in the `Data Management` part of the UI:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/2606b23d-c639-407b-8b5b-ac428f3d77d0)

Here, we can ..
1) export the results to a variable in workspace,
2) save the output in a wav file,
3) plot the waveform in a larger plot window,
4) start and stop playing audio 

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/cef466ac-48ab-42a4-8b38-78cfdc99698d)

## Create a configuration file for our algorithm

Now, we can store the current configuration by using the `Save` button in the `Processing` section. This will write a file named `./config.jvx`. If we restart the host again, the settings in the configuration file (file source, channel, settings) will be considered right from the start.

# Modifications in our audio node for better Matlab integration

So far, we have started the Matlab host and were able to process input data into output data. Often, however, this is not sufficient when developing algorithms with AudYoFlo. In the remainder of this section, we will step-by-step extend the source code to 

1) allow generic property updates in our audio node,
2) specialize the project to drive our audio node,
3) accessing properties using generated property access functions,
4) generate a start script to start the Matlab host with a custom configuration,
5) run a Matlab reference of our code in Matlab,
6) involve and verify the core algorithm implementation realized in C 
7) run the algorithm in Matlab and c and
8) allow profiling of our algorithm.

## Editing properties from within Matlab

Once our audio node is loaded in the Matlab host, we can access the algorithm properties via Matlab command. Principally, there is a single function that allows to set and get all properties which is used as follows:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/736ac9b2-c13a-452e-96aa-48c88fd0fe48)

```
global jvx_host_call_global;
>> [p0 p1] = jvx_host_call_global('get_property_descriptor', 'JVX_COMPONENT_AUDIO_NODE', '/volume');
>> [p0 p1] = jvx_host_call_global('set_property_descriptor', 'JVX_COMPONENT_AUDIO_NODE', '/volume', 0.1);
>> [p0 p1] = jvx_host_call_global('get_property_descriptor', 'JVX_COMPONENT_AUDIO_NODE', '/volume');
```

Unfortunately, the syntax of this type of generic command is rather complex. Therefore we will customize the project to get better control of our algorithm next.

## Specialize the project to customize usage of the audio node

In the next step, we will at first split the algorithm to expose the functionality into two versions of our algorithm:

1) The audio node without any Matlab extension and
2) the audio with Matlab extensions and options for verification.

In order to do so we enter the `CMakeLists.txt` file in the `ayfAuNstarter` project and make the following modifications:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/7d628478-cfdd-40d3-aecd-e9032df02b54)

In the first highlighted part, we start to introduce a namespace environment for our audio node (namespace `AYFSTARTER`) by setting an additional preprocessor define. 

```
set(LOCAL_COMPILE_DEFINITIONS_COPY "${LOCAL_COMPILE_DEFINITIONS}")
set(LOCAL_COMPILE_DEFINITIONS "${LOCAL_COMPILE_DEFINITIONS_COPY};JVX_PROJECT_NAMESPACE=AYFSTARTER")
```

In the second highlighted, we add lines to create a secondary copy of the component

```
if(JVX_USE_PART_MATLAB)
	
	# Setup namespaces
	set(LOCAL_COMPILE_DEFINITIONS "${LOCAL_COMPILE_DEFINITIONS_COPY};JVX_PROJECT_NAMESPACE=AYFSTARTERM")

	# Activate the secondary Matlab project
	JVX_ACTIVATE_VERSION_MATLAB(${PROJECT_NAME} JVX_EXTERNAL_CALL_ENABLED)
endif()
```

By using the macro `JVX_ACTIVATE_VERSION_MATLAB`, we generate build steps for a second version of the audio node with special settings for the Matlab integration. Note that, in this case, the namespace deviates from the namespace in the previous version.

In the source, we need to make modifications in the header file `CayfAuNStarter.h` and in the implementation `CayfAuNStarter.cpp` to introduce the namespaces by adding the lines 

```
#ifdef JVX_PROJECT_NAMESPACE
namespace JVX_PROJECT_NAMESPACE {
#endif
```

as the header and 

```
#ifdef JVX_PROJECT_NAMESPACE
}
#endif
```

as the footer,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/f62dc6da-4499-4d87-b368-48462da1574f)

Also, we have to extend the component allocation entries in `componentEntry.cpp` to allow support for two versions to be distinguished by the preprocessor define `` and to account for the introduced namespace,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/4fd5ab2e-144a-47be-bbe0-153bade0a555)

After building the AudYoFlo system, the two versions of the audio node can be listed in the Matlab host,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/7d4a9ec0-03c4-4b76-bab2-5ea6086649a3)

We will use the version with the postfix `matlab` in the Matlab host for all development, verification and instrumentation while we will use the other version for all projects in which Matlab is not involved.

## Running the code generation to create property access functions

In the next step, we will generate access functions to set and get property values from within Matlab. These functions are based on the `pcg` and `pcgf` files given at build time. As a conclusion, we add the following line in the `CMakeLists.txt` file:

```
if(JVX_MATLAB_PROPERTY_GENERATOR)
	jvx_genMatProperties(${JVX_TARGET_NAME} "JVX_COMPONENT_AUDIO_NODE" "node" "${LOCAL_PCG_FILES}" "${LOCAL_PCG_FILE_OPTIONS}")
endif()
```
On running the `install` target, an additional code generation step will be run to generate the access functions. These can be found in folder
`matlab/m-files/audioProperties/+ayfAuNStarter` in the AudYoFlo release-runtime folder:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/482c3f24-1f17-4fe1-88ed-759de076e8a2)

Once the Matlab host is running and the algorithm is selected, we can set and get the property as follows:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/2b219090-2f90-46f8-9667-4c3f3105c928)

Note that we need to address the correct namespace `ayfAuNStarter` to call the corresponding property functions.

## Generating a custom start script for the Matlab host

In the next step, we will genrate a dedicated start script for our algorithm. We do so by adding the following lines in the `CMakeLists.txt` file:

```
set(JVX_MATLAB_ORIGIN_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../jvxLibraries/jvx-matlab-testscripts")
set(LOCAL_START_SCRIPT_MATLAB_SCRIPT_NAME "ayfStarter-mat")
set(LOCAL_START_SCRIPT_MATLAB ${CMAKE_CURRENT_SOURCE_DIR}/scripts/${JVX_OS}/start_mat)
```

In addition, a start script file template `start_mat.bat.in` is provided which is located in the folder `scripts/windows`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/809ad767-e4a1-413f-ad69-e6a6ca134e89)

When running the `install` build target, this modification yields the generation of the startscript `start-ayfStarter-mat.bat`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/bcdfc485-cef8-4bc4-8e53-03ba308e67cd)

When double-clicking this start script, Matlab will be started with a dedicated pre-configuration:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/83e061f7-e831-441e-932a-a8415a7f3a41)

This configuration contains project specific presets such as, e.g., the specific configuration file `ayfstarter-mat.jvx`. 
At this moment, it is a good idea to configure the host and store it in the specified configuration file.

## Creating and running a Matlab reference version of our algorithm

In the next step, we create a Matlab reference version of the new algorithm. For this purpose, we add another folder `matlab-in` in our audio node project with the file `jvx_init_callback.m.in`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/f82a303e-1ebe-44e4-85d7-d1df4a617f70)

In addition, we add another entry in the `CMakeLists.txt` file:

```
set(JVX_INSTALL_MATLAB_MINIMAL_FRAMEWORK TRUE)
```

When running the `install` build target, additional entries occur in the release-runtime folder at `matlab/m-files/subprojects-audionode/+ayfAuNStarter`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/8b146730-dea7-43a5-988a-d852bb0dff7c)

When running the Matlab host, we select the following project `JVX mex call Audio node` to allow to choose the newly created Matlab implementation,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/f262b392-45ba-4da9-9666-34e2f54f7ac6)

Once activated, we select the option `ayfAuNStarter` in the field with label `Subproject`. Then, we save the configuration file, close and afterwards restart the host.

On the restart, we see an important message at startup:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/3f2fc50f-90c6-401a-9c51-374d0801ee92)

Another path is added to the Matlab path which points to the entry to our Matlab reference which will be involved during processing,

```
sources/Components/AudioNodes/ayfAuNStarter/matlab-local
```

In that folder, we find 4 Matlab functions:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/633cadcf-ccd7-40df-b4bf-238ae3012791)

These functions are involved in the processing loop as shown in the following Figure:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/8c6c7efc-ada6-43e7-9bf3-7f0ffd0d4341)

1) The function `jvxStartOffline_local` is called at processing startup,
2) the function `jvxStopOffline_local` is called at processing stop,
3) the function `jvxProcessOffline_local` is called for every single frame that shall be processed and
4) the function `jvxBeforeProcessOffline_local`  is called before `jvxProcessOffline_local` but only in the context of the very first frame.

### The function `jvxStartOffline_local`

This function receives all processing parameters as arguments and returns a _handle_ which is typically used to hold algorithm specific data.

```
function [ jvx_handle ] = jvxStartOffline_local( ...
    jvx_bsize_in, jvx_srate_in, jvx_num_in, jvx_format_in, ...
    jvx_bsize_out, jvx_srate_out, jvx_num_out, jvx_format_out, ...
    jvx_is_offline, precision, jvx_add_hints)
```

### The function `jvxStopOffline_local`

This function receives the _handle_ and may postprocess all data that was involved during processing.

```
function [ ] = jvxStopOffline_local( jvx_handle )
```

### The function `jvxBeforeProcessOffline_local`

This function is involved in the main processing loop and is called for the very first frame only before the first call to `jvxProcessOffline_local`. Compared to the call to `jvxStartOffline_local`, `jvxBeforeProcessOffline_local` is called as part of the processing loop. Therefore, runtime information is available that may be used to pre-allocate large matrices and other data that requires knowledge of, e.g., the data length (number of frames). It receives the _handle_ `jvx_handle` and may modify data in that _handle_ to finally return it.

```
function [jvx_handle] = jvxBeforeProcessOffline_local(jvx_handle)
```

### The function `jvxProcessOffline_local`
This function is called on every step to process a buffer of input data into a buffer of output data. The data is passed to the callback as `jvx_in_frame`, and the task of the process function is to return variable `jvx_out_frame`. Audio buffer are moved around with a dimension of NxM with N as the channel number and M as the buffersize. If a wrong format is returned processing stops and an error message is displayed on the Matlab console.

In addition to the input data also the previously allocated _handle_ `jvx_handle` is passed to the function and returned once the processing is done. In `jvx_handle`, typically, algorithm data can be forwarded from frame to frame processing, e.g., to hold and modify filter states as the memory of the algorithm.

```
function [jvx_handle, jvx_out_frame] =jvxProcessOffline_local(jvx_handle, jvx_in_frame)
```
### Global helper variable available during processing

While a frame is being processed, runtime meta data can be obtained and used via global variables. Two such variables are tpically in use:

```
global inProcessing;
global jvx_host_call_global;
```

While `inProcessing` holds processing loop specific data such as the overall number of frames to be processed and the value of a frame counter, `jvx_host_call_global` is the reference to host which may be used to, e.g., set and get property values while processing is active.

## Involve the C/C++ implementation in Matlab

In the previous section, we have implemented the new algorithm purely in Matlab. However, the C/C++ implementation is not involved at this moment since we have activated the component `JVX mex call Audio Node` as a generic gateway to principally run functions in Matlab. 

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/0c225aa5-77c3-4f45-86de-42a498938a17)

If we switch back to the audio node for this project, `AudYoFLo Starter Project - matlab`, the options to select the Matlab processing functions disappear and we can only run the C/C++ implementation. 

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/e3e8144b-2235-48b4-b3e5-0c58e9a42c70)

Therefore, in the next step, we will activate the feature to involve Matlab code within our algorithm.

### Activating code to involve Matlab functions in the audio node

For the functionality to involve Matlab code when operating our audio node, at first, we need to make the following modifications in the `CMakeLists.txt` file of the project `ayfAuNStarter`:

#### Add library `jvx-component-templates-mex` in `CMakeLists.txt` 

At first, we need to add library `jvx-component-templates-mex` to our project. Note that this is a header-only template library, therefore, only the include folder has to setp,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/f1b4424c-a990-4336-bf1a-defd02b9567d)

#### Derive from a new base class in `CayfAuNStarter.h`

In the next step, we modify the code to derive from another base class,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/7a5ca9c4-63ab-45e6-b561-1425745c69d8)

Instead of deriving from class `CjvxBareNode1io`, we involve class `CjvxMexCallsProfileTpl<CjvxBareNode1io>` to add another functionality layer between our class and the original base class.

#### Reimplement functions

Since we have derived from a new class, we need to renamce the following functions:

```
process_buffers_icon -> local_process_buffers_icon
prepare_connect_icon -> local_prepare_connect_icon
postprocess_connect_icon -> local_postprocess_connect_icon
```

in the file `CayfAuNStarter.h`. Of course, this change has to be done also in `CayfAuNStarter.cpp`. There, the code must be slidely simplified as the `local_*` functions are called in a template environment that allows to remove the base class invocations,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/56c4877d-3a34-456d-a0f0-5f307cd0123e)

By doing so, the implementations of the functions `process_buffers_icon`, `prepare_connect_icon`, and `postprocess_connect_icon` from the new base class `CjvxMexCallsProfileTpl<CjvxBareNode1io>` will be called at first. From there, the local versions `local_process_buffers_icon`, `local_process_buffers_icon`, and `local_postprocess_connect_icon` can be called in a specific context. 

By introducing the new base class and renaming the functions, we can change the function call hierarchy from

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/e4152bf1-9674-4837-ba2c-f5b84c2c1ba4)

to 

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/b3436412-c74a-4350-b519-89bb7f9b74fa)

With these modifications, we can start the Matlab host again. This time we can select our audio node project (1) and activate the `ayfAuNStarter` sub project.

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/26e2e8e5-2db5-4e6b-8a99-32bfa44b587f)

We need to restart the host and can run our algorithm in Matlab. By checking the checkbox `Engage Matlab` we can involve or not involve the Matlab version of out algorithm,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/13f9bd49-a884-4870-9cbc-cb9039f573b4)

## Involving and verification of the core algorithm implementation realized in C

So far, the audio node class implementation provides a container in which the core algorithm is linked in as a library realized in C. Often, this library in C is another implementation of a core algorithm which is also available in Matlab. In that context, it is a good idea to allow the direct comparison of a Matlab implementation and the C based implementation of the core application within Matlab. This approach is supported by AudYoFlo by providing code generation tools and methods to define very specific side calls to dedicated exposed functions. This will be explained and demonstrated in the following.

### Principle

Typically, all access to the audio node is via the AudYoFlo APIs. That includes, e.g., the call of functions to switch component states, to process buffers or to produce configuration entries to be stored in a config file. If we desired to invoke a very specific function such as a core processing function realized in a C library, it may be rather difficult to involve that function alone - without the overall system around.

In the Matlab host implementation a feature has been integrated that allows the definition and calls to functions that do not comply with the main APIs. This is demonstrated by the following Figure:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/631e86c4-cb70-4d31-9f6c-57d34fc00b55)

In that Figure, the Matlab console is used to control the host and, in that context the audio node via the AudYoFlo APIs. However, there is one path in the interaction graph highlighted in red color. In order to realize this kind of function, we require

1) A core data processing function realized in C - in our audio node this is the function `ayf_starter_process` which is part of the `ayfstarterlib`, file `ayfstarterlib.c` located in folder `sources/Libraries/ayfstarterlib/src/ayfstarterlib.c`.
2) A way to let Matlab know that an additional function is exposed besides the given high level API functions in AudYoFlo
3) A dedicated member function that links Matlab calls to the core library function.

### Code generation to create accessible functions

In AudYoFlo, we can use the `Matlab Code Generation Tool`(MCG) to define non-API functions that can be exposed via Matlab. The following code modifications are required:

#### Modifications to `CMakeLists.txt`

At first, we need to add the files `CayfAuNStarter_mex.cpp` and `exports_project.mcg` to the list of source files in `CMakeLists.txt` for the additional part where the Matlab version of our algorithm is specified,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/9d52e4d2-29a2-41c2-831c-26bc5c281b61)

The entry 

```
set(JVX_MCG_LOCAL_FILE ${CMAKE_CURRENT_SOURCE_DIR}/mcg/exports_project.mcg)
```

refers to the file for the definition of all Matlab entry functions and the entry

```
set(LOCAL_SOURCES ${LOCAL_SOURCES} ${CMAKE_CURRENT_SOURCE_DIR}/src/CayfAuNStarter_mex.cpp)
```

adds a new file `CayfAuNStarter_mex.cpp` in which all Matlab specific functions are implemented.

#### Entry definition file `exports_project.mcg`

File `exports_project.mcg` is located in folder `sources/Components/AudioNodes/ayfAuNStarter/mcg` and contains entries to define entry functions to be addressed from within Matlab,

```
SECTION MATLAB_EXPORTS
{
	REFERENCE_CLASS = "CayfAuNStarter";
	OUTPUTFILE_NAME = "CayfAuNStarter_external";
	SECTION ayf_starter_lib_process
	{
		DESCRIPTION = "Simple example function to call core processing function";
		ACCEPT_INPUT_TYPES = { "JVX_DATAFORMAT_DATA"};
		DIMENSION_INPUT_FIELD = {"2D"};
		DESCRIPTION_INPUT_PARAMETERS = { "Input signal, NxM"};
		ACCEPT_INPUT_NUMBER_MIN = 1;
		ACCEPT_INPUT_NUMBER_MAX = 1;
		PRODUCE_OUTPUT_TYPES = {"JVX_DATAFORMAT_DATA"};
		DIMENSION_OUTPUT_FIELD = {"2D"};
		DESCRIPTION_INPUT_PARAMETERS = { "Output signal, NxM"};		
		ACCEPT_OUTPUT_NUMBER_MIN = 1;
		ACCEPT_OUTPUT_NUMBER_MAX = 1;
		INPUT_OUTPUT_CROSS_REFERENCE_X = {0};
		INPUT_OUTPUT_CROSS_REFERENCE_Y = {0};
	};
};
```

At this place, a function `ayf_starter_lib_process` is defined that expects 1 input and 1 output argument, each N x M matrices with N as the number of channels and M as the number of samples (buffersize).

#### Modifications in file `CayfAuNStarter.h`

The header file for our audio node needs to be modified to hold the function declarations resulting from the code generator,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/7c826000-0a72-40c1-9dcd-33da542883f3)

The includes are conditional due to the pre-processor define `JVX_EXTERNAL_CALL_ENABLED` which is only set in the Matlab version of our node, `ayfAuNStarterm`. Besides the generated header file, we need to involve two functions

```
void initExternalCall();
void terminateExternalCall();
```
 
to register and unregister the new functions.

#### New file `CayfAuNStarter_mex.cpp` to hold the implementations of the new functions

The new file `CayfAuNStarter_mex.cpp` is added to our project and provides the required implementations to realize the Matlab specific functions,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/b6d6a242-3cb2-4158-9434-f58e089fdf5b)

The two function at the beginning are required to expose the new function via the host whereas the function `ayf_starter_lib_process``contains the actual implementation of the exposed function. In the code, the core library `ayfstarterlib` with the provided functions `ayf_starter_init`, `ayf_starter_prepare`, `ayf_starter_postprocess` and `ayf_starter_lib_process` is obviously linked.

### Usage of the new function in the Matlab console

In order to use the functions, the project is built and we start Matlab using the start script.

Once the host is up and running, we can get access to the host and query all exposed functions with 

```
global jvx_host_call_global
[a, entries] = jvx_host_call_global('external_call');
```

Our newly defined function is `entries{2}`. From displaying the parameters of the function call we can run a test call

```
[a, out] = jvx_host_call_global('external_call', 'CayfAuNStarter', 'ayf_starter_lib_process', randn(2,128));
```

to pass a 2 x 128 buffer to our function and process the data to output the result to variable 'out`,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/5ae711fc-3af0-4e57-a277-8b867d654e89)

### Usage of the new function in the processing loop

In the final step, we can involve the core function in our Matlab processing environment. We do so by adding the lines from console in the function 

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/84ccf6a0-42c4-4188-b1b8-84a0e080db87)

With this modification, we can run the algorithm and verify every single frame. 

## Processing control while in processing

Once the Matlab host is running, we can enable and disable the Matlab processing by using the checkbox with the label `Enable Matlab`. The C code is always executed as there is no option to deactivate it so far. In some case, it is desired to run only the Matlab code. For this purpose, we now add additional options to allow better control of the processing behavior.

### Involving a property to skip C code processing

We start our objective by adding a new file `ayfstarter-develop.pcgf` in folder `sources/Components/AudioNodes/ayfAuNStarter/pcg"` to define additional properties:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/25dbb686-b450-465c-ba42-d303b76f8a46)

There is only one property `skipInvolveCCode` that can be used to decouple C processing from processing when the host processes data. 

In the property definition file `exports_node.pcg` we need to add an include statement to involve the new `pcgf`-file,

```
include "ayfstarter-develop.pcgf";
```

However, the developer options shall only be available in the Matlab version of our node. Therefore, we engage the statement in an `ifdef`-clause,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/95f8b02f-0db0-491e-912e-024b52803e35)

Now, we need to add the options to the `CMakeLists.txt` file,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/fbce4af7-a330-41c7-958e-1384143ba1be)

```
set(PCGPOSTFIX "m")
set(LOCAL_PCG_FILE_OPTIONS ${LOCAL_PCG_FILE_OPTIONS} -D JVX_COMPILE_FOR_DEVELOP) 
```

The highlighted statement is used to realize the following behavior:

1) Add an additional option `-D JVX_COMPILE_FOR_DEVELOP` to run the property code generation tool with the ifdef `JVX_COMPILE_FOR_DEVELOP` enabled.
2) Output the generated header with the `PCGPOSTFIX`. I our case, the generated header file is postfixed by a `m`.

This modification is then considered in file `CayfAuNStarter.h`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/f174108f-64e6-46c9-b63e-40d0cd931499)

In the final step, the new property `skipInvolveCCode` must be linked to member variable `config.skipInvolveCCode` which is part of template class `CjvxMexCallsProfileTpl`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/643a3fff-8fbe-4769-ae74-c6f6b5210cbf)

Once these modifications are done, the system can be build. We use the start script to start Matlab and also the Matlab host. The new property can be accessed using the generated property functions

```
ayfAuNStarter.get_audio_node_develop_skipInvolveCCode
ayfAuNStarter.set_audio_node_develop_skipInvolveCCode
```

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/18c6a8c7-32e7-4606-ad28-9a78c643397a)

## Engage the Matlab profiling tools

In the next step, we start creating test scripts for our new algorithm. For this purpose, we create a new folder `sources/Libraries/ayfstarter-matlab-testscripts` and store a script `ayf_starter_run_test.m` in that folder,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/f487b4df-ed4d-4696-8b84-527fe3bb7d81)

This new script can be run on the Matlab console and 

1) Starts the Matlab host with a specific configuration file,
2) runs the processing to process an input signal into an output signal and
3) stores the output signal in a wav file.

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/daf40d2c-6fbf-44f5-8963-71f2a65b21b6)

When running, the host opens, processes the full input source (0-100% on the progress scale), closes and stores the output file.

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/3e87dbf7-145b-4176-b700-af85266fee35)

### Activating profiling of algorithm data in our audio node

In the next step, we enable the Matlab profiling. This requires to wrap the profiling functionality given in the base class by a property. Again, we define the property `involveProfiling` in file `ayfstarter-develop.pcgf`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/9bbd68cd-0b66-4e4c-92ee-67a98826ea5b)

and extend the association to the member variable `config.matlab_profiling_enabled` in template class `CjvxMexCallsProfileTpl` when activating class `CayfAuNStarter`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/4352c215-1171-4c8a-aaae-3c76999c9b5b)

Once build with these modifications, we can activate profiling in the Matlab test script,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/b6f25490-09bc-4942-85c1-89e1b2d3dd48)

By doing so, the profiling scripts in the subfolder `matlab/m-files/profiling` of our release-runtime folder will be involved:

1) Script `jvxProfileConfig` to be called before starting processing. Here, mostly processing parameters can be set.
2) Script `jvxProfileStart` to be called in the processing loop right before the very first frame is processed. Here, we can request information about the length of the file and similar. 
3) Script `jvxProfileStep` to be called when processing of one frame has been completed. Here, data can be collected to be analyzed afterwards.
4) Script 'jvxProfileStop` to be called once processing is over. Here, we can analyze the data collectd during profiling.

Even though involved, at the moment, there is not too much to see that profiling is enabled.

#### Adding local profiler functions

The 4 profiling scripts shall now be used to forward profiling issues to local callbacks. For this purpose, we define 4 functions,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/043216f9-9f56-4059-b09b-7fc355be942d)

1) `jvxLocalConfig`: Forward call from `jvxProfileConfig`
2) `jvxLocalStart`: Forward call from `jvxProfileStart`
3) `jvxLocalStep`: Forward call from `jvxProfileStep`
4) `jvxLocalStop`: Forward call from `jvxProfileStop`

These functions need to be assigned to the profiling substem as folows:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/c8a3118d-cc21-459e-9c8c-4f350ae135f6)

When running the script  `ayf_starter_run_test.m`, the local profiler scripts are called. We see the output from the local profiler functions:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/12e13f53-b571-43b5-9f19-17b8ce79421f)

### Definition of testpoints to collect data

It has proven to be efficient and accurate to collect algorithm data at so-called _testpoints_. By defining testpoints, we define positions in the algorithm at which the algorithm data is collected. If we run an algorithm in C and Matlab, the implementation may be completely different but for a verification, data at the testpoints must match!

We add another property to our develop property set to define a single testpoint `TP0`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/6c43e0a6-2514-4c35-8017-980d20624199)

#### Collecting algorithm data in Matlab

In the next step, we need to start to collect algorithm data in Matlab. We need to activate the testpoint in the local profiler function `jvxLocalConfig` in file `ayf_starter_run_test.m`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/beb5f7e5-f1b9-4710-b4c5-3ff807056970)

Then, we need to store the data that is available in the algorithm (file `jvxProcessOffline_local.m` in `sources/Components/AudioNodes/ayfAuNStarter/matlab-local`) in the profiling datastruct,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/13f0a1fb-667d-465a-b78c-1277968e82ee)

#### Collecting algorithm data in C

On the other side, we need to collect data also in the C implementation. Typically, the algorithm data is available in the C core library. Therefore, we need to extend this library as follows:

1) We need to add C code for the collection, namely files `sources/Libraries/ayfstarterlib/include/ayfstarterlib_debug.h` and `sources/Libraries/ayfstarterlib/include/ayfstarterlib_debug.cpp`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/3dc990d8-32d0-4196-adeb-2cadb0f79edd)

and

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/405e8eea-f8e8-48d6-be93-b6fbd3aec6ae)

2) We need to create two versions of our library, one for debugging and one for non-debugging mode. We do so by adding 4 lines in the file `sources/Libraries/ayfstarterlib/CMakeLists.txt`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/0a831b85-2ac2-407d-8c56-85e6642caf3c)

3) We need to add an additional debug struct handle to allow debugging data and the two member functions to allocate profiling structs to our class `CayfAuNStarter` in file `sources/Components/AudioNodes/ayfAuNStarter/src/CayfAuNStarter.h,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/46ae6d38-09e7-4fc7-90d4-39e2cb9fb90c)

4) We need to add the profiling allocation functions for our class `CayfAuNStarter` in file `sources/Components/AudioNodes/ayfAuNStarter/src/CayfAuNStarter_mex.cpp`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/d213996e-7834-4c77-912a-dd437cc219e0)

5) We need to add some properties in file `sources/Components/AudioNodes/ayfAuNStarter\pcg/ayfstarter-develop.pcgf`, to activate the testpoints (`testpoints`) and to read back algithm data while in operation (`bsizeSignal`),

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/63449553-d9ee-4615-970b-6d9329ec0e3e)

6) Finally, in our C algorithm in file `sources/Libraries/ayfstarterlib/src/ayfstarterlib.c`, we need to actually collect the data in the core processing function,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/7d62ba2f-1f05-4f95-9aac-e9c50eb0629f)

#### Compare and verify testpoint data in Matlab

Once all the modifications have been added, it is now possible to run the profiling script in Matlab. 
After running the start script, we review the test script `ayf_starter_run_test.m`. 

a) In there, we modify the local profiler function `jvxLocalConfig` to enable the testpoint 0 using a property command and to disable the option to skip C code,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/fe4eeb5d-a02d-452e-a402-57dcfeab48f0)

We will run Matlab and C version of the core algorithm and collect data from both versions and compare afterwards - to make sure the algorithm works in identical manners.

b) In the profiler function `jvxLocalStart`, we will prepare collecting data in the Matlab workspace. Mainly, we pre-allocate huge matrices that can hold the testpoint buffers for all frames,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/34275e68-1f8a-469d-a094-25e4a5837fde)

In the function, we read `hdl.nFrames`to make sure we allocate space for all buffers in the current processing and `hdl.hooks.data.M` read from the property system of the host to find out the size of each buffer to be stored. We create one matrix `hdl.hooks.data.matSignalC_cbr` for the data collected in C code and one matrix `hdl.hooks.data.matSignalMat_cbr ` for the data collected in Matlab code. The involved datatype `jvx_dsp_base.cbr.jvxMatrixReference` in that context is a huge matrix which, however, is treated as a handle (_call-by-reference_)and shall not be allocated when adding or reading data. In the function, we add one buffer originating from the C code (``)

c) In profiler function `jvxLocalStep`, we actually collect all buffers and attach the vectors to the previously allocated matrix,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/3aa7e01a-30c9-458f-98ac-26a61c68a18e)

d) In the profiler evaluation script `jvxLocalStop` the collected data is final evaluated,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/538c7960-6813-40bf-915a-4108ac2d1beb)

Vectors are taken both collection matrices, `hdl.hooks.data.matSignalC_cbr` and `hdl.hooks.data.matSignalMat_cbr`, and compared to compute a squared log error measure. All log error measures are collected and are finally display in a linear plot,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/439f9640-16cb-4ca5-a820-dce43965580e)

In the shown example, the log error is -200 (dB) for all more than 12000 buffers since the two versions of the output buffers are completely identical!

[back](https://github.com/jvxgit/AudYoFlo/wiki/AudYoFlo%3A-Tutorial-I%3A-Creating-a-new-audio-node-component)