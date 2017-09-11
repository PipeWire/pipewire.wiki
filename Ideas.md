- Bindings for scripting language, this would make it possible to interactively build pipelines
- wrappers for LADSPA and LV2 plugins, probably as SPA plugins so they can be loaded with the
  SPA module directly
- dynamic ports and format updates are not very well worked out
- decoders, demuxers probably based on ffmpeg would allows us to make playback pipelines
- Think about file reading in a separate non-real-time thread
- Think about reimplementing [[PulseAudio|PulseAudio]] features
- Think about reimplementing [[JACK|JACK]] features