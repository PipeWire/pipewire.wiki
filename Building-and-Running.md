Clone the repo:

    $ git clone https://github.com/PipeWire/pipewire.git

Run the provided autogen.sh script to init and update the submodules

    $ cd pipewire
    $ ./autogen.sh

Build PipeWire

    $ make

Run the PipeWire daemon and session manager

    $ make run

In another console in the source directory set up the environment

    $ make shell

Now you can run jack and pulseaudio apps

    $ jack_simple_client



