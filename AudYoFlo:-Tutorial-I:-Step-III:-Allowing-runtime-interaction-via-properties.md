In step III of our tutorial, we want to allow the user to control the runtime parameter `volume` while signal processing is running. In order to do so we need to add a dedicated property to our new algorithm and to add support for the generic property editor in the qt host.

# Properties in the involved base class

At first, we start off by investigating the properties that our audio node component already exposes. We can do so by using the web host and running the console command

```
show(audio node, properties, list)
```

which outputs the following properties:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/fb36ec1e-ec67-4d41-9b81-75d843e59631)

These properties expose the current parameters impacting audio signal processing, that is,

1) `/inout/system/framesize`: Current buffersize
2) `/inout/system/rate`: Current samplerate
3) `/inout/system/dataformat`: Processing dataformat
4) `/inout/num_channels`: Number of channels
5) `/inout/system/segmentsizex`, `/inout/system/segmentsizey`, `/inout/system/datasubformat`, `/inout/system/dataflow`, `/inout/system/formatspec`: soiphisticated connection arguments which depend on the context of the connection type.

We notice that there is only one property to expose the channel number. This is due to the fact that we have started our audio node to realize a zero-copy component by deriving from base class `CjvxBareNode1io`,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/02b857b2-3ae9-4f8c-b27c-957213c8f982)

# Activation of property inspector in the qt host

Next and since the web host is somewhat complex to be used via the console interface, in this section, we will activate the generic property viewer in the qt host. For this purpose, we review the source code of the main widget in the qt host project,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/b8b5b878-8922-48c4-aca1-e38c653250e7)

## Modifications in `myCentralWidget.h`

In the header file for our main widget `myCentralWidget`, we add the following entries:

### Entries to include headers

We will involve additional headers to include the proper classes:

```
#include "MjvxCentralWidgetMacros.h"
#include "jvxQtCentralWidgets.h" 
```

### Member variables

We add a member variable by adding the macro command

```
JVX_MAIN_CENTRAL_DECLARE_TREE_WIDGET(propertyTreeWidget);
```
 
### Derive from class `IjvxQtSpecificWidget_report`

We need to derive from class `IjvxQtSpecificWidget_report` to allow backward communication from the generic property viewer towards the main central widget:

```
class myCentralWidget: public mainCentral_host_ww, public IjvxQtSpecificWidget_report, public Ui::Form_myMainWidget
```

As we have derived from that class, we need to implement the two pure virtual abstract interface functions

```
virtual void report_widget_closed(QWidget* theClosedWidget) override;
virtual void report_widget_specific(jvxSize id, jvxHandle* spec) override;
```

## Modifications in `myMainWidget.ui`

The definition of the main central widget in file `myMainWidget.ui` must be extended to realize a central tab widget,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/9538ed41-ba5c-4694-bb63-3b322c2ebf3a)

The generic tab widget property viewer will integrate into the tab widget as a widget in the (only) tab.

## Modifications in `myCentralWidget.cpp`

In file `myCentralWidget.cpp` we have to add single entries in different functions:

## In functions `init_submodule` and `terminate_submodule` 

In these function, we need to add entries
```
JVX_MAIN_CENTRAL_ATTACH_TREE_WIDGET(propertyTreeWidget, tabWidget);
JVX_MAIN_CENTRAL_DETACH_TREE_WIDGET(propertyTreeWidget, tabWidget);
```
to connect and disconnect the generic property viewer widget with the tab widget, respectively, 

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/7f7f05ef-3ce7-4885-8193-bbcc93051a56)

## In functions `inform_active` and `inform_inactive`

In these functions, we need to add entries
```
JVX_MAIN_CENTRAL_TREE_WIDGET_ACTIVE(propRef, propertyTreeWidget);
JVX_MAIN_CENTRAL_TREE_WIDGET_INACTIVE(theProps, propertyTreeWidget);
```

These entries attach and detach a property handler to the generic property viewer, respectively.

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/7608b798-f3cd-4bcb-a27b-35218dce9595)

## In functions `inform_update_window` and `inform_update_window_periodic` 

In these functions, we need to add entries

