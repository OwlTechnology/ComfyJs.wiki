This is an overview of ComfyJS, a lightweight Javascript framework that handles common tasks required by all webapps quickly, performantly, and with little overhead. 

# Broadcast System

The framework exposes an API for broadcasting events throughout the DOM. This is similar to the listener pattern, but without knowing exactly what is broadcasting. This includes automatic broadcast scoping. 

#### `$broadcast(eventName: string, payload: object?)`

Broadcasts an event. The `eventName` must be formatted in the following way: it may only contain alphanumeric characters excluding space or other whitespace characters. If you want to specify scope, use a `.`. 

An example event name would be `foo.bar.baz`. This means that the `baz` event you broadcasted is in the `foo.bar` context, so anything listening to `foo`, `foo.bar`, or `foo.bar.baz` will receive this event and its payload.

#### `$on(eventName: string, callback: function)`

Receives a broadcasted event by its event name (see above for event-name syntax and scoping). The `callback` function specified will be called when an event in the right scope specified is fired using the `$broadcast` method.

# Module System

In addition to the baseline API that this plugin provides, it also provides an elegant, simple way of importing self-contained HTML/JS modules. This system is flexible enough to support whatever framework you are using, backend or frontend. 

#### `$require(modulePath: url<string>, name: string)`

Imports the module specified by the URL. The module will be loaded dynamically, and an event will be fired when the module is ready to be used, called `"modules.loaded.[name]"`, where name is the module name specified in the `$require(...)`.

#### `$requireHTML(modulePath: url<string>, jsPath: url<string>, name: string)`

Imports the HTML module and it's Javascript controller to be used in the paged. The module will be loaded dynamically, and an event will be fired when the module is ready to be used, called `"modules.loaded.[name]"`, where name is the module name specified in the `$requreHTML(...)`.

Example Usage:

```
$reqireHTML('/modules/MyModule.html', '/modules/js/MyModule.js', 'MyModule');

$on('modules.loaded.MyModule', function(factory){
    // gets an instance of the Javascript controller module that includes
    // a new block of DOM based on the module HTML
    var instance = factory.instance();

    instance.addToDOM(parentElement);
});
```