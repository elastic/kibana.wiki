With Kibana 4.2 we started using WebPack to bundle Kibana's dependencies.

Along with the change came some new semantics around how require statements resolve was introduced. It's based on the node.js module lookup algorithm, but we have extended it slightly. Here is how require statements are resolved to a file:

> if you're familiar with the node.js algorithm, the changes are in *2.ii* and *3.i.f* to *3.i.g*

  1. pick an algorithm
    1. if the path starts with a '.'
      1. append it the directory of the current file
      1. proceed to *3*
    1. if the path starts with a '/'
      1. search for this exact path
      1. proceed to *3*
    1. proceed to *2*

  1. search for a named module
    1. `moduleName` = [`dirname`](https://nodejs.org/api/path.html#path_path_dirname_p)`(require path)`
    1. match if `moduleName` is or starts with one of these aliases

        | alias                  | directory                  |
        | ---                    | ---                        |
        | `ui`                   | src/ui/public              |
        | `testHarness`          | src/testHarness/public     |
        | `plugins/${plugin.id}` | ${plugin.directory}/public |
    
      1. replace the alias with the match and continue to ***3***
    1. match when any of these conditions are met:
      1. `./webpackShims/${moduleName}` is a directory
      1. `./node_modules/${moduleName}` is a directory
    1. if no match was found
      1. move to the parent directory
      1. start again at *2.iii* until reaching the root directory or a match is found
    1. if a match was found
      1. replace the `moduleName` prefix from the require statement with the full path of the match and proceed to *3*

  1. search for a file
    1. the first of the following paths that resolves to a **file** is our match
      1. path + '.js'
      1. path + '.json'
      1. path + '.jsx'
      1. path + '.less'
      1. path
      1. path/${[basename](https://nodejs.org/api/path.html#path_path_basename_p_ext)(path)} + '.js'
      1. path/${[basename](https://nodejs.org/api/path.html#path_path_basename_p_ext)(path)} + '.json'
      1. path/${[basename](https://nodejs.org/api/path.html#path_path_basename_p_ext)(path)} + '.jsx'
      1. path/${[basename](https://nodejs.org/api/path.html#path_path_basename_p_ext)(path)} + '.less'
      1. path/${[basename](https://nodejs.org/api/path.html#path_path_basename_p_ext)(path)}
      1. path/index + '.js'
      1. path/index + '.json'
      1. path/index + '.jsx'
      1. path/index + '.less'
      1. path/index
    1. if none of the above paths matches then an error is thrown