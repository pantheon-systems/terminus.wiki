This is more aspirational architecture than currently implemented, but please use this in refactorings and future development. The architecture should generally correspond to Model-View-Controller, but as applied to a command line utility is more analogous to Model-Output Formatter-Command.

Application (currently called class-terminus.php)
-----------

An instance of `Application` holds state for the currently running command line application, including:
- User session
- Logging Level
- Output Format
- API hostname
- ... universal flags and configuration

ApplicationCommand (currently called class-terminus-command.php)
------------------

This is the superclass for individual Command files. It contains methods and helpers for processing command-line input, and methods and helpers for formatting output. 

ResourceCommand (e.g. `SiteCommand` and other files that live in the `commands` directory)
-----------

These are commands that correspond (mostly) to individual resources (or collections of resources) like `user`, `sites`, `site`, etc. These should only be concerned with parsing input, invoking methods on models and collections, and formatting output. Generally they should not be directly emitting API requests and parsing JSON responses; instead Commands should be operating on higher level objects that model resources and Commands should be "telling" those resources to perform actions, rather than "asking" those resources for their state and then the Command fiddling with the data.

Models/Collections
------------------

These represent resources and collections of resources on the platform, for example, Users, Sites, Organizations, Environments, Bindings, etc. These resources should be represented as classes with consistent methods. Currently "mature" Models loosely have these properties and methods:

**Models**:
- `id` property: This is the unique UUID of the model as provided by the Pantheon platform
- `attributes` property: This represents a model's data
- `fetch()` method: This is responsible for fetching this model's attributes from the API

**Collections**:
- `models` property: this is an associative array of Model Resources keyed off of the model's ID
- `fetch()` method: Fetches the collection of models from the API, transforming the data into Models, and inserting them into the `$this->models`
- `get(id)` function: Returns the Model with the corresponding ID or returns null
- `all()` funciton: Returns all models as an indexed array 