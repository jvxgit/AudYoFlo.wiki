An in-place audionode is one that processes input audio data into output audio data. The term ``in-place`` indicates that the input data format is identical to that of the output data. Therefore, the processing may operate on the output buffers directly since input and output data buffers may be identical. Note, however, that even though foreseen as an in-place processor, it may be the case that input and output buffers are **not** identical buffers - e.g., if the node is operated in a multithreaded, pipelined environment.

In this section, we will start to add a signal processing node which we will then configure to become an audio node. This audio node will then become part of an application and involved in the processing chain. Finally, we will add a C library to realize the core algorithm. The new class is part of a project denoted as ``ayfbinrender`` which is not part of the ``AudYoFlo`` repository. This project shall be extended by a cross talk canceller component which is our new component. Even though the project ``ayfbinrender`` is not available here, the structure of the project is identical to all other sub-projects. Hence, all relations described in the following also apply to every other sub project.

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

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/1cbafcde-2783-4ba5-bd12-94ec712ad777)

## Modifying the Class Names
Next, the name of the main component class shall be modified. This can be done by editing the header file, the implementation and the file componentEntry.cpp:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/651d4b57-ef10-4470-8737-efb2570abdbf)

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/f4142d45-d417-4385-b8a3-bf77001c464f)

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/3014ff72-0bab-4b78-ad78-15c9bd86f2a8)

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/999d76e6-12a9-4448-8bdf-4c3b6f6c2cd3)

In the last step we may modify the name of the property code generation in file ``exports_node.pcg``:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/3e15bff6-d375-44c6-99ca-2550096fbcce)

and need to adapt that name also in the component class definition:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/725bdcd6-d620-4d54-9e90-418cba06ee71)

and in the class implementation by search and replace,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/1362a17e-b050-4f14-9e74-67994a491c9f)

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/2600b31d-3e97-437f-99bd-430f49b17a0f)

We re-compile the component in order to check functionality:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/d66c49d5-e0b8-4c91-ac83-b5d2418abc86)

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/f4992b1e-9b1e-4897-b080-e5f15f6ccfaf)

## Basic Functionality of the Class

The new class implements only the most commonly used member functions:

```
class CAyfAuNCTC: public CjvxBareNode1io, public genAuNCTC_node
{
	 
private:
public:

	JVX_CALLINGCONVENTION CAyfAuNCTC(JVX_CONSTRUCTOR_ARGUMENTS_MACRO_DECLARE);
	~CAyfAuNCTC();

	virtual jvxErrorType JVX_CALLINGCONVENTION activate()override;
	virtual jvxErrorType JVX_CALLINGCONVENTION deactivate()override;

	// ===============================================================

	virtual jvxErrorType JVX_CALLINGCONVENTION process_buffers_icon(jvxSize mt_mask, jvxSize idx_stage)override;

	// ===============================================================

	virtual jvxErrorType JVX_CALLINGCONVENTION put_configuration(jvxCallManagerConfiguration* callMan,
		IjvxConfigProcessor* processor,
		jvxHandle* sectionToContainAllSubsectionsForMe,
		const char* filename,
		jvxInt32 lineno)override;

	virtual jvxErrorType JVX_CALLINGCONVENTION get_configuration(jvxCallManagerConfiguration* callMan,
		IjvxConfigProcessor* processor,
		jvxHandle* sectionWhereToAddAllSubsections)override;

	// ===============================================================

	JVX_PROPERTIES_FORWARD_C_CALLBACK_DECLARE(set_bypass_mode);
}; 
```

This includes the ``activate/deactivate`` functions called on the beginning of the lifecycle of the component and the function 
``process_buffers_icon`` which is the main processing bufferswitch callback. The functions ``put_configuration/get_configuration`` are optional to store and read entries in the configuration file. The function ``set_bypass_mode`` is a callback in the property code that is called whenever the property ``bypass`` is set.

The new component is now ready to be used in an application to test parameter forwarding and signal processing.

# Involving the New Component in the Application

The new component is involved in the main host application by attaching the static library to the main application and exposing the entry functions. 

## Adding the Header and the Library of the New Component to the Application

At first, we add the include path for our component to the search path of the host application:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/0b7c2300-e102-48b1-80d5-ec8ba7d9865f)

Then, we add the library:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/316a3ee9-f688-4bc0-b14b-ce9b42971929)

Note that the component may be required in different versions of the host application, e.g. the web host or the flutter import library dll. In the example, we do add it only the QT host application.

## Loading the Library Entry Functions in the Initialization Loop

The components required in the application are deployed to the application in the call to function ``jvx_access_link_objects`` which is called in the application initialization code. Therefore, we add header file include as well as initialization code to the file ``ayfbinrender-components.cpp`` which is part of the QT application host application,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/a44e9055-6115-4004-ad5a-bbb2bbde50b1)

Here, we add the include file and an entry in function ``jvx_access_link_objects`` on the case of component type ``JVX_COMPONENT_AUDIO_NODE``:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/31ba4cee-d5ac-4870-9485-976fe2027bb6)

and

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/94167ee8-528e-439a-8a3e-d79a861e25fc)

In this case, the new component is the component with id 7 for the type ``JVX_COMPONENT_AUDIO_NODE``.

## Testing that the New Component is Loaded

Now, we can already run the application and see how the new component is loaded by revieweing the applications output:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/ff339a8e-b7b8-449a-a2ac-f1204f5af4b8)

