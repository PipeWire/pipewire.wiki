### Is PipeWire ready yet?

No, it is under heavy development

### Is PipeWire just another GStreamer?

PipeWire is architecturally significantly different from GStreamer and is architecturally
more like JACK. Differences include:

 - The processing graphs are processed in a much more controlled fashion. This
   allows us to achieve much lower and more predictable latencies. All nodes in the graph
   are woken up from source to sink when the device wakes up for input/output.
 - lockfree processing
 - more localized and lighter format negotiation
 - no dynamic buffer allocation while processing

GStreamer is intended to be a swiss army knife of multimedia, PipeWire is meant to be much
lower level, more like what alsa-lib, JACK or libv4l2 provides.

### Is PipeWire another JACK implementation?

PipeWire has a very similar processing model as JACK but adds the following features
compared to jack:

 - Extensible communication protocol that allows new interfaces on objects to be added
   in the future.
 - Arbitrary formats can be negotiated between nodes. This allows us to handle video as
   well as compressed formats.
 - Negotiation of buffers. A pool of buffers can be negotiated between instances and the
   memory is exchanged with fd passing. This makes it possible to share hardware surfaces
   and make video possible.
 - Dynamic sinks and sources. We intend to add hotplugging of devices and automatic
   slaving, similar to what a2j does. We also intend to add midi support like a2jmidid.
 - Dynamic latency, it adapts the buffer period to the lowest requested latency
 - Dynamic device suspend and resume. Unused devices are closed to save CPU.

