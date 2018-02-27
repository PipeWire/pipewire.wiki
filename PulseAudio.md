Some ideas for the implementation of PulseAudio features

 - rewind, we don't want to do rewinds, we would keep the maximum latency at the render side reasonably
   low (10ms, or 4800 samples at 48KHz) and simply allow this worst-case latency between volume changes
   or stream switches.
 - Mixer API: We would like to have each physical output path have a separate node, selecting on path would
   make other paths inactive, possibly using UCM.
 - Work on implementing the relevant modules
 - we would want a client replacement library that speaks directly to PipeWire to make existing clients work 
   without changes.