```
JVX_MAIN_CENTRAL_TREE_WIDGET_UPDATE_WINDOW(propertyTreeWidget, prio);
JVX_MAIN_CENTRAL_TREE_WIDGET_UPDATE_WINDOW_PERIODIC(propertyTreeWidget);
```

to update the UI in case a parameter value has been changed,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/f2b5fa57-7682-45da-ba5e-dc371ddcc0be)

## Application `ayfstarterQt` with generic property editor

Once the modifications have been integrated and the project has been rebuilt, we can view the added property editor,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/ed9f1e42-7665-4a45-9be3-cd48f859c02e)

# Adding a volume property to our audio node

Next, we want to allow users to change the volume while our algorithm is running. As we learned in step II of this tutorial, the low-level signal processing library already allows to involve a variable `volume` to be considered within the core process loop:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/352f296a-a6c1-4767-ac73-e49ac22312db)

However, we need to make this variable to be modifiable from outside the processing core by a user. And this is where the property mechanism comes into play:

## Exposure of variables via property

In order to expose our variable as a property, we need to extend the audio node to expose a single volume property. We do so by adding a property description file in the audio node project, file `exports_node.pcg` which is located in folder `pcg`,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/a1ea86d3-27e7-441a-a156-e476d89e22b0)

The content of this description file is rather simplistic:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/1b45d0df-86d6-4b11-a504-e2b4fb424ab3)

In that file, mainly the single property for the volume control is _included_ via an include statement:

```
include "ayfstarterlib.pcgf"; 
```

We find this file in folder `sources/Libraries/ayfstarterlib/pcg`,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/dc60c68d-c55b-4492-b882-167f02dd1c24)

The `pcgf` file is located as part of the signal processing basic library as it is directly linked to the variable in the C library as we will see later. The `pcgf` file only has very few entries:

```
CALLBACKS = {"async_starterlib_set"};
SECTION volume
{
	DESCRIPTION = "Volume for all channels";
	TYPE = "JVX_DATAFORMAT_DATA";			
	ASSOCIATE_EXTERNAL = "yes";
	CALLBACK_SET_POSTHOOK = "async_starterlib_set";
};  
```

The property for the volume control is defined in the `SECTION volume` and is tagged to be externally associated. Also, the definition defines a callback which defines the option to define a callback once the value of the variable has been modified.

### Modified `CMakelists.txt` of the audio node and code generation

Both, the `pcg` and the `pcgf` file are the input to the AudYoFlo code generation tool which is part of the full build process. In order to do so, modifications need to be performed in the `CMakeLists.txt` file of the audio node project `ayfAuNStarter`. The modifications are highlighted in the following figure:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/f78a5a37-55dc-4255-a1c9-17a71c76df72)

The two lines are highlighted:

```
set(LOCAL_PCG_FILES ${CMAKE_CURRENT_SOURCE_DIR}/pcg/exports_node.pcg)
set(LOCAL_PCG_FILE_OPTIONS -I ${SUBPRODUCT_AYFSTARTER_LIBS_INCLUDE_PATH}//ayfstarterlib/pcg) 
```

The first line involves the new file `exports_node.pcg` and the second line allows the code generation tool to find the included `pcgf` file stored in the folder for low level library `ayfstarterlib`. Running the build step produces file `pcg_exports_node.h`.

### Inclusion of generated header file

The generated header file is included in the header for our audio node `CayfAuNStarter`:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/c99a8d6c-b189-4c7b-9ea8-0bc2b969799b)

Also, we derive the class from the generated class as

```
class CayfAuNStarter: public AYF_AUDIO_NODE_BASE_CLASS, public genStarter_node
```

and declare a callback in 

``` 
JVX_PROPERTIES_FORWARD_C_CALLBACK_DECLARE(cb_async_set);
```

### Activation of property and callback on property set

In the implementation, the new property needs to be activated in the `activate` member function of class `CayfAuNStarter` and deactivated in the `deactivate` member function:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/f43d30d2-a4e9-442a-84dd-1dd094d1c051)

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/d6c42397-253f-4ada-9deb-20dccaa87e6e)

