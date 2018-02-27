We would like to do:

 - provide a drop-in replacement for libjack.so. Existing clients should work unmodified.
 - All jack API calls are mapped to equivalent PipeWire calls
 - Jack clients can only see ports marked with the dsp tags. These ports provide and consume float32 audio
   in mono.
 - PipeWire provides a DSP node that interfaces with the audio output mixer. Through the ports provided by this
   node, jack clients (or native clients using the dsp profile) can connect to the devices.
 - We would like to have the wakeup of jack clients be as lightweight as possible.
 - session handling through the PipeWire session handling API.

How to test the current JACK support:

 - modify pipewire.conf, make sure these lines are uncommented:
```
load-module libpipewire-module-spa-monitor alsa/libspa-alsa alsa-monitor alsa
load-module libpipewire-audio-dsp
```

- restart pipewire, pipewire-monitor should list a lot of new nodes nodes with ports marked with the port.dsp
  property set to the dsp profile.
- There should also be links between these dsp nodes and an ALSA sink node.
- compile the pipewire-jack git module, this should give a libjack-pipewire.so shared library
- in a console run a simple client like:
```
LD_PRELOAD=<path-to-libs>/libjack-pipewire.so  jack_simple_client
```
- it should play a beep sound. You can use a tool like Carla to see the graph and add more nodes and 
  connections.


