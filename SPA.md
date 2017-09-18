Or Simple Plugin API is a plugin API with following features:

- unlimited input/output ports
- per port format enumeration and negotiation. Arbitrary extensible format
  description.
- enumeration/configuration of per port parameters. These can be used to control
  allocation of buffers
- application controlled buffer allocation with option to let the plugin
  allocate memory. Buffers are allocated statically and then given to the plugin.
- arbitrary buffer metadata
- buffers are passed around by id which is very fast and avoids the need for
  refcounting
- synchronous and asynchronous processing
- all api is designed to work without any allocations. Plugin memory can be
  statically allocated and mlocked for hard realtime capable plugins
- arbirary input/output behaviour. There are 2 processing functions, one to
  start processing input and one to complete processing output.
- support for sparse streams such as subtitles
- support for arbitrary buffer queuing and notification of buffer re-use
- support for fixed size buffers or lockfree ringbuffers for input and output
