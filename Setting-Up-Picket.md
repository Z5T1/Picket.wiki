# Setting Up Picket

## Getting the Files
Currently, the only way to get Picket is to compile it from source. A page explaining how to do that will be written sometime in the nearish future.

## Configuring Picket
Once you have the binaries for Picket, there are a few additional steps required to configure it. The configuration for Picket is stored in the file [picket.config](https://github.com/Z5T1/Picket/blob/master/picket.config).

### Understanding the Fields picket.config
* plugins - A comma separated list of plugins to load. Only plugins listed here will be loaded. Each plugin name should be the name of the .so file in the plugins directory, without the extension (e.g. to load "foo.so", you would add "foo" to the list of plugins).
* max_players - The maximum number of players allowed to connect. This should be the same as max-players in server.properties.
* port - The port the minecraft server is set to run on. This tells Picket what port to listen on.