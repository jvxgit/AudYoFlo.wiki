The console host is a very special host implementation that is suited to realize different kinds of host realizations. The idea is to embed the host functionality in an application that has no specific UI - instead, the host can be controlled from the command line by issuing text command.

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/c98e67be-b991-46a0-8747-924faadb28b7)

Once the host is up and running, commands can be issued by entering text expressions. The text expressions must comply to a specific command syntax. A brief overview of all text commands can be displayed by typing ``help``.

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/a69181aa-3f4e-4720-9246-0145ac9cc70e)

With the text command option, all procedures typically done by clicking in a GUI can be executed to control all features of the AudYoFlo host system.

# Technical Background

The console host on its own has a useful functionality. However, the real strength lies in the general architecture: the console host can be extended by defining frontends and backends which are coupled to each other by an event loop. By using this mechanism, e.g., the console host can be extended by a web frontend. This allows the host to be controlled either by text commands or by http commands. This, as a consequence, allows to create a client server architecture that involves a web client running in a web browser, connected to the host control backend to address certain functionalities while at the same time allowing full control as well via command line and text commands. This is really helpful in particular during the development process.

## Threading Model

Principally, the AudYoFlo host application involves the control of multiple threads. However, the main functional controls are required to be driven from within a single main thread. When combining different controls from different frontends, typically, the frontends involve their own thread environment. Therefore, the console host involves the event loop which synchronizes inputs from different threads. For example, the console command input operates in the main thread of the application whereas the http control commands arrive in different threads. All commands therefore have to be forwarded to the event main loop.

## Frontends, Backend and Event Loop in a Diagram

The interaction of the frontends, the backend and the event loop is depicted in the following diagram:

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/f0fa0d33-927c-4bc6-9122-77e07324bfad)

Every user interaction enters the system via a frontend. The frontend then forwards the event to the event loop where the user interaction is synchronized to the main thread and forwarded to the addressed backend in the main thread. 
The frontend-backend mechanism of the console host 