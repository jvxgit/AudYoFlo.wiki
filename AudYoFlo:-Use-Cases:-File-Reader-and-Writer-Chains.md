File reader functionality is required to play audio (or video) data which is available in a pre-recorded location. A very simple case is a file on the harddrive containing audio samples. Considering this in a more general sense, however, web streams are also a specific type of a pre-recorded file  where the data is taken from the sink a web connection. This could be an icecast endpoint as well as an MPEG-TS multicast endpoint - what all file reader applications have in common is that there is no direct relation between input and output and it is considered as a **uni-directional data flow**. As a consequence, this implies that a certain delay can be tolerated which enables the developer to add a good portion of buffering to prevent dropouts in case data is stuck somewhere.

The same also applies for file writer functionality where data can be temporarily stored in a buffer to better deal with cases where the data is stuck somewhere in the output processing chain. For example, most streaming standards such as icecast or HLS typically are based on the recording of small fragments of recorded media which after afterwards uploaded to a content delivery network (CDN).

In this chapter, at first, the functionality of the file reader shall be described. Special focus will be put on threading and buffering issues. The first part will be followed by a description of the filewriter functionality which is somewhat similar to the reader in reverse order of processing.

# The File Reader Functionality 

The typical scenario of a generalized file reader is shown in the following diagram.

![grafik](https://user-images.githubusercontent.com/90890203/223051802-83015b94-e7fb-4024-b758-8ba78ca24ef5.png)

The input data is pre-recorded in a file and stored on the harddrive. The required steps are pretty obvious: the data must be read from the file by the _Reader_, then converted to a representation that is used in all components in the _Converter_ and finally further processed - either immediately played via loudspeaker or mixed to a signal which is forwarded to other data flow processor components. 

## Blocking File I/O and Buffering

The reading of the file, however, may impose some problems: if. e.g., the data storage medium is a USB stick, the read process may take a while. This, unfortunately, may cause a temporary gap in the continuous flow of data samples which then will be audible as a dropout.

![grafik](https://user-images.githubusercontent.com/90890203/223054917-89f6744c-9d65-4688-b5e9-5a25e51aff98.png)

The problem related to the dropout may have two different causes:

1) The data rate to read audio samples from the file may be unsufficient. This cause typically does not really occur. If it would we would need to store the input file at a different location.
2) Even though the data rate is sufficient, a short moment of time may required to access the USB stick from time to time. If this moment happens at the wrong time, the dropout will occur.

Typically, cause 2) can be observed even on systems with a high speed harddrive, e.g., if the user runs another process with a lot of file i/o in parallel.

In order to prevent this kind of dropouts, a temporary buffer can be employed to store data in advance. For example, a buffer may be in use to store 1 second of audio data. If the file reader blocks for a certain moment of time, the data can be taken from the buffer which tends to be unfilled for the single moment. However, the blocking moment is much shorter than the 1 second of audio data within the buffer so that the dropout will not be audible as long as there is enough data in the buffer to realize a continuous flow of data. And even though the buffer fill height will drop for the short moment of the blocked read, it can be re-filled later by reading data with a rate higher than the rate of the draining audio samples towards the audio output.

In the following figure, a buffer is introduced right after the converter to store audio data temporarily.
 






