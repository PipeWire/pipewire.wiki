### Is PipeWire ready yet?

No, it is under heavy development

It is currently reasonably safe to use the remote API to connect to a PipeWire daemon and
the stream API (stream.h) to send and retrieve data. I do not expect this API to change in
incompatible ways.

The protocol is not fixed yet; it is not safe to assume I will make backward compatible
changes in the future. This means that it is not safe to assume that older versions of the
library will be able to communicate with newer versions of the daemon (or vice versa). This
is usually not a problem because both client and server share the same version of the
library. It can be a problem when dealing with sandboxes that have their own (old) copy of
PipeWire.

### Is PipeWire just another GStreamer?

PipeWire is architecturally significantly different from GStreamer and is designed
more like JACK. Differences include:

 - The processing graphs are processed in a much more controlled fashion. This
   allows us to achieve much lower and more predictable latencies. All nodes in the graph
   are woken up from source to sink when the device wakes up for input/output. Data is
   processed in fixed sized chunks.
 - lockfree processing
 - more localized and lighter format negotiation. The Negotiation and format description
   is borrowed from GStreamer.
 - no dynamic buffer allocation while processing. All buffers and metadata are allocated
   before processing begins.

GStreamer is intended to be a swiss army knife of multimedia, PipeWire is meant to be much
lower level, more like what alsa-lib, JACK or libv4l2 provides.

### Is PipeWire another JACK implementation?

PipeWire has a very similar processing model as JACK but adds the following features
compared to jack:

 - Extensible communication protocol that allows new interfaces on objects to be added
   in the future.
 - Arbitrary formats can be negotiated between nodes. This allows us to handle video as
   well as compressed formats. This is important for sending compressed formats to the
   device (AC3 over HDMI or AAC over bluetooth, for example).
 - Negotiation of buffers. A pool of buffers can be negotiated between instances and the
   memory is exchanged with fd passing. This makes it possible to share hardware surfaces
   and make video possible.
 - Dynamic sinks and sources. Devices can be hotplugged. There is automatic slaving between
   devices similar to what a2j does when graphs are joined. We also intend to add midi
   support like a2jmidid.
 - Dynamic latency, it adapts the buffer period to the lowest requested latency. Smaller
   buffer sizes use more CPU but larger buffer sizes have more latency.
 - Synchronous clients are providing data for the current processing cycle of the device(s).
   There is no extra period of latency.
 - Dynamic device suspend and resume. Unused devices are closed to save CPU.
 - Implemented with sandboxing in mind.
 - Some of the limitations of JACK are fixed. PipeWire has something similar to the JACK
   transport that also supports looping, trick modes and lookahead of the scheduled timeline.

### Will PipeWire ever be as good as JACK?
 
Unlikely, for some definitions of good.. there are some things that JACK can optimize for, like:

- It can configure the alsa device with 2 periods with fixed small size. With the current ALSA
driver implementations this can result in lower latencies than can be achieved with using a timer
based mechanism (according to my experiments). Theoretically there should not be a difference but
we are not there yet.
- It does not need to care about security and can simply allocate all objects in one fixed piece
of shared memory, this makes it much faster to get to the data you need and to introspect objects.
- it does not need to care about negotiation of data formats or buffers, which makes it faster
to build the graph and start processing.
- It has a lot of support and history
- We might not want to support freewheeling or other jack features..

### Are you using a push or pull model for scheduling

PipeWire uses pull model. This means that the device wakes up at the last possible
moment to pull in more data from all the nodes in the graph. This allows for the lowest
possible latency between producing the data and consuming it.

This is in contrast to GStreamer that mostly uses the push model. In this model, data is
produced independently of the device and is then queued in the device or queues in front of
the device (in case of video playback).

### Isn't format negotiation bad for pro audio?

Yes. Format conversions are not cheap and must be avoided. For audio processing in PipeWire
we have the following rules:

 - Filters and real-time clients must use float 32 mono audio. The audio processing graph is
   only operating in this format.
 - Format conversions are done at the input/output nodes. This means that conversions are done to
   and from devices and also to and from clients that use the stream API
 - This also means that the conversion code for clients runs in the context of the client and not
   the server. This also avoids issues with having complicated code such as decoders running in
   the server context.

### What about pro video?

It is not worked out yet. We probably want to do something similar to audio, meaning:

 - We need a common format and buffer layout for all processing element. This probably needs
   to be something that can be easily manipulated by GPUs, like textures on the GPU.
 - a splitter/converter for video devices. We need to convert the v4l2 buffers to the common
   format so that the filters can work on them. Likewise we need converters inside the server
   side stream API to send/receive video in other formats.

### What kind of API will there be to interface with PipeWire

A lowlevel API that allows you to create a node that you can then add to a local or remote
processing graph. This API gives you full control over format and buffer negotiation, supports
multiple input and outputs as well as controls, commands, events and parameters. The node will
be part of the real-time processing graph and provides data for the current processing cycle
of the graph. It is like the JACK client API but more powerful (and more complicated to use).

The most used API will be the stream API. The idea is to create a stream object that allows you
to play or record 1 stream from the server. You then receive callbacks when a buffer needs to be
provided for playback or when a buffer is available for capture. The stream API has a server side
component that will do format and buffer size conversions when requested. The stream API has simple
controls for audio volume and video colorbalance. The stream API is asynchronous, the client is
asked to provide data that will be used in the next processing cycle of the graph.

### What is wrong with JACK + pulseaudio

PulseAudio has a JACK backend that sends all the mixed streams to JACK. It however has some
problems:

  - Smaller JACK period sizes wake up pulseaudio a lot, causing it to use massive amounts of
    CPU.
  - Suspend of the JACK device is not implemented/possible
  - Passthrough on the JACK device is not possible
  - Individual streams in pulseaudio are not managed inside JACK

### Why not just improve JACK instead

 - JACK has no support for negotiating formats or buffers. This makes it hard to implement
   anything like exclusive access to devices or more complicated buffer memory. PipeWire
   attempts to keep the same goals as JACK but with adding format and buffer negotiation.
 - The JACK API has no support for fd backed memory. For video it is important to leave the
   pixels on the GPU instead of touching it with the CPU. It's not clear how this can be
   added nicely. One option would be to embed more data into the port buffers. With an
   extension to the protocol we could place a data structure in a local buffer with the
   video fd.
 - Current JACK implementations do not care about security of sandboxed clients.

### Why not just improve PulseAudio instead

 - The pulseaudio design does not allow for video buffers
 - Pulseaudio design is not suited for the kind of low-latency we target. Too much logic
   and context switches between the client and device.

