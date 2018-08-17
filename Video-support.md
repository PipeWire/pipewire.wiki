# Video sharing

Basic sharing of video between apps works with the following constraints:
 
 - A plugin (v4l2) needs to allocate buffers to get DMA buf support, PipeWire will
   not yet allocate anything other than plain memfd memory.
 - Format negotiation is needed between nodes. This is fine for simple producer/consumer
   but is not ideal for generic video filters.

# Video filters

We would sant something like [http://syphon.v002.info/](Syphon) and for that we probably need
to settle for a common video format that is:
 
 - RGBA
 - HDR capable (possibly float or 16 bits per component)
 - Premultiplied alpha
 - something that can easily be HW accelerated in the GPU
 - fixed framerate

This would allow us to make something similar to the DSP audio path.




