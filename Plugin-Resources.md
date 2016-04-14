Here are some resources that will be helpful for getting started with plugin development

### Our IRC channel
100% of the Kibana development team hangs chats on `irc.freenode.net` in the `#kibana` channel. We **want** to help you with plugin development. Even more than that, we **want your help** in understanding your plugin goals so we can build a great plugin system for you! If you've never used IRC, welcome to the fun. You can get started with the [Freenode Web Client](http://webchat.freenode.net/?channels=kibana).

### Some light reading
 - Our [CONTRIBUTING.md](https://github.com/elastic/kibana/blob/master/CONTRIBUTING.md#development-environment-setup) can help you get a development environment going
 - Tim Roes' excellent blog series from 12/2015 [Writing Kibana 4 Plugins](https://www.timroes.de/2015/12/02/writing-kibana-4-plugins-basics/)

### Videos
 - [Contributors Guide to the Kibana Galaxy](https://www.elastic.co/elasticon/2015/sf/contributors-guide-to-the-kibana-galaxy)
 - [Kibana Plugin Dev - Elasticon 2016](https://www.elastic.co/elasticon/conf/2016/sf/how-to-build-your-own-kibana-plugins)

### Example code
 - This simple Kibana Hack boilerplate will just throw an alert window [[zip](https://github.com/spalger/kibana-plugin-boilerplate/tree/simple.zip)] [[repo](https://github.com/spalger/kibana-plugin-boilerplate/tree/simple)]. Hack plugins let you manipulate the browser UI code or add hooks to UI events.
 - If you want to write a Kibana app, check out the plugin generator [npm](https://npmjs.org/generator-kibana-plugin) [repo](https://github.com/elastic/generator-kibana-plugin). With an app, you can create elaborate RESTful applications with server-side and client-side components.

### References in the code
 - [Plugin options](https://github.com/elastic/kibana/blob/4193985f345c76db79b613ad1a53ecfe7fe24917/src/server/plugins/Plugin.js#L11-L46): what options does the `kibana.Plugin` class accept?
 - [UiExport Types](UiExport-Types)
 - [TemplateVisType Boilerplate](https://gist.github.com/spalger/0713a800ac1a3e3cc9a3)
 - [Using server.log](https://github.com/elastic/kibana/wiki/Using-server.log)