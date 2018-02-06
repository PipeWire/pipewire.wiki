We would like to do:

 - provide a jack module (module-jack) that makes PipeWire work as a jack server, existing jack clients
   can connect and do things.
 - All jack graph operations are mapped to PipeWire graphs
 - Jack clients can only run in a subgraph, regular pipewire clients in this graph are not visible to jack
   clients
 - Think about jack transport and how this can be implemented with a more generic seeking and timing framework
 - session handling through the PipeWire session handling API.

How to test the current JACK support:

 - modify pipewire.conf, make sure these lines are uncommented:
```
load-module libpipewire-module-spa-monitor alsa/libspa-alsa alsa-monitor alsa
load-module libpipewire-module-jack
```

- restart pipewire, pipewire-monitor should list 2 nodes: 'freewheel' and 'system' with some jack
  related properties.
- There should also be a link between the 'system' node and some ALSA sink node. You can change the
  ALSA node that is linked with the "jack.node=<id>" property when loading the jack module like this
  when the target device has id 15:
```
  load-module libpipewire-module-jack jack.node=15
```

- in a console run a simple client like:
```
  jack_simple_client
```
- it should play a beep sound. You can use a tool like Carla to see the graph and add more nodes.


