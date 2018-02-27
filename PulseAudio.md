Some ideas for the implementation of PulseAudio features

 - rewind, we don't want to do rewinds, we would keep the maximum latency at the render side reasonably
   low (10ms, or 4800 samples at 48KHz) and simply allow this worst-case latency between volume changes
   or stream switches.
 - Mixer API: We would like to have each physical output path have a separate node, selecting on path would
   make other paths inactive, possibly using UCM.
 - Work on implementing the relevant modules
 - we would want a client replacement library that speaks directly to PipeWire to make existing clients work 
   without changes.
 - we can share a volume/mute control between the mixer and the client, making volume changes very low overhead.
 - we would like to have resampling and channel mapping done in the client. This makes it easier to implement the
   server. Because we can use a PipeWire graph in the client this should not be too much trouble. Also:
   + most multimedia apps (vlc, GStreamer, mplayer, ..) implement resampling/channel mapping themselves and
     always prefer the server to not touch the audio data.
   + latency and quality of the resampling is at the control of the client.
   - we might have to renegotiate buffers when the sink/format changes.