# Logging

Errors do happen. Either they 

* crash the server (shown in the console the server runs),
* show up in the log file or
* are given through to the client.

The log file can be found where the config setting of `eisoil.config.LOG_FILE` points to (typically `log/eisoil.log`). This setting can not be changed with the [config client](Configuration) because logging needs to be available before the plugin system is loaded.

## Use in development

Logging is a great way to show the administrator what is going on. Also when you debug your developments it is a good way to give yourself a clue where things go wrong.
Hence, it is very useful to have eiSoil's log open and visible for developing: `tail -f log/eisoil.log`.

So please use the logging-service of eiSoil.  
Here an example (note that the logger can be aquired on the top level of a package/file):

```python

    import eisoil.core.log
    logger=eisoil.core.log.getLogger('pluginname')
    # logger is a decorated instance of Python's logging.Logger, so we only get one instance per name.
    
    def somemethod():
        logger.info("doing really cool stuff...")
        logger.warn("Oh Oh...")
        logger.error("Ba-Boooom!!!")
```

More information can be found in `eisoil.core.log` and Python's [logging documentation](http://docs.python.org/2/library/logging.html).

