In many cases, the audio engine must be able to handle incoming and outgoing data from dynamic input/output streams. A phone call is a good example for a dynamic input/output stream: as long as nobody calls, there is no incoming and outgoing data. However, if a call starts to be connected, the corresponding input/output streams should be integrated into the overall processing scheme as soon as the data starts to flow. And also, multiple input output streams should be able to be handled in parallel.

In these kinds of cases, a good approach is to let devices of a technology be _born_ and _killed_ given signals from a specific underlying technology. Often, the signals come in asynchronously - hence, the information that requires the device to be born comes in at a thread other than the maion tread of ayf.

In this chapter, the typical procedures to integrate new born devices into the signal processing chain will be explained in detail in the following, starting from the very first indication to report a new stream all the way to the last indication that indicates that the device has been killed and is not longer present in the signal processing main functional graph.

The steps to be taken to handle dynamic audio streams are the following:

1) Report that a new stream is pending in a dedicated non-main thread,
2) map the pending stream to become a device in the main thread,
3) activate the device in the main thread,
4) connect the procesing chain with the new device as the master,
5) testing the processing chain to distribute the processing parameters and finally
6) Start processing.

Once processing is over, the following steps are required to allow the new device to be deactivated and to be killed. In detail, this involves the following steps:

7) Stop processing of the chain,
8) disconnect the chain,
9) deactivate the device and 
10) Cleanup the device and remove it from the devices list.

The steps in detail will be subject to the remainder of this document section. We will guide all code fragements along with the example of the technology `jvxSPTSocketSignal` which is located in the folder 

```
<AudYoFlo>/sources/jvxComponents/jvxSignalProcessingTechnologies/jvxSpTSocketSignal
```

# Reporting a Pending Device in a Dedicated Thread

Typically, pending new devices are detected in threads which operate outside of the main thread. In the example, a callback called `report_new_connection` is the location where a new device is reported to be pending. The underlying thread is bound to the message receive thread of the sub module `CjvxSocketsServer` which waits for incoming connections on a socket. The `report_new_connection` is the member function of the interface class `IjvxSocketsServer_report`.

Whenever the `report_new_connection` function is called, a lot of message-send-and-receive-activity was already done such that we can expect that all connection communication is complete. In the callback, the event of the new connection is mapped to the main thread by emitting an object of type `CjvxReportCommandRequest_rm`. This object has the purpose to re-schedule an event to return in the main thread:

```
jvxErrorType
CjvxSignalProcessingTechnologySocket::report_new_connection(IjvxSocketsConnection* connection)
{
	// Reschedule this information into the main thread
	CjvxReportCommandRequest_rm theRequest(_common_set.theComponentType, JVX_SCHEDULE_ID_NEW_CONNECTION, 
		jvxReportCommandBroadcastType::JVX_REPORT_COMMAND_BROADCAST_NO_FURTHER,
		connection);
	_request_command(theRequest);
	return JVX_NO_ERROR;
}
```

The purpose of the message is to pass the connection pointer toegether with the id `JVX_SCHEDULE_ID_NEW_CONNECTION`. The re-scheduled event will then pop-up in the main thread in the callback
`schedule_main_loop(jvxSize rescheduleId, jvxHandle* user_data)` which is part of the same class and sees the passed id and the connection pointer in arguments `rescheduleId` and `user_data`.
