This is a list of things left to do:

Core

- DLL on audio devices
  * This would generate a rate compared to either the system clock or against the
    current graph driver. This value can be used to adjust the rate of the device (if supported)
    or drive a resampler (in DSP or client or..).

- Add resampler in DSP
  * To adapt the device sample rate to the graph rate
  * variable rate to implement clock slaving

- Latency
  * Let nodes update their latency (playback/capture), possibly just do what jack does
  * Set latency offset on devices

- Monitor ports
  * possibly just with ports on the DSP nodes. We can simply pass the mixed data from the input ports.

- Device ID
  * Generate and remember unique device ids. We will have to do with what we have because
    alsa (or the hardware in general) does not always give us a unique identifier. Probably keep
    a database of UUID mapped to device properties then do a best effort finding the device with the
    same properties.

- Device reservation
  * with DBus to make sure we play nice when jack wants to run

- Per node async
  * Make it possible to run some nodes async to avoid them stalling the graph. Mostly for sandboxed
    clients that we don't trust.

- Code quality, misc improvements
  * The graph handling can be simplified and optimized, move the activation client side to avoid
    context switch to server.
  * unit tests for various bits

Streams

- Calculate amount of buffering in audioconvert to get more accurate timings on clients
- Peaks resampler for easy monitoring
- More profiles, Dolby PLII, for example
- audioconvert optimization, mostly using passthrough when possible.

Session Manager

- Implement reference session manager
- Implement nice event-based helper object to implement sessions

Services daemon

- Move old relevant PulseAudio modules here
  * Streaming RTP (using GStreamer?)
  * Tunnel
  * DBUS

Bluetooth

- A2DP source
- HSP/HFP
- Possibly implement externally to keep encoders/decoders out of core

Mixers

- We want to use UCM for this

Device topology

- Expose simple API to expose a graph of the internal device with options to modify some 
  aspects. Should be flexible enough to handle complex devices.

Filters

- Echo cancellation. Need to be careful to run the expensive code in a separate thread as to not
  stall the graph.
- Equalizer. Perhaps some LADSPA or LV2 will do.