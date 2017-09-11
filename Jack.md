We would like to do:

 - provide a jack module (module-jack) that makes PipeWire work as a jack server, existing jack clients
   can connect and do things.
 - All jack graph operations are mapped to PipeWire graphs
 - Jack clients can only run in a subgraph, regular pipewire clients in this graph are not visible to jack
   clients
 - Think about jack transport and how this can be implemented with a more generic seeking and timing framework
 - session handling through the PipeWire session handling API.