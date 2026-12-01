## Install the GUI

1. Download the most recent Python wheel under Code -> Releases.

2. Install the wheel in your local environment: `pip install acquirium_gui-[version]-py3-none-any.whl`. Ensure you have a working Internet connection, as the wheel installs the GUI and Acquirium client dependencies.

## Launch the GUI

The GUI can be launched from the command line with the command `acquirium-gui`.

Use `acquirium-gui --help / acquirium-gui --h` to view all command options.

### Connecting to an existing Acquirium server

The `--address` argument allows you to provide the URL of an existing Acquirium server. The Acquirium GUI will start in _attached_ mode, meaning a shutdown of the GUI will not result in a shutdown of the existing server.

> `acquirium-gui --address http://127.0.0.1:8080`


| ⚠️ Warning |
| :--- |
| By default, the Acquirium GUI starts on port 8008. Ensure your existing Acquirium server does not also use port 8008 to avoid connection issues. If you need to change the port, refer to the `--port` documentation below. |

### Starting a new Acquirium server with an existing config

The `--config` argument allows you to provide an existing `acquirium.toml` file to start a new Acquirium server with the specified file configuration. The Acquirium GUI will start in _managed_ mode, meaning a shutdown of the GUI _will_ result in a shutdown of the existing server. Both absolute and relative paths are accepted. 

If a configuration file is not specified, Acquirium will start with populated, metadata-only sample data. By default, the GUI will search for `acquirium.toml` in the folder where the GUI is started.

> `acquirium-gui --config files/acquirium.toml`


### Other arguments

* ``--host [host]`` - Choose the interface to listen on (127.0.0.1 by default)
* ``--port [port]`` - Choose the port to listen on (8008 by default)
* ``--dist [path]`` - For maintainers/developers only


| 🗒️ Note |
| :--- |
| The `config` and `address` arguments can be used simultaneously, but `address` takes precedence. Keep this in mind when starting the GUI. |

