## The Import System In Elm

The import system in elm lets you import core and custom modules into the current namespace.  
Every file in elm is a module and should start with defining it's name as so `module MyModule where`.

You can expose the module with the syntax `import ModuleName`.  
This lets you access all the methods in that module using the dot notation like so: `MyModule.someFunction`.  
Alternatively you can expose certain function of that modules to exist directly on the namespace  
by adding this to the import line: `import ModuleName exposing (myFunction)`.  
This will give you access to `myFunction` from anywhere inside the module to which it was exposed.