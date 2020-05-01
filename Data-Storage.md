# How the plugin stores data
The plugin stores data in the `config.yml` file and in the `/blocks` directory.
The `config.yml` file is loaded into memory when the plugin is enabled. Thus any changes you make to the `config.yml` file will require you to use the command `/btc reload` after saving the config file. Only then will your changes take effect. The `/blocks` directory is where the main bulk of the data is stored. All of the data with regards to the _**BTC Blocks**_ is stored there. [Here is an example](https://pastebin.com/Fih7MMDW).
Each block gets its own `.yml` file, this allows for easy editing by the user. The YAML files in the `/blocks` directory are read as they are needed and are not stored in memory, all changes made to them take effect immediately. Editing these files is quite easy, however, breaking the YAML syntax will cause the plugin to break.

## Important note
The filename of a BTC block must be the same as the name set inside the `.yml` file!