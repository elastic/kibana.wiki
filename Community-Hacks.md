# kibana-hacks
A collection of Kibana hacks written by the community

Sledgehammers are base-level UI extension for Kibana. They are included in every application and have access to all services, directives, everything.

## Create your own
Sledgehammers are provided to Kibana through plugins, so before you create any hacks you should create a plugin for them to go in.

### Start with a plugin
A plugin has two important parts:

<dl>
  <dt><code>package.json</code> file</dt>
  <dd>
    <p>
      At the root of your plugin there should be a <code>package.json</code> file. This file exposes some metadata for your plugin, as well as the location of extensions for Kibana.
    </p>
    <p>
      An example of a simple package.json file can be found in the <a href="https://github.com/elastic/kibana/blob/master/src/plugins/kbn_vislib_vis_types/package.json">kbn_vislib_vis_types</a> plugin that is included in Kibana. Your <code>package.json</code> file should look similar:
    </p>
    <p>
    <pre lang="json"><code>{
  "name": "my_plugin",
  "version": "0.0.1",
  "kibana": {}
}</code></pre>
    </p>
  </dd>

  <dt><code>public/</code> directory</dt>
  <dd>
    <p>
      The <code>public/</code> directory is where all of your plugin's UI code goes, and it's where kibana will look for your extensions. Create this directory right next to your <code>package.json</code> at the root of your plugin.
    </p>
    <p>
      Checkout the directory layout of the <a href="https://github.com/elastic/kibana/blob/master/src/plugins/kbn_vislib_vis_types">kbn_vislib_vis_types</a> plugin for an example.
    </p>
  </dd>
</dl>

### Add hacks to your plugin
Now that you have a plugin defined, adding hacks to it is simple.

 1. First you need to create the file that should be loaded into the UI. This file should be somewhere in your plugin's public directory. Paste this into `public/hello_world.js`:

   ```js
   alert('hello world');
   ```

 2. Now tell Kibana that this file is a hack by adding it to your package.json:

    `package.json`:
    ```json
    {
      "name": "my_plugin",
      "version": "0.0.1",
      "kibana": {
        "hack": "hello_world.js" // note that paths are relative to the public directory
      }
    }
    ```