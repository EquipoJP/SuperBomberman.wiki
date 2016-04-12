___Importante___:

Al pasar el juego a un JAR runnable, utilizar siempre la opción `Extract required libraries into generated JAR`, incluso aunque dé un WARNING. Si empaquetamos las librerías en el JAR, después se tendrán que verificar esos JARes a su vez, lo que hace que vaya todo súper lento. O sea, _para más velocidad, extraer librerías_.

***

Al pasar de Eclipse a JAR (Runnable JAR), el código original no funciona porque las resources han cambiado de sitio, entre otras cosas.

Primeramente, en un JAR no hay Files, sino resources, así que no podemos tan solo crear Files. Aún así, para TinySound __necesitamos__ Files, y esos Files se consiguen por ficheros temporales. Específicamente esto se hace en el método `getFile(string file)` de utils.FileUtils.

Segundo, en un JAR todo esta en la misma carpeta, aunque mantiene la estructura de directorios. Esto quiere decir que nuestra carpeta `resources` desaparece y todos sus contenidos se meten en la raiz del JAR. O sea, que las rutas serán respecto a dentro de resources, no desde fuera. Por ejemplo:

Nuestros audios se encuentran en `/resources/audio/sound/`. Para obtener el audio `example.ogg` que se encuentra en esta carpeta tendríamos que accceder por la ruta `audio/sound`:

    Clase.class.getClassLoader().getResourceAsStream("audio/sound/example.ogg");