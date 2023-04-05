Simple audio processing applications are organized in a straight forward way: there is an audio device which provides input data which is processed by the audio node. The output from the audio node is forwarded to the audio device and finally rendered by the connected soundcard. The involved mechanisms of automation are the _connection rules_ as well as the inherent parameter negotiations. These mechanisms allow the user to select different audio technologoes, audio devices and also audio nodes if desired.

In more complex processing schemes, however, connections are added and removed dynamically. Every connection typically involves a device component that has been dynamically spawned. From the spawned device to the running connection, several steps are often required to have the chain up and running propperly. The mentioned default mechansims _connection rules_ and parameter negotiations are in use but no longer sufficient. Therefore, another component type is defined that helps applications to **automate** all required steps: The component of type `JVX_COMPONENT_SYSTEM_AUTOMATION`.

# Interfaces of Components of Type `JVX_COMPONENT_SYSTEM_AUTOMATION`

The component of type `JVX_COMPONENT_SYSTEM_AUTOMATION` fulfills interface type `IjvxSimpleComponent`. Two additional interfaces are defined to receive events from the host that drive automation steps, interface `IjvxReportSystem`  and interface `IjvxAutoDataConnect`. The interface `IjvxReportSystem` allows the automation component to receive event objects that are emitted to the host via the `IjvxReportSystem` interface exposed by the host. 

The automation component implementation is either available as a dynamic library or - the more likely case - is linked to the application by providing an entry in the `jvx_access_link_objects` hook of the project. If the component is loaded, however, it must be activated by telling the host to look for the right component module. This can be achieved by setting the following entry in the host config features in the `jvx_configure_factoryhost_features` hook:

```
jvxErrorType jvx_configure_factoryhost_features(configureFactoryHost_features* features)
{
       features->request_specialization(reinterpret_cast<jvxHandle**>(&theFeatureL), JVX_HOST_IMPLEMENTATION_LIB_HOST);
       if (theFeatureL)
       {
	     theFeaturesCH = static_cast<configureHost_features*>(theFeatureL);
       }
       theFeaturesCH->automation.mod_selection = "ayfATBinRender";
       return(JVX_NO_ERROR);
}
```

This information provided the host will load the 

