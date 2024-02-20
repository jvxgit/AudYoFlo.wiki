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

In that file, mainly the single property 

