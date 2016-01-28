> Implemented in https://github.com/elastic/kibana/pull/5871

Because of the disconnect between JS modules and angular directives, filters, and services it is difficult to know what you need to import. It is even more difficult to know if you broke something by removing an import that looked unused.

To prevent this from being an issue the `ui` module provides "autoloading" modules. The sole purpose of these modules is to extend the environment with certain components. Here is a breakdown of those modules:

<dl>
  <dt><code>import 'ui/autoload/styles'</code></dt>
  <dd>Imports all styles at the root of <a href="https://github.com/elastic/kibana/tree/master/src/ui/public/styles">‘src/ui/public/styles’</a></dd>

  <dt><code>import 'ui/autoload/directives'</code></dt>
  <dd>Imports all directives in <a href="https://github.com/elastic/kibana/tree/master/src/ui/public/directives">‘src/ui/public/directives’</a>.</dd>

  <dt><code>import 'ui/autoload/filters'</code></dt>
  <dd>Imports all filters in <a href="https://github.com/elastic/kibana/tree/master/src/ui/public/filters">‘src/ui/public/filters’</a>.</dd>

  <dt><code>import 'ui/autoload/modules'</code></dt>
  <dd>Imports angular and several <code>ui</code> services and “components” which Kibana depends on without importing. The full list of imports is <a href="https://github.com/elastic/kibana/blob/master/src/ui/public/autoload/modules.js">hard coded in the module</a>. Hopefully this list will shrink over time as we properly map out the required modules and import them were they are actually necessary.</dd>

  <dt><code>import 'ui/autoload/all'</code></dt>
  <dd>Imports all of the above modules.</dd>
</dl>