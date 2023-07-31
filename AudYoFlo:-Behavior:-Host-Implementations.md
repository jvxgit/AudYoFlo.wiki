Every AudYoFlo application comes along with a central component, denoted as the host. This host holds all components and is addressed from external to involve, connect and start components.

Depending on the application characteristic, a different type of host is required, from the minimal factory host to the full host. The host functionality is defined by the amount of interfaces it exposes. 

In the following diagram, the two main hosts and the involved interfaces are summarized:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/148f1d11-2dd0-453e-82e4-631a2599d954)

Obviously, the interfaces ``IjvxFactoryHost`` defines a subset of interfaces of the interface ``IjvxHost``. Besides the interfaces within the derivation graph, in particular the inter ``IjvxToolsHost`` is exposed by both variants whereas the implementation naturally is different due to different feature sets.

# Exposed Interfaces

The involved classes expose interface functions, in particular as described in the following chapters.

## Interface ``IjvxHostInteraction``
This interface defines options to control the host bindings. E.g., libraries can be added and controlled. The member functions in detail are:

```
JVX_INTERFACE IjvxHostInteraction
{
	
public:
        //! Set a report target for all kinds of reports.
	virtual jvxErrorType JVX_CALLINGCONVENTION set_external_report_target(IjvxReport* hdl) = 0;

        //! Set a report target for specific steps during the configuration process.
	virtual jvxErrorType JVX_CALLINGCONVENTION set_external_report_on_config(IjvxReportOnConfig* callbackStruct) = 0;

        //! Add aand remove external report targets for state switch operations. Multiple targets can be served.
	virtual jvxErrorType JVX_CALLINGCONVENTION add_external_report_state_switch(IjvxReportStateSwitch* callbackStruct, const char* tag) = 0;
	virtual jvxErrorType JVX_CALLINGCONVENTION remove_external_report_state_switch(IjvxReportStateSwitch* callbackStruct) = 0;

        //! Add an remove external compoment factories. This function is used whenever static libraries are involved.
	virtual jvxErrorType JVX_CALLINGCONVENTION add_external_component(
		IjvxObject* theObj, IjvxGlobalInstance* theGlob,
		const char* locationDescription, 
		jvxBool allowMultipleInstance = false, 
		jvxInitObject_tp funcInit = NULL, 
		jvxTerminateObject_tp funcTerm = NULL) = 0;
	virtual jvxErrorType JVX_CALLINGCONVENTION remove_external_component(IjvxObject* theObj) = 0;

        //! Add and remove external interface handlers.
	virtual jvxErrorType JVX_CALLINGCONVENTION add_external_interface(jvxHandle* theHdl, jvxInterfaceType theIFacetype) = 0;
	virtual jvxErrorType JVX_CALLINGCONVENTION remove_external_interface(jvxHandle* theHdl, jvxInterfaceType theIFacetype) = 0;

        //! Functions to control which component to load and which to ignore at boot time.
	virtual jvxErrorType JVX_CALLINGCONVENTION add_component_load_blacklist(jvxComponentType theTp, jvxBool targetBlackList = true) = 0;
	virtual jvxErrorType JVX_CALLINGCONVENTION remove_component_load_blacklist(jvxComponentType theTp, jvxBool targetBlackList = true) = 0;
	virtual jvxErrorType JVX_CALLINGCONVENTION set_component_load_filter_function(jvxLoadModuleFilterCallback, jvxHandle* priv) = 0;

        //! 
	virtual jvxErrorType JVX_CALLINGCONVENTION store_config(const char* token, const char* cfgToken, jvxBool overwrite_old = true) = 0;
	virtual jvxErrorType JVX_CALLINGCONVENTION copy_config(const char* token, jvxApiString* strReturn) = 0;
	virtual jvxErrorType JVX_CALLINGCONVENTION clear_config(const char* token) = 0;
};
```

# Class Implementations

The host categories are implemented in different host implementations as shown in the following. The main goal in all host implementations is to avoid the existance of code duplicates, therefore, derived classes as well as template mixins are used.

<img src="https://github.com/jvxgit/AudYoFlo/assets/90890203/665bb2ea-0b11-453b-93c7-ebaadaa6d4a0" width="2000" height="1000">