Another way to review it is to list all available audio node components in the UI:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/dd46cb5d-9f3b-4f91-8df3-1ca966669df1)

The new component is loaded but it is not yet active.

## Activating the New Component on Initialization

The activation of the new component at boot time can be achieved by adding an entry to the table ``componentsOnLoad_algorithms`` which is located in the file ``ayfbinrender-hostconfig.cpp`` in our example file:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/1ad7fd53-ac9c-4e3e-9889-5b403005a57d)

This field is associated in function ``jvx_configure_factoryhost_features`` which is also part of the file ``ayfbinrender-hostconfig.cpp``:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/df128d66-9433-489d-bb8a-521de99338fc)

Note that the component can only be activated if the number of slots is setup large enough. This happens further down in function ``jvx_configure_factoryhost_features``:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/2d1d8b74-0b46-401b-8861-ea4c57c2da4f)

In this case it means that the number of audio nodes is unlimited.

The new component can be reviewed in the host in slot #1 as demonstrated in the following:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/8b3126cb-5df4-4b79-bfd2-d7f8e1529207)

## Involving the New Component in the Signal Processing Chain

In the current setup, the new component is not part of the signal processing chain:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/20dfc8ce-509c-46df-ac4a-6fd8998026d7)

The green connectors indicate that no connections are established. The connections are defined as a connection rule which is setup in file ``ayfbinrender-connectrules.cpp`` in function ``jvx_default_connection_rules_add``:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/d70ef3d1-12d4-4223-8852-02f42bc50509)

The new component shall run between the binaural audio mixer and the output device connector:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/2c96b3d3-4364-4203-a06f-1ba85391798b)

The component is addressed by the slot id which is "1" for the new component. The bridge defined by 

```
res = theDataConnectionDefRuleHdl->add_bridge_specification(
	jvxComponentIdentification(JVX_COMPONENT_AUDIO_NODE, 0, 0),
	"*", "default",
	jvxComponentIdentification(JVX_COMPONENT_AUDIO_NODE, 1, 0),
	"*", "default", "ABridge_mixer_to_ctc_node", false, false);
```

defines the linkage between the binaural mixer and the CTC component. 

When starting the host this time, the module shows up as connected:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/ea3c4cb1-d53a-4606-b481-179c72e554de)

The component also shows up in the generic property viewer,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/376de05d-9996-4421-bd7b-de1c9022bf10)

At this position, the connection parameters are valid since the new component integrates into the overall data signal processing chain.

# Processing Parameter Negotiations

The new component is now engaged into the signal processing chain. The processing parameters, however, are not constraint when using the default configuration. The component accepts all kinds of data at any samplerate in buffers of any size for any numbr of channels. The only constraint is that input and output data is identical - yielding in-place processing.

The default behavior can be modified as follows:

## Deactivating In-Place Processing

The involved processing is in-place - that is, the input and the output buffers are identical. This requires that the data struct to link the objects is forwarded in the prepare step. We can prevent this by setting 

```
_common_set_ldslave.zeroCopyBuffering_cfg = false;
```
 
in the constructor. In that case, however, we need to obtain input and output buffers in the processing callback and move data forward from the input to the output to prevent that the output is silence.

## Constraining the Processing Parameters

The new component principally accepts all processing formats on the input side. Due to its in-place procesing, the output side must always be identical to the input side with respect to the processing parameters.

If we desire to only accept one specific configuration or to provide a range of processing parameter configurations, we can do this by using the member variable ``neg_input``.

If, e.g., we want to support only 2 channels, we can specify 

```
neg_input._update_parameters_fixed(2);
```

in the constructor. Within the function ``_update_parameters_fixed``, all processing parameters can be adapted given the value at the appropriate position in the call. The default values - in most cases ``JVX_SIZE_SELECTED`` - causes the function not to update the constraining parameter.
 
Note that to transform a constrained parameter into an unconstrained parameter requires to call the function ``_clear_parameters_fixed`` to clear the appropriate positions.

## Solution of Parameter Conflicts by Forwarding

The zerocopy components typically can not modify the output processing parameters if the input parameters are given since the zerocopy requires that input and output are equal. In that case, the requested output parameter can be forwarded to the components successor in the backward negotiation. This is at the same time the default behavior. If the successor agrees with the proposed modification of the paramaters as passed from the zerocopy component, it changes its output parameter which is a new input parameter for the zerocopy component such that successor as well as zerocopy component can change the processing parameter if it is allowed.

If a zerocopy component shall not forward the request to change processing parameters, it can be setup accordingly in the constructor:

```
forward_complain = false;
```

## More Insights to Negotiations

The proper design of a class to allow automatic parameter setup sometimes can be tricky. Principally, the base classes provide member variables to paramterize the negotiation constraints and all the rest is setup without any additional code being required. However, sometimes, it is needed to debug the test function run to find possible problems.

It is recommended to add the member function for the test function in the new class with 

```
jvxErrorType test_connect_icon(JVX_CONNECTION_FEEDBACK_TYPE(fdb)) override;
```

to become part of the class declaration and 

```
jvxErrorType 
CAyfAuNCTC::test_connect_icon(JVX_CONNECTION_FEEDBACK_TYPE(fdb))
{
	return CjvxBareNode1io::test_connect_icon(JVX_CONNECTION_FEEDBACK_CALL(fdb));
}
```
to become part of the class implementation. This function only calls the base class function but it may be used in the debugger to add a break point and follow the called function with a debugger stepping.





