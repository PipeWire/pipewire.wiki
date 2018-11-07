PipeWire uses module-access to decide on the initial permissions of clients right
after they connect. The access module can see the pid, uid and gid of the client from the credentials. This should allow it to classify the client as a flatpak or other contained app.

The access module can set up permissions for objects but will usually let the session manager
handle this. To do this, it updates the app properties with the type of app it detected and blocks the app from doing any further communication with the server until the permissions are configured.

The session manager will then see the new client and will configure the permissions on the client object. Permissions are given as a tuple of two integers: <id,permissions>. The id identifies the global object id and permissions is a bit mask of allowed operations on the object. This includes Read, Write, Execute access but more permission bits can be added later. The id -1 sets the default permissions for objects without specific permissions.

In a similar way, the session manager can revoke or grant permissions on existing or new objects as they appear.

It is important that the session manager knows about the allowed objects for a client because it needs to use this information to select possible devices or other nodes.
