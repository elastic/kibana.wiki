`server.log` is a reference to the [hapijs server.log](http://hapijs.com/api/8.8.1#serverlogtags-data-timestamp).

Tags are pretty free-form, with some tags used for coloring the output in text mode. See [the log formatter](https://github.com/elastic/kibana/blob/4.x/src/server/logging/LogFormatString.js) for a reference.

Some tags control when log messages show up. For example, using the `debug` tag will cause the log message to be silenced unless running Kibana with the `--verbose` flag. Conversely, to silence everything but `error`s, use the `--quiet` flag. See the [logging module](https://github.com/elastic/kibana/blob/4.x/src/server/logging/index.js) for a reference.