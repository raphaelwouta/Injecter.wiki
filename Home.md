# Easy start

You can get current jar file in folder "dist". Import this to your project.

To acesse the feature of inject, add import of "Injecter" class.

`import br.com.injecter.core.Injecter;`

To inject the dependencies on the Java object, simply run the following command:

`Object obj = new Injecter<Object>().injectFrom(obj, anotherObject);`


### Final considerations

At this moment, this library is specialized in injecting Json objects in java objects. New features will be add in the future to make this library more flexible and more robust.

I hope you enjoy this! 