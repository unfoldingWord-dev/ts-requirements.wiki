>Note: don't rely on any information on this page. This may be deprecated.

The application context less of a module and more like a global application object. As much as we want to avoid global objects and state, we sometimes need to provide some state for certain operations or at least provide utilities for generating instances of modules while abstracting any configuration details away from common use in the application.

##Interface

###[[ts.Indexer]] `getIndex(String name)`
Returns an indexer instance based on the provided index `name`.

Example (Pseudo code):
```
public Indexer getIndex(name) {
  String path = Configurator.getString('index_root_path') + "/" + name;
  return new Indexer(path);
}
```
