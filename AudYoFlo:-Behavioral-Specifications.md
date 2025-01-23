In this section, some additional documents are provided to enlight the purpose and the implementation of special tasks in and with AudYoFlo.

In the first part of this chapter, different host implementations are described. The host implementations provide different features required for different application constraints. Typically, a developer choses the minimum host implementation that supports all required features to realize a new application.
# X.1) [[ AudYoFlo: Behavior: Host Implementations]]

In the second part of this chapter, data transfers between connectors related to different components are explained. Typically, all real-time processing capabilities are the result of connections betwen chained signal processing components in AudYoFlo. Besides providing a connection hierarchie, when connecting, the dataflow constraints need to be propagated along a signal processing chain components such that all involved components receive the data in a preferred format. In this context, _negotiations_ take place in the course of a _test_ mechanism that will allow components to reject format specifications.
# X.2) [[ AudYoFlo: Behavior: Data Transfers between Components]]

In the third part of this chapter, the run of test operations is described. A test run is the process to distribute all processing parameters to the components connected within a signal processing chain. Special focus is put on the minimization of induced test runs, in particular to prevent call loops.
# X.3) [[ AudYoFlo: Behavior: Running the Test Operation on Chains ]]

# X.4) [[ AudYoFlo: Behavior: Negotiation of Processing Parameters ]]

# X.5) [[ AudYoFlo: Behavior: Processing Subchains ]]

# X.6) [[ AudYoFlo: Behavior: Report of Property Set Triggers ]]
 
# X.7) [[ AudYoFlo: Behavior: Http Commands (Curl) to Control the AudYoFlo Web Host ]]

# X.8) [[ AudYoFlo: Behavior: Interaction of Webserver and AudYoFlo Host ]]

# X.9) [[ AudYoFlo: Behavior: Component IjvxAutomation to Automate Processes ]]

# X.10) [[ AudYoFlo: Behavior: Dynamic Birth and Death of Devices ]]

# X.11) [[ AudYoFlo: Behavior: Logfile Output and Log Levels ]]

# X.12) [[ AudYoFlo: Behavior: The Console Host]]

# X.13) Logging from Components

![grafik](https://github.com/user-attachments/assets/d7fb0c1a-0600-4851-8afd-db0c6a6245eb)