Once the property is set from the user, a callback is called which is implemented as follows:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/a8baa697-30ab-49a3-9e01-dfd9957de852)

### Property variable association

Previously, we reviewed that the variable for the volume is part of the core signal processing library. The defined property implements a container for this variable to allow certain operations (set, get). The declaration of the container has been specified in the `pcg` file. The important last step is to create the association between the property and the variable in the core library. This is done in the member function `activate` as follows:

```
genStarter_node::associate__properties(static_cast<CjvxProperties*>(this), &processing_lib.prmAsync.volume, 1);
```

### Callback property set posthook

Once the value of the property is set by the user, the value of the variable is set to the specified new value. However, the core library allows changes of parameters to affect the processing only by calling the function `ayf_starter_update`. The declaration of the callback function `cb_async_set` and the specification of a callback in the `pcgf` function as a set posthook allows to forward new values into the core library:

```
JVX_PROPERTIES_FORWARD_C_CALLBACK_EXECUTE_FULL(CayfAuNStarter, cb_async_set)
{
	if (JVX_PROPERTY_CHECK_ID_CAT_SIMPLE(genStarter_node::properties.volume))
	{
		ayf_starter_update(&processing_lib, JVX_DSP_UPDATE_ASYNC, c_true);
	}
	return JVX_NO_ERROR;
}
```

The definition of the set posthook is specified in file `ayfstarterlib.pcgf`a t two positions:

1) `CALLBACKS = {"async_starterlib_set"};` to declare a callback and
2) `CALLBACK_SET_POSTHOOK = "async_starterlib_set";` to associate the callback to the defined property.

# Controlling the volume property during operation

Once we started the application `ayfstarterQt` and start operating the algorithm, we can set a new value for the volume using the generic property editor:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/612e1ded-8c59-486e-84bc-68198b2b9d21)

# Adding custom ui elements

So far, the volume was changed when we clicked and specified a new value for the volume parameter as shown in the previous section. Now, we want to create a more custom ui element to control the volume: a slider. For this purpose, we open the file `sources/Applications/ayfstarter-qt/uisrc/myMainWidget.ui` and 

1) Add a tab to the tab widget,
2) add a horizontal slider and
3) add a label.

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/2fadb61f-2d4e-4b37-a2c1-6b8d088951ef)

The label is renamed to `label_volume`,

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/a2522c07-d0ee-4c41-8e40-8c0037cd5bcc)

In the properties for the horizontal slider we set the `accessible description` to the following text:

```
audio_node:/volume:VERBOSE=no,LABELREF=label_volume,LABELTRANSFORM=JVX_WW_SHOW_DB20,DELTASTEPS=1,NUMDIGITS=1,MINVAL=-40,MAXVAL=0
```

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/91664ab2-d410-4241-b259-347c840e0f07)

This text sets up some display properties:

- `LABELTRANSFORM=JVX_WW_SHOW_DB20`: show the property energy logarithmic way (20 log10(..))
- `DELTASTEPS=1`: Allow steps of 1 dB
- `NUMDIGITS=1': show only one decimal digit
- `MINVAL=-40`: Minimum value is -40 dB
- `MAXVAL=0`: Maximum value is 0 dB

The assignment `LABELREF=label_volume` creates a reference to update the label text whenever the slider value has been changed.

In the file `sources/Applications/ayfstarter-qt/src/myCentralWidget.cpp`, we need to associate and de-associate the ui elements to the properties by calling the functions

```
myWidgetWrapper.associateAutoWidgets(tab, thePropRef_algo, static_cast<IjvxQtSaWidgetWrapper_report*>(this), "audio_node", true);
myWidgetWrapper.deassociateAutoWidgets("audio_node");
```
This will automatically connect the content of property `/volume` with the ui element of the horizontal slider. When starting now the application, we can modify the volume directly by moving the slider:

![image](https://github.com/jvxgit/AudYoFlo/assets/90890203/6845d736-3c3a-470d-adad-4d5bcd01f2ca)

[back](https://github.com/jvxgit/AudYoFlo/wiki/AudYoFlo%3A-Tutorial-I%3A-Creating-a-new-audio-node-component